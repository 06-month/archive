---
title: LRM (Large Reconstruction Model — 단일 이미지 → triplane NeRF)
area: research
created: 2026-08-22
sources: [LRM.md]
tags: [research, feed-forward, single-image-to-3D, triplane, NeRF, transformer, scaling, LRM-계보-뿌리]
---

# LRM: 단일 이미지 5초 만에 3D, feed-forward 복원 스케일링의 원형

> Yicong Hong, Kai Zhang, Jiuxiang Gu, Sai Bi, Yang Zhou, Difan Liu, Feng Liu, Kalyan Sunkavalli, Trung Bui, Hao Tan (Adobe Research · ANU). *"LRM: Large Reconstruction Model for Single Image to 3D"*, arXiv:2311.04400v2 (2024.03.09). 프로젝트: yiconghong.me/LRM (출처: [[2026-08-22-LRM-논문]] — **학회 raw 미표기**, ICLR'24 서식으로 보이나 raw에 명시 없어 미확정으로 둠)

**한 줄 요약**: "3D도 데이터·모델을 키우면 generic prior가 학습되는가?"를 GPT식 논리로 물은 논문. 답은 **500M 파라미터 트랜스포머 + 100만 3D 데이터 + 렌더링 손실만**. 단일 이미지 → DINO 인코딩 → **cross-attention으로 triplane 토큰에 투영** → triplane-NeRF → 볼륨 렌더링. 카테고리별 학습·per-shape 최적화·2D diffusion prior를 **전부 제거**하고 5초 만에 메시까지 뽑는다. 본 vault의 **[[GS-LRM]]·[[Long-LRM]]·[[LGM]]·[[BTimer]] 계보가 이름을 따온 원형**. (저자 주장: "최초의 대규모 3D 복원 모델", 단일이미지→3D 범위·2023.11 기준)

## 문제의식 — 왜 데이터 기반 스케일링인가
- 기존 3분기 모두 한계 (출처: [[2026-08-22-LRM-논문]]):
  - **카테고리별 학습**(pixelNeRF 등): 카테고리 prior에 갇힘.
  - **2D diffusion 활용**(Zero-1-to-3·Make-It-3D·DreamFusion 계열): 섬세한 파라미터 튜닝·정규화 필요, **사전학습 2D 생성모델 성능이 상한**.
  - **per-shape 최적화**([[NeRF]]·Instant-NGP·TensoRF): 느리고 비실용적.
- 저자의 프레이밍: NLP·2D의 성공은 ① 스케일 가능한 트랜스포머 ② 거대 데이터 ③ 자기지도식 단순 목적함수 — **3D에 그대로 이식 가능한가?** 이 질문 설정 자체가 이 논문의 지분.

## 아키텍처 (Fig.1)
```
512×512 이미지 → DINO ViT-B/16 → (32×32)+CLS = 1025 토큰, dim 768
                                        ↓ (K,V)
학습가능 위치임베딩 (3×32×32)×1024 → [Cross-Attn → Self-Attn → MLP] ×16층
                                        ↓ DeConv 업샘플
                        Triplane T: 3×(64×64)×80
                                        ↓ bilinear 질의 + MLPnerf(10층, dim 64)
                                   RGB, σ → 볼륨 렌더링
```
- **인코더**: 사전학습 [[DINO]] ViT. CLIP·ImageNet ResNet 대신 DINO를 고른 이유는 **의미가 아니라 구조·텍스처 정보**가 기하 복원에 필요해서. `[CLS]`만이 아니라 **패치 전체 시퀀스**를 쓴다.
- **triplane 선택 근거**: 축정렬 3평면 $T_{XY},T_{YZ},T_{XZ}$. 토큰화 복잡도가 voxel의 $O(N^3)$ 대신 **$O(N^2)$**. Shap-E식 "NeRF 가중치 토큰화"보다 이미지 입력에 대한 **locality**가 좋음. 실제 토큰 수 $3{\times}32{\times}32=3072$ — Point-E 4K·Shap-E 16K보다 적음.
- **카메라 조건화 = modulation** (핵심 설계 분기): 카메라 $c\in\mathbb{R}^{20}$(extrinsic 16 + focal 2 + principal point 2)를 DiT식 adaLN으로 주입 — $\text{ModLN}_c(f)=\text{LN}(f)\cdot(1+\gamma)+\beta$. **이미지 feature는 cross-attention, 카메라는 modulation**으로 분리한 이유: 카메라는 형상 전체의 방향·왜곡을 지배하고, 이미지는 국소 기하·색을 triplane에 심어야 하므로 작용 범위가 다름.
- **2D-3D 정렬을 명시하지 않음**: "3D를 독립 모달리티로 두고 대응을 모델이 스스로 학습하게" — [[C3G]]·[[C4G]]의 query token이 감독 없이 대응을 창발시키는 것과 같은 계열의 베팅. Perceiver와 유사하나 **latent bottleneck으로 투영하지 않고 고차원을 유지**한다는 점이 다름.
- **손실은 렌더링 손실뿐**: $L=\frac{1}{V}\sum_v (L_{MSE}+\lambda L_{LPIPS})$, $\lambda{=}2.0$, 입력뷰 + 랜덤 사이드뷰 3장($V{=}4$). 3D 인지 정규화·하이퍼파라미터 튜닝 없음.

## 학습·추론
- **데이터**: Objaverse 730,648개 합성 에셋(뷰 32장 렌더, 배경 흰색) + MVImgNet 220,219개 실촬영 영상(rembg로 배경 제거·객체 중심 크롭). 배경·장면은 **범위 밖**.
- **카메라 정규화**: 모든 입력 카메라를 동일 축으로 정렬($[0,-2,0]$, lookup=z축). 객체의 정준 포즈를 가정하는 게 아니고, GT 카메라는 **학습에만** 쓴다. → triplane 최적화 공간을 크게 줄임(ablation에서 최대 효과).
- **학습**: 128×A100(40G), batch 1024, 30 epoch, 약 3일. AdamW $4\times10^{-4}$ cosine, warm-up 3000, grad clip 1.0, BF16. 렌더 감독은 128×128 랜덤 크롭(ARF의 deferred back-propagation으로 메모리 절감).
- **추론**: 배경 제거·정사각 크롭한 이미지 1장. 카메라는 **Objaverse 정규화값을 그냥 가정**. $384^3$ 질의 + Marching Cubes → **총 5초**(A100: forward 1.14s + 질의 1.14s + 메시 1.91s).

## 결과 (2023.11 기준, 벤치마크 명시)
> §E 표기 규칙: 아래 우위는 **GSO 100객체·20 참조뷰** 조건 한정.

| GSO (100객체) | FID↓ | CLIP-Sim↑ | PSNR↑ | LPIPS↓ | Chamfer↓ |
|---|---|---|---|---|---|
| Point-E | 123.70 | 0.741 | 15.60 | 0.308 | 0.099 |
| Shap-E | 97.05 | 0.805 | 14.36 | 0.289 | 0.085 |
| One-2-3-45 | 139.24 | 0.713 | 12.42 | 0.448 | 0.123 |
| **LRM** | **31.44** | **0.902** | **19.60** | **0.163** | **0.053** |

- Point-E·Shap-E는 파라미터·데이터가 LRM보다 **작지 않은데도** 밀린다. 저자 해석: **구조화된 triplane(world frame 정렬) + end-to-end 단일 단계**가 스케일링을 실제로 먹히게 한 요인. 비정형 point cloud 토큰·2단계 latent diffusion과 대조.
- 정성(Fig.2~3): 실촬영·생성이미지·렌더 모두 고품질, 비대칭 객체(기린·펭귄·곰)의 **가려진 뒷면을 의미적으로 그럴듯하게** 추론 → cross-shape prior가 실제로 학습됨. 동시기 One-2-3-45 대비 선명·표면 일관.

## Ablation (부록 D — 작은 baseline 모델 기준, 최종 모델 아님)
| 축 | 결과 | 해석 |
|---|---|---|
| **카메라 정규화** | None 15.3 / Random 18.0 / **Normalized 19.0** | **가장 큰 단일 요인**. 정렬 안 하면 3.7dB 손실 |
| 합성 vs 실촬영 | Objaverse만 15.5 / MVImgNet만 17.5 / **둘 다 19.0** | 합성이 3× 많은데도 **실데이터 단독이 더 낫다**(조명·크기·포즈 다양성). 합성 렌더 다양화가 future work |
| LPIPS 손실 | 제거 시 CLIP 87.8→74.7, LPIPS 19.1→29.4 | **지각 손실이 결정적** |
| 렌더 해상도 | 32→64→128에서 18.8→19.0→**19.4** | 고주파 디테일은 감독 해상도에 직결 |
| 사이드뷰 수 | 1·2·3·4 → 18.7→18.7→19.0→**19.1** | 완만하게 개선 |
| triplane 해상도 | 32→64up→128up: PSNR 정체, CLIP 86.3→**88.3** | deconv 업샘플만으론 포화 — **입력 위치임베딩 수를 늘려야** 할 것으로 추정(비용 문제로 미탐구) |
| cross-attn 층 6/16/24 | 19.0/19.0/19.1 | 깊이 효과는 미미(지각 지표만 소폭↑) |
| NeRF MLP 층 2~14 | 2~4층이 sweet spot | triplane이 정보를 지고 MLP는 얕은 사영기(EG3D와 일치) |
| 학습 뷰 수 4/8/16/32+ | 16에서 포화 | 더 넣어도 악화는 없음 |

## 한계 (저자 명시)
- **가려진 영역 블러**: 단일 이미지→3D는 본질적으로 확률적인데 모델은 **결정론적** → 가능한 해의 평균 모드를 출력.
- **추론 시 카메라 가정**: 고정 intrinsic/extrinsic을 밀어 넣으므로, 크롭·리사이즈로 FoV·principal point가 어긋나면 **형상 왜곡**(Fig.4).
- **배경·장면 미지원**(객체 전용). **Lambertian 가정** — 시점 의존 모델링을 생략해 금속·광택 재질 복원 불가.

## 관련
- **직계 후속(research)**: [[GS-LRM]] — 같은 Adobe 계열. LRM의 triplane-NeRF 출력을 **per-pixel 3DGS**로 갈아끼운 것이 GS-LRM이고, 여기서 [[Long-LRM]](many-view)·[[BTimer]](동적)·[[LGM]](객체 생성)이 갈라진다. 즉 본 노트는 vault의 "LRM 계보" 클러스터가 **이름을 따온 실물**.
- **표현 선택의 분기(research)**: [[NeRF]] — LRM이 예측하는 대상(단, per-scene 최적화가 아니라 **회귀**) / [[3D-Gaussian-Splatting]] — 후속들이 triplane-NeRF를 대체한 표현. LRM의 "$O(N^2)$ 구조화 표현이 스케일링을 가능케 한다"는 주장은 GS로 갈아탄 뒤에도 유지되는 논리다.
- **compact 표현 계열(research)**: [[C3G]]·[[C4G]] — "per-pixel이 아니라 소수 학습가능 토큰으로 3D를 담는다"는 발상의 후예. LRM의 3072 triplane 토큰 → C3G의 $N{=}2048$ query token은 같은 축의 다른 지점(정렬된 격자 vs 자유 배치).
- **개념(다른 영역)**: [[DINO]] — 이미지 인코더, 구조·텍스처 정보 때문에 선택 / [[Transformer]]·[[ViT]] — cross/self-attention 디코더 토대 / [[Radiance Field-Volume Rendering]] — $\alpha$-blending image formation(식 8·9) / [[위치인코딩-positional-encoding]] — ViT 위치임베딩 bilinear 업샘플(224→512) / [[HexPlane-KPlanes]] — triplane과 같은 **평면 분해** 계열의 시공간 확장판 / [[구면조화함수-SH]] — LRM이 **생략한** 시점 의존 모델링(후속 GS 계열이 복원).
- **설계 파급(research)**: [[CUT3R]] — pointmap 예측 헤드에서 **pose token으로 LayerNorm을 변조**하는 방식을 본 논문에서 명시적으로 차용(부록 B). 표현이 triplane→pointmap으로 바뀌어도 "카메라는 cross-attention이 아니라 modulation으로"라는 설계가 계승된 사례.
- **출처 메타**: [[2026-08-22-LRM-논문]]
