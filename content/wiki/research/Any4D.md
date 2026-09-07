---
title: Any4D (통합 feed-forward 미터스케일 4D 복원)
area: research
created: 2026-08-22
sources: [Any4D.md]
tags: [research, feed-forward, 4D-reconstruction, scene-flow, metric-scale, multi-modal, 3D-tracking, DUSt3R-lineage]
---

# Any4D: 인수분해된 4D 표현으로 dense·metric·멀티모달을 한 번에

> Jay Karhade, Nikhil Keetha, Yuchen Zhang, Tanisha Gupta, Akash Sharma, Sebastian Scherer, Deva Ramanan (Carnegie Mellon University). *"Any4D: Unified Feed-Forward Metric 4D Reconstruction"*, arXiv:2512.10935v1 (2025.12.11). 프로젝트: any-4d.github.io (출처: [[2026-08-22-Any4D-논문]])

**한 줄 요약**: 동적 장면 복원이 3D 트래킹·비디오 깊이·scene flow·카메라 포즈로 **쪼개져 각자 데이터셋·벤치마크를 갖는 파편화**를 문제로 잡고, "하위 과제들은 결국 같은 4D 세계를 본다"며 하나로 합친 논문. 핵심 장치는 **인수분해(factored) 출력 표현** — 자기중심(egocentric: ray direction·깊이)은 로컬 카메라 좌표에, 타자중심(allocentric: scene flow·카메라 포즈)은 전역 좌표에 두고, **전역 metric scale 하나를 따로 예측**한다. 이 분해 덕에 **모션 라벨 없는 metric 3D 데이터셋 + metric 아닌 모션 데이터셋을 부분 감독으로 섞어 학습**할 수 있다. N프레임 단일 forward, 50프레임 **0.50s** (출처: [[2026-08-22-Any4D-논문]])

## 문제의식 — 세 가지 desiderata
저자가 명시한 기존 한계 (Fig.2):
- **효율**: [[MoSca]]·MegaSaM·[[ShapeOfMotion]]류는 per-scene 최적화, [[MONST3R]]은 프레임별 독립 예측 후 **post-hoc 전역 최적화** 필요 → 실시간 불가.
- **멀티모달 부재**: 로봇 플랫폼은 RGB-D·IMU·Radar를 갖는데 기존 4D 모델은 **RGB 단안만** 받는다.
- **metric scale 부재**: 기존 출력은 정규화 좌표계 — 물리 에이전트가 쓸 수 없음.
- 추가 진단: **모션 주석 데이터 자체가 희소**(수천 장면, 대부분 시뮬레이션). 그래서 "부분 감독으로 섞어 학습"이 설계 제약이 됨.

## 출력 표현 (핵심 기여)
$(\tilde s,\{\tilde R_i,\tilde D_i,\tilde T_i,\tilde F_i\}_{i=1}^N)=\text{Any4D}(I,O)$
- **egocentric**: $\tilde R_i$ ray direction(=intrinsic), $\tilde D_i$ 스케일 정규화 ray 깊이.
- **allocentric**: $\tilde T_i=[p_i,q_i]$ 첫 뷰 기준 포즈, $\tilde F_i$ **첫 뷰 → 나머지 전 뷰의 forward scene flow**.
- **전역 metric 스케일** $\tilde s$ 1개.
- 합성으로 pointmap 복원: $\tilde G_i=\tilde s\cdot\tilde T_i\cdot\tilde R_i\cdot\tilde D_i$, 모션 후 $\tilde G_i'=\tilde G_i+\tilde s\tilde F_i$.

> **모션 파라미터화 ablation(Tab.5)이 이 논문의 알맹이**: allocentric flow 직접 예측 / egocentric flow + 기하로 변환 / **모션 후 3D 점 직접 예측**(St4RTrack 방식) / 2D flow 역투영 — 네 가지 비교에서 **allocentric 직접 예측이 전 지표 최고**. 특히 "모션 후 점" 방식은 Kubric $\tau$ 87.51 vs **21.84**로 무너지고, Fig.5에서 **물체 경계·배경에 극심한 노이즈**를 낸다.

## 아키텍처 (Fig.3)
- **입력 인코더(모달리티별, 뷰 간 가중치 공유)** → 전부 $\mathbb{R}^{1024\times H/14\times W/14}$로 사영 후 **합산**:
  RGB=[[DINO|DINOv2]] ViT-L 최종층 패치 특징 / 깊이=얕은 CNN(뷰별 독립 정규화) / **Doppler 속도=CNN**(정규화는 첫 뷰 pointmap 기준 전역 공유) / intrinsic=ray를 CNN으로 / 포즈=회전·평행이동 각각 4층 MLP + reference view 위치인코딩 / **metric scale 토큰**=log 스케일 MLP.
- **백본**: [[VGGT]]식 **alternating-attention** 트랜스포머 12블록·12헤드·dim 768(ViT-Base급). MapAnything을 따라 **2D RoPE 미사용**, FlashAttention.
- **헤드**: 기하 DPT(ray·깊이·confidence) / **모션 DPT(scene flow) 별도** / 포즈 디코더(average-pooling CNN) / metric scale MLP.
- **초기화**: **MapAnything 공개 체크포인트**(universal feed-forward metric 3D, 3DV'26). Doppler 인코더·scene flow DPT만 from scratch. lr 전체 1e-5 / DINOv2 5e-7 / flow DPT 1e-4.

## 학습
- **데이터 혼합**(Tab.S.1): 기하 감독은 BlendedMVS·MegaDepth·ScanNet++·VKITTI2·Waymo-DriveTrack·GCD-Kubric 등 전부, **scene flow 감독은 Kubric(CoTracker3)·PointOdyssey·Dynamic Replica 3개만** — VKITTI2는 장면 모션이 미미하고 GCD는 카메라 다양성이 부족해 **기하 감독으로만** 씀. 인수분해 표현이 이 선택적 감독을 가능케 한 지점.
- **멀티모달 조건화**: 학습 iteration의 **70%**에 보조 입력 포함, 각 모달리티를 **확률 0.5로 독립 제거** → 추론 시 임의 조합 대응. Doppler는 egocentric scene flow의 **반경 성분** $v_r=\vec p\cdot\vec v/\lVert\vec p\rVert$로 시뮬레이션.
- **손실**: ray·quaternion은 스케일 무관 회귀, 평행이동·깊이·flow는 스케일 불변(log 안정화 $f_{log}$), pointmap 손실, scale은 stop-gradient로 분리 감독. **결정적 디테일** — scene flow 손실이 정적 점에 지배되므로 GT로 정적/동적 마스크를 만들어 **동적 영역 10× 가중**.
- 8×H100, 100 epoch(~120K step), 뷰당 518 너비. **4뷰 학습이 다중뷰 일반화의 열쇠**(Fig.S.1): 2뷰 학습 모델은 추론 뷰가 늘수록 EPE 상승, 4뷰 학습은 **64뷰까지 안정**.

## 결과 (2025.12 기준, 벤치마크 명시)
> §E: 아래 우위는 저자가 **재구성한 allocentric 벤치마크**(TAPVid-3D에서 ADT 제외, PStudio·DriveTrack + Dynamic Replica·LSFOdyssey 약 170시퀀스) 한정.

- **희소 3D 트래킹**(Tab.1, H100·50프레임): Any4D **runtime 0.50s** vs SpatialTrackerV2 11.56s(**15×**)·MonST3R+CoTracker3 146.40s. DriveTrack 동적점 EPE **3.89**(SpatialTrackerV2 5.45), Dynamic Replica APD **93.44**. 단 **PStudio scene flow $\tau$는 33.57로 MapAnything+CoTracker3(58.01)·VGGT+CoTracker3(45.77)에 밀림** — 전 지표 석권은 아님.
- **dense scene flow**(Tab.2, Kubric-4D 동/정 카메라·VKITTI-2): APD 평균 2~3× 개선, scene flow는 격차가 더 큼(Kubric 정적카메라 $\tau$ **87.51** vs St4RTrack 20.51). SpatialTrackerV2·CoTracker3는 **per-pixel 질의를 지원 못 해 OOM**으로 비교 불가 — dense가 곧 차별점.
- **비디오 깊이**(Tab.3): 단일 forward 계열 중 최고(평균 rel 0.13·$\delta_{1.25}$ 86.28, [[VGGT]] 85.85·MapAnything 84.97·[[CUT3R]] 80.30). 다만 최적화 결합 계열(MegaSaM 87.97·SpatialTrackerV2 88.80)에는 **미달** — 저자도 "경쟁적"이라고만 표현.
- **멀티모달 효과**(Tab.4): 이미지만 → +기하(깊이·intrinsic·포즈)에서 Kubric APD **21.33→80.18** 급등, Doppler 추가 시 scene flow가 추가 개선, 전부 넣으면 최고. 기하가 압도적으로 크고 Doppler는 flow에 국소적으로 기여.

## 한계 (저자 명시)
- **첫 뷰 기준 scene flow** → 관심 객체가 **영상 시작에 존재해야** 함. 저자 제안 해법은 $\pi^3$식 **순열 불변 학습**.
- 멀티모달 입력을 **완벽한 시뮬레이션으로 가정** — 실제 센서 노이즈 미반영.
- 큰 카메라 모션으로 배경 시각 중첩이 사라지거나 모션이 화면을 지배하면 실패(Fig.S.4). 저자는 대규모 dense scene flow 데이터셋 + 실시간 최적화 결합을 해법으로 봄.

## 관련
- **직접 대조군(research)**: [[MONST3R]] — 프레임별 예측 + post-hoc 최적화라는 구조를 본 논문이 단일 forward로 대체 / [[POMATO]] — 동시기 pointmap 매칭 기반 동적 복원(본 논문이 concurrent로 인용) / [[OmniX]] — **같은 territory**. 둘 다 "dense 3D 모션을 단일 forward로"를 주장하나, OmniX는 **전 픽셀 3D 궤적장**(희소 dynamic token), Any4D는 **첫 뷰 기준 scene flow + metric scale**로 파라미터화가 다르고 벤치마크 구성도 다르다(OmniX는 TAPVid-3D 전체, Any4D는 ADT 제외 재구성). 우열 비교 불가 — 범위 명시로 해소.
- **백본 계보(research)**: [[VGGT]] — alternating-attention 백본을 그대로 차용 / [[DUSt3R]]·[[MASt3R]] — pointmap 회귀 뿌리이자 baseline / [[CUT3R]] — 단일 forward 비교군 / **MapAnything**(Keetha et al., 3DV'26) — 본 논문의 **초기화 체크포인트이자 아키텍처 원형**. 저자군이 겹친다(Nikhil Keetha·Yuchen Zhang). ⚠️ 현재 vault에 노트 없음(데이터 갭).
- **최적화 기반 대조(research)**: [[ShapeOfMotion]]·[[MoSca]] — 단안 4D를 per-scene 최적화로 푸는 계열. Any4D는 같은 목표를 feed-forward·metric으로 전환한 반대편 답 / [[MoVieS]] — 동시기 feed-forward 4D(본 논문이 "극히 작은 카메라·장면 모션에 한정"이라 평가).
- **개념(다른 영역)**: [[장거리-point-tracking]] — TAPVid-3D·CoTracker3·SpatialTracker 계열이 본 논문의 평가축이자 비교군 / [[DINO]] — DINOv2 ViT-L 이미지 인코더 / [[Transformer]]·[[ViT]] — alternating attention·DPT 헤드 토대 / [[SfM-COLMAP]] — SfM/SLAM 대비 데이터 기반 전환의 출발점.
- **출처 메타**: [[2026-08-22-Any4D-논문]]
