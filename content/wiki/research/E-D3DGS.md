---
title: E-D3DGS (가우시안별 임베딩 기반 변형)
area: research
created: 2026-08-10
sources: [ED3DGS.md]
tags: [research, 3DGS, dynamic, deformation-field, per-gaussian-embedding, coarse-fine, optimization-based]
---

# Per-Gaussian Embedding-Based Deformation for Deformable 3D Gaussian Splatting

> Jeongmin Bae\*, Seoha Kim\*, Youngsik Yun, Hahyun Lee, Gun Bang, Youngjung Uh (연세대 · ETRI, \*공동1저자). **ECCV 2024**. arXiv:2404.03613v5 (2024-07-26). 프로젝트: jeongminb.github.io/e-d3dgs (출처: [[2026-08-10-ED3DGS-논문]] — 학회는 raw 미표기, 사용자 확인 2026-08-11)

**한 줄 요약**: 기존 deformable 3DGS는 변형을 **좌표 $(x,y,z,t)$의 함수**(MLP·격자)로 놓는데, 3DGS는 단일 좌표장이 아니라 **가우시안마다 중심을 둔 장(field)들의 혼합**이므로 이 설계가 어긋난다는 진단. 해법은 좌표를 아예 입력에서 빼고 **가우시안별 학습 임베딩 $z_g\in\mathbb{R}^{32}$ × 프레임별 시간 임베딩 $z_t\in\mathbb{R}^{256}$**의 곱공간에서 변형을 예측하는 것. 여기에 **coarse-fine 분해**(느린 움직임/빠른 디테일)와 **임베딩 국소 평활 정규화**를 더해, 복잡한 동적 영역의 블러를 해소한다. ([[3D-Gaussian-Splatting|3DGS]] 동적 확장의 한 갈래)

> [!warning] 이름 충돌 주의 — 이 논문의 baseline 표기 ↔ vault 노트명
> raw 본문의 표기가 vault 명명과 어긋나므로 대조표 필수 (출처: [[2026-08-10-ED3DGS-논문]]):
> - 논문의 **"4DGaussians" [29]** (Wu et al., HexPlane) = 본 vault의 [[4DGS]]
> - 논문의 **"4DGS" [30]** (Yang et al., ICLR'24 native 4D) = 본 vault의 [[native4DGS]]
> - 논문의 **"D3DGS" [32]** (Yang et al., arXiv:2309.13101) = 본 vault의 [[Deformable3DGS]]
> - 본 노트(E-D3DGS)는 위 셋 **모두와 다른** 논문이다.

## 문제의식 — 좌표 기반 변형장의 한계

- deformable NeRF의 관행을 그대로 이어받아, 선행 동적 GS([[4DGS]]·[[Deformable3DGS]])는 변형을 4D 좌표의 함수로 MLP·격자로 예측한다. 그러나 3DGS는 **개별 radiance field를 가진 가우시안들의 혼합**이므로 "변형은 가우시안마다 정의되어야 한다"는 것이 본 논문의 출발점. (출처: [[2026-08-10-ED3DGS-논문]])
- 실제로 격자 기반은 **격자 해상도·모델 용량·입력 주파수**에 갇힌다. Fig.1에서 [[4DGS]]에 **최대 해상도 2배의 fine feature grid를 추가로 넣어도 개선이 미미**함을 보여, 해상도가 병목이 아니라 **설계(좌표 의존성)** 가 병목임을 논증.

## 핵심 설계

### ① 임베딩 기반 변형 (§3.2, Fig.2a·b)
- 가우시안 $i$마다 학습 latent $z_g\in\mathbb{R}^{32}$를 부여, 프레임마다 시간 임베딩 $z_t\in\mathbb{R}^{256}$.
- $\mathcal{F}_\theta:(z_g,z_t)\to(\Delta x,\Delta r,\Delta s,\Delta\sigma,\Delta Y)$ — 위치·회전 쿼터니언·스케일·불투명도 + **SH 계수**($Y$)까지 변형. ([[구면조화함수-SH]] 계수를 시간에 따라 바꿔 시변 view-dependent 색 표현)
- $\mathcal{F}_\theta$는 **얕은 MLP + 파라미터별 head**. 출력은 정준 가우시안 파라미터에 **덧셈**. $z_g$·$\mathcal{F}_\theta$·정준 가우시안을 렌더링 손실(L1 + 주기적 DSSIM)로 **동시 최적화**.
- **좌표 입력이 없다** — 이것이 [[4DGS]](HexPlane 좌표 격자)·[[Deformable3DGS]](MLP $\gamma(x),\gamma(t)$)와의 결정적 분기점. 별도 feature field가 필요 없어 모델도 가벼워진다.

### ② Coarse-Fine 변형 (§3.3)
- 동기: "손은 팬을 빠르게 젓고(fine) 몸통은 좌우로 천천히 움직인다(coarse)" — SlowFast[5]식 직관.
- 시간 임베딩 격자 $Z\in\mathbb{R}^{N\times 256}$($N$ 프레임)에서
  - **fine**: $z_t^f=\text{interp}(Z,t)$
  - **coarse**: $Z$를 **1/5로 선형 downsample** 후 보간 → 고주파(빠른 변형) 제거
- 동일 구조의 두 디코더 $\mathcal{F}_{\theta_c}(z_g,z_t^c)$, $\mathcal{F}_{\theta_f}(z_g,z_t^f)$의 **합**이 최종 변형. 시간 격자 해상도만으로 느림/빠름을 분리한다는 점이 간결.
- **검증(Fig.6·7)**: coarse만 적용 → 전체 렌더와 유사(장면 대세 모션 담당). fine만 적용 → 정준 렌더와 유사(잔디테일 담당). 변형 크기를 SH DC에 색으로 주입해 시각화하면 coarse(파랑)=머리·몸통, fine(빨강)=팔·집게·그림자.

### ③ 국소 평활 정규화 (§3.4)
$$L_{\text{emb\_reg}}=\frac{1}{k|S|}\sum_{i\in S}\sum_{j\in \text{KNN}_{i;k}} w_{i,j}\lVert z_{g_i}-z_{g_j}\rVert_2,\quad w_{i,j}=\exp(-\lambda_w\lVert\mu_j-\mu_i\rVert_2^2)$$
- $\lambda_w=2000$, $k=20$ (Dynamic 3D Gaussians[17] 설정 따름). **KNN은 densification 시점에만** 재계산해 비용 절감.
- 차별점: 기존은 **강체성·회전 같은 물리량을 직접 구속**하는데, 여기선 **임베딩을 국소 평활하게** 만들어 변형 유사성을 *간접* 유도 → 동적 물체의 텍스처·디테일이 더 살아남는다.

## 학습 전략 (Appendix A — 성능의 숨은 축)
- **카메라 샘플링**: 사전 계산한 카메라 원점 쌍거리에서, 직전 iteration 카메라와의 거리가 **하위 40 퍼센타일 미만인 카메라를 배제** → 시점 커버리지 균등화.
- **프레임 샘플링**: 프레임별 오차 크기에 **비례하는 categorical 분포**로 학습 프레임 추출(멀티뷰는 전 시점 평균). 첫 10K iter는 랜덤, 이후 랜덤과 교대.
- **Densification 유도**: 매 iter는 L1만 쓰고, **오차 큰 프레임에서 주기적으로 multi-view DSSIM**을 추가(50 iter마다 프레임 고정 → 다음 5 iter 동안 카메라 샘플링하며 DSSIM 최소화). DSSIM은 배경 품질을 올리지만 느리므로 "필요한 곳에만" 쓰는 절충.
- **구현**: 디코더 MLP hidden 128, head 2층(Technicolor·HyperNeRF는 1층 디코더). $Z^f$를 $N/5$ 해상도에서 시작해 10K iter에 걸쳐 $N$까지 증가(300프레임에 $N{=}150$). lr: 디코더 $1.6\times10^{-4}\to1.6\times10^{-5}$, $z_g$는 $2.5\times10^{-3}$. **3DGS의 opacity reset을 제거**하고 대신 불투명도 평균 최소화 손실(가중치 $10^{-4}$)로 대체. N3DV엔 Sync-NeRF[11]식 **카메라별 학습 가능 time offset** 도입. 초기화는 COLMAP dense 포인트 다운샘플([[SfM-COLMAP]]).
- 임베딩 차원 ablation(Tab.S1): 16~64 / 128~512 어디서도 PSNR 33.5~33.7로 **성능이 둔감** → 용량 고려해 32/256 채택.

## 결과 (2024년 기준, 벤치마크 명시)
> §E 표기 규칙에 따라 "SOTA"는 **벤치마크·연도 한정**으로만 읽을 것.

| 벤치마크 (평균) | PSNR | SSIM | LPIPS | 학습 | FPS | 모델 |
|---|---|---|---|---|---|---|
| **Neural 3D Video** (**9시퀀스**=6장면+flame_salmon 4구간 전체, A6000) | **31.31** | **0.945** | **0.037** | 1h52m | **74.5** | **35MB** |
| ↳ 동일 **6장면** 기준 재계산(Tab.S2) | **~32.04** | — | — | — | — | — |
| ↳ 비교: [[native4DGS]] "4DGS" | 31.19 | 0.940 | 0.051 | 9h30m | 33.7 | 8700MB |
| ↳ 비교: [[4DGS]] "4DGaussians" | 30.71 | 0.935 | 0.056 | **50m** | 51.9 | 59MB |
| **Technicolor** (5장면, 50프레임, 3090) | **33.24** | **0.907** | **0.100** | 2h55m | **60.8** | 77MB |
| ↳ 비교: HyperReel / [[4DGS]] | 32.32 / 29.62 | 0.899 / 0.844 | 0.118 / 0.176 | 2h45m / **25m** | 0.91 / 34.8 | 289 / **51MB** |
| **HyperNeRF** (4장면, 핸드헬드 2폰) | **25.43** | **0.697** | **0.231** | 1h15m | **139.3** | **33MB** |
| ↳ 비교: [[4DGS]] / [[Deformable3DGS]] | 25.03 / 22.40 | 0.682 / 0.598 | 0.281 / 0.275 | **16m** / 3h30m | 96.3 / 6.95 | 60 / 309MB |

- 요지: **화질·FPS·모델 크기를 동시에** 가져가되 **학습 시간은 [[4DGS]]보다 2~7배 느리다**(31.31 vs 30.71을 1h52m vs 50m에 산다). [[native4DGS]]는 화질은 근접하나 **8.7GB vs 35MB**로 저장이 249배.
- **장면별로는 전승이 아님**(Tab.S2): `cook_spinach`는 [[native4DGS]] 33.54 > 본 논문 32.96, `sear_steak`는 [[4DGS]] 34.02 > 33.45. 우위는 **빠른 모션이 있는 장면**(flame_salmon 전 4구간, Technicolor `Birthday` 32.90 vs 28.03)에서 벌어진다.
- 정성(Fig.3~5): baseline은 저조도(`cook_spinach`·`flame_steak`)·반사·가는 동적 영역(집게·손가락·빗자루)에서 블러·아티팩트. [[4DGS]]는 일관된 **over-smoothing**, [[native4DGS]]는 일부 정적 영역 소실, HyperReel은 변위벡터 오예측 노이즈.
- 비교 제외: STG([[SpacetimeGS]])는 **프레임별 SfM 포인트를 요구**해 공정 비교가 어렵고 deformable 계열도 아니라 제외.

## Ablation
| 실험 (flame_steak 등) | PSNR | 해석 |
|---|---|---|
| Full (coarse+fine) | 29.70 | — |
| coarse만 / fine만 | 29.48 / 29.23 | 한쪽만으론 동적 영역 블러 |
| **Full + 좌표 $x$ 주입** | 29.60 | **좌표를 넣으면 오히려 하락** — 정적·동적 모두 열화. 논문 주장("변형 함수에서 좌표 의존성을 빼야 한다")의 직접 근거 |
| reg 없음 / **임베딩 reg** / 물리기반 reg[17] | 32.26 / **32.34** / 32.08 | 임베딩 평활이 Luiten식 물리 정규화보다 우수 |

## 한계
- **캐주얼 단안 영상**에서는 부적절한 변형을 학습 — 저자가 baseline 공통 실패로 인정(Fig.10, Gao et al.[7]의 reality check 인용). 단안용 prior 도입을 future work로 남김. → 이 지점을 정면으로 푸는 것이 [[MoSca]]·[[ShapeOfMotion]](foundation prior + pose-free)이다.
- $z_g$가 가우시안 수에 비례해 늘어나므로, 가우시안이 폭증하는 장면에서는 임베딩 저장이 함께 증가.

## 관련
- **기반**: [[3D-Gaussian-Splatting]] — 정준 가우시안·타일 래스터화 토대. 본 논문은 "3DGS = 장들의 혼합"이라는 **정의 자체를 근거로** 동적 확장을 재설계한 사례.
- **직접 대조 (변형장 3파)**: [[4DGS]]([[HexPlane-KPlanes|HexPlane]] 격자 좌표) · [[Deformable3DGS]](MLP 좌표+위치인코딩) ↔ **본 논문(좌표 없음, per-Gaussian 임베딩)**. 세 논문 모두 "정준+변형" 골격은 같고 **변형 함수의 입력이 무엇인가**로 갈린다.
- **개념(다른 영역)**: [[구면조화함수-SH]] — 변형 출력에 SH 계수 $\Delta Y$ 포함(시변 view-dependent 색) / [[Radiance Field-Volume Rendering]] — $\alpha$-blending image formation 공유 / [[SfM-COLMAP]] — COLMAP dense 포인트 초기화 + 포즈.
- **국소 관계 정규화 계열**: [[Scaffold-GS]](이웃 유사성을 anchor 구조로) · [[SC-GS]](희소 제어점 + ARAP 강체성) · Dynamic 3D Gaussians[17](물리 강체 정규화 — 본 논문이 **직접 비교해 능가**). 본 논문은 물리량 대신 **latent 공간을 평활**한다는 점에서 이 계열의 *간접* 변종.
- **같은 저자군**: [[4D-Scaffold-GS]] — Seoha Kim·Jeongmin Bae·Youngjung Uh 공저(연세대). 본 노트가 **가우시안별 임베딩으로 변형을 개인화**했다면, 4D Scaffold-GS는 **anchor 특징으로 압축**한다. 같은 그룹이 "가우시안마다 무엇을 줄 것인가"를 변형(본 논문) / 저장(4D Scaffold-GS) 두 축에서 다룬 셈. 단 4D Scaffold-GS 노트는 변형 기반 계열을 "느리고 화질↓"로 요약하는데, 본 논문은 그 계열 안에서 화질·FPS를 끌어올린 사례다.
- **후속에서의 취급**: [[OR2-온라인동적GS]] — offline 동적 GS 비교군으로 인용하며, **opacity reset 제거 → opacity L1 대체** 기법을 본 논문(및 MCMC)에서 이어받았다고 밝힘.
- **출처 메타**: [[2026-08-10-ED3DGS-논문]]
