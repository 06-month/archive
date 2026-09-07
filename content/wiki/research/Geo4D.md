---
title: Geo4D (비디오 생성모델을 4D 기하 복원기로 전용)
area: research
created: 2026-08-22
sources: [Geo4D.md]
tags: [research, 4D-reconstruction, video-diffusion, multi-modal, pointmap, raymap, synthetic-only, zero-shot]
---

# Geo4D: 비디오 확산모델의 모션 prior를 기하로 바꿔 쓰기

> Zeren Jiang, Chuanxia Zheng, Iro Laina, Diane Larlus, Andrea Vedaldi (Oxford VGG · Naver Labs Europe). *"Geo4D: Leveraging Video Generators for Geometric 4D Scene Reconstruction"*, arXiv:2504.07961v2 (2025.08.19). 프로젝트: geo4d.github.io · 코드 github.com/jzr99/Geo4D (출처: [[2026-08-22-Geo4D-논문]])

**한 줄 요약**: 4D 주석 데이터가 없다는 같은 벽 앞에서, [[Easi3R]]이 "학습을 안 한다"로 답했다면 Geo4D는 **"다른 데서 사전학습된 prior를 빌린다"**로 답한다. 빌리는 곳은 **비디오 확산모델**(DynamiCrafter) — 카메라 모션·원근·물체 운동을 이미 이해하지만 픽셀만 생성해 **4D 이해가 암묵적으로 갇혀 있는** 모델이다. Geo4D는 이를 fine-tune해 **point map·disparity map·ray map 세 modality**를 동시에 생성시키고, 추론 시 경량 최적화로 셋을 정합·융합한다. **합성 데이터로만 학습하고 실제 영상에 zero-shot 일반화**. (출처: [[2026-08-22-Geo4D-논문]])

## 문제의식
- [[DUSt3R]]·[[MONST3R]] 계열은 강력하지만 **3D 주석 학습 데이터를 대량 요구**한다. 동적 장면은 실사 주석이 사실상 불가 → 합성으로 가면 **도메인 갭**이 일반화를 깎는다.
- 저자의 전환: DUSt3R가 image matching으로 사전학습하듯, **비디오 생성모델을 사전학습 소스로** 쓰자. 비디오 생성기는 world simulator의 대리물로 여겨질 만큼 모션·기하 prior가 풍부하다.
- 선행 Marigold(이미지 생성기→깊이)·동시기 DepthCrafter(비디오 생성기→깊이)보다 **한 걸음 더** — 깊이가 아니라 **카메라 모션 + 동적 3D 구조 전체**를 복원.

## 왜 3개 modality인가 (§3.2)
| modality | 정의 | 강점 | 약점 |
|---|---|---|---|
| **point map** $X^i$ | 첫 프레임 기준 **시점 불변** 3D 좌표 | 카메라 내·외부와 깊이를 한꺼번에 암묵 인코딩. 정적부는 정렬되고 동적부는 모션의 3D '흔적'이 됨 | **dynamic range가 좁고 무한원점(하늘)에 미정의** |
| **disparity map** $D^i$ | 역깊이 | 무한원점에서 0 — dynamic range 우수, 근거리 정확 | 시점 불변 아님 (scale·shift 미정) |
| **ray map** $r^i$ | Plücker 좌표 $(d_{uv},m_{uv})$ | **장면 기하와 무관하게 모든 픽셀에 정의** — 카메라만 표현 | 기하 정보 없음 |

원리상 중복이지만 **실전에선 상보적**. 핵심 주장 두 가지 — ① 학습 시엔 **추가 감독 신호**로 작동해 일반화가 오르고, ② 추론 시엔 **융합 대상**이 된다. ablation(Tab.3)이 둘을 분리 검증: point map만 학습 0.232 → 3개 학습 0.223 → 3개 학습+3개 융합 **0.205**.

## 방법
- **백본**: DynamiCrafter(latent video diffusion) 가중치로 초기화. 조건화는 **2스트림 하이브리드** — 전역은 CLIP + 경량 query transformer를 U-Net 각 블록에 **cross-attention** 주입, 국소는 VAE 인코더 특징을 노이즈 latent에 **채널 concat**.
- **VAE 처리의 비대칭**: disparity·ray map은 사전학습 이미지 인코더-디코더를 **그대로** 써도 되지만, **point map은 안 된다**. 그래서 point map 디코더만 fine-tune + **불확실도 $\sigma$ 예측 분기 추가**(식 3, 라플라스 우도). 인코더는 latent 공간 변형을 최소화하려 **건드리지 않고**, point map을 $[-1,1]$로 정규화해 맞춘다. ablation(Tab.7): fine-tune 시 Abs Rel 0.212→**0.205**.
- **추론**: 16프레임 클립 · stride 4로 sliding window, **DDIM 5스텝**. 스텝 ablation(Tab.6)에서 **5가 최적**이고 10·25는 오히려 하락 — "4D 복원은 생성보다 결정론적 과제라 스텝이 적게 든다"는 해석(DepthCrafter도 같은 현상).
- **multi-modal alignment**(§3.3, Alg.1): DUSt3R의 **쌍(pairwise) 전역 정렬을 그룹(group-wise)으로 확장**.
  - $L_p$: 그룹별 scale·변환으로 point map을 전역 좌표에 정렬(불확실도 $\sigma$로 가중).
  - $L_d$: 직접 예측한 disparity를 point map 유래 disparity에 scale·shift 맞춤.
  - $L_c$: ray map에서 카메라를 복원(Ray Diffusion식 — 광선 교점 최소자승으로 중심, $H$ 최적화 + RQ 분해로 회전·intrinsic)한 뒤 전역 궤적에 정렬.
  - $L_s$: MonST3R식 궤적 평활. 가중치 $\alpha=(1,2,0.005,0.015)$.
  - 초기화는 Umeyama → RANSAC PnP → ray map 식(6)(7) 순.
  - **정렬 공간의 선택이 설계 포인트**(§7.3): 전역 점군을 **disparity와는 disparity 공간에서, point map과는 선형 공간에서** 정렬 → 근거리는 DM이, 나머지는 불확실도 가중 PM이 담당.

## 결과 (2025.08 기준, 벤치마크 명시)
> §E: 아래는 **MonST3R 평가 프로토콜**(시퀀스당 50~110프레임 균일 샘플) 한정.

- **비디오 깊이**(Tab.1): Sintel Abs Rel **0.205**/$\delta_{1.25}$ **73.5** (MonST3R 0.335/58.5, DepthCrafter 0.270/69.7). Bonn 0.059/97.2, KITTI 0.086/93.7 — 전 벤치 1위. **같은 DynamiCrafter 백본인 DepthCrafter보다 Sintel Abs Rel 24.0%·KITTI 17.3% 우수**, 그것도 더 일반적인 문제를 풀면서.
- **카메라 포즈**(Tab.2): **회전(RPE-R)은 크게 우수**(Sintel 0.547 vs MonST3R 0.732, TUM 0.635 vs 1.217). 반면 **평행이동(ATE·RPE-T)은 MonST3R보다 나쁘다**(Sintel ATE 0.185 vs 0.108). 저자도 "회전 우수, 평행이동은 대등"으로 정확히 표현 — 전면 우위 아님.
- **속도**: 프레임당 1.89s(stride 4). MonST3R 2.41s 대비 **1.27×**. stride를 2로 줄이면 소폭 개선되나 3.26s.
- **정성**(Fig.3): 빠른 모션(레이싱카)에서 MonST3R는 쌍 정렬이 무너지는데 Geo4D는 추적 성공. **물에 비친 홍학의 반사**를 MonST3R는 전경 물체로 오인, Geo4D는 올바르게 복원 — 생성 prior의 이득.
- **학습**: Spring·BEDLAM·PointOdyssey·TartanAir·VirtualKITTI **합성 5종만**. 4×H100 약 1주. 점진적 학습(point map 단일 → 다해상도 → modality 추가).

## 한계 (저자 명시)
- **point map 인코더-디코더가 여전히 부정확** — 전체 복원 품질의 병목.
- 초점거리가 크게 변하거나(줌) 극단적 카메라 모션이면 실패. 학습 데이터에 초점 변화가 없어서로 추정.
- **시간 attention 구조 탓에 단안 영상만 지원** — 다시점 확장은 future work.

## 관련
- **같은 문제, 다른 답(research)**: [[Easi3R]] — "4D 데이터 부족"이라는 동일 전제에서 **학습 없는 attention 적응**을 택함(본 논문이 인용). Geo4D는 반대로 **다른 도메인의 대규모 사전학습을 빌려온다**. 두 노트를 같이 읽으면 2025년 이 문제의 두 갈래가 보인다 / [[MONST3R]] — 동적 fine-tune 정공법이자 본 논문의 주 비교군·프로토콜 제공자.
- **표현 계보(research)**: [[DUSt3R]] — 시점 불변 pointmap 표현과 전역 정렬 손실을 그대로 가져와 **그룹 단위로 확장** / [[MASt3R]]·[[VGGT]] — 같은 feed-forward 복원 계열이나 판별(discriminative) 접근. Geo4D는 **생성(generative) 접근**이라는 축에서 갈린다.
- **생성 prior 계열(research)**: [[C4G]] — 컴팩트 가우시안의 디테일 손실을 **VDM(Wan2.1-VACE) 후처리**로 메움. Geo4D는 확산모델을 후처리가 아니라 **복원기 본체**로 쓴다는 점에서 사용 위치가 정반대 / [[NeoVerse]] — 복원+생성 4D 세계모델. "비디오 foundation model에 4D 기하를 내장한다"는 Geo4D 결론과 같은 방향.
- **개념(다른 영역)**: [[flow-matching-생성prior]] — 확산·flow 기반 생성 prior의 개념 앵커 / [[위치인코딩-positional-encoding]] — ray map의 Plücker 좌표 표현 / [[Transformer]] — U-Net cross-attention·query transformer 조건화 / [[Radiance Field-Volume Rendering]] — 비교 대상인 NeRF/3DGS 최적화 계열의 image formation / [[SfM-COLMAP]] — bundle adjustment를 신경망이 대체·보완한다는 서두 프레이밍.
- **출처 메타**: [[2026-08-22-Geo4D-논문]]
