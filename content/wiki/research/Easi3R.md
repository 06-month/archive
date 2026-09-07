---
title: Easi3R (학습 없이 DUSt3R attention만 분해해 4D 복원)
area: research
created: 2026-08-22
sources: [Easi3R.md]
tags: [research, training-free, attention-adaptation, 4D-reconstruction, motion-segmentation, DUSt3R-lineage, plug-and-play]
---

# Easi3R: DUSt3R가 이미 알고 있던 모션을 attention에서 꺼내 쓰기

> Xingyu Chen, Yue Chen, Yuliang Xiu, Andreas Geiger, Anpei Chen (Zhejiang Univ · Westlake Univ · MPI-IS · Univ. Tübingen). *"Easi3R: Estimating Disentangled Motion from DUSt3R Without Training"*, arXiv:2503.24391v3 (2025.10.01). 프로젝트: easi3r.github.io (출처: [[2026-08-22-Easi3R-논문]])

**한 줄 요약**: 4D 데이터셋이 부족하니 다들 **동적 데이터로 fine-tune + optical flow·깊이 prior**를 붙이는데, 이 논문은 **정반대 길** — 학습을 전혀 하지 않는다. [[DUSt3R]]의 cross-attention이 이미 "epipolar 제약을 위반하는 토큰(=동적 영역)에 낮은 값을 준다"는 관찰에서 출발해, attention 맵을 **네 갈래로 분해**해 동적 물체 분할을 공짜로 얻고, 그 마스크로 **2차 추론 패스에서 attention을 재가중**한다. 학습·fine-tune 없이 동적 데이터셋으로 훈련한 [[MONST3R]]·DAS3R·[[CUT3R]]를 여러 지표에서 능가. 추가 비용은 거의 0(MonST3R 0.33 FPS → Easi3R 0.31 FPS). (출처: [[2026-08-22-Easi3R-논문]])

## 문제의식
- [[DUSt3R]]는 정적 RGB-D로 학습돼 **동적 물체가 화면을 상당 부분 차지하면 전역 정합이 실패**(Fig.2) — 움직이는 물체가 homography·epipolar 가정을 깨고, 텍스처가 풍부한 동적 영역이 **카메라 포즈 추정에 잘못 기여**한다.
- 기존 해법은 전부 비용을 지불: [[MONST3R]]은 동적 데이터 fine-tune + optical flow, DAS3R은 MonST3R 위에 DPT 분할 헤드 학습, [[CUT3R]]은 [[MASt3R]]를 정적·동적 양쪽에 fine-tune(단 **동적 분할을 예측하지 않아 정적·동적이 얽힌 채** 남는다).
- 저자의 착안점은 인간 지각 — 명시적 동적 라벨 없이도 **주의(attention) 기제로 자기운동과 물체운동을 분리**한다. DUSt3R도 같은 걸 암묵적으로 배웠을 것이라는 가설.

## 방법
### ① attention 4분해 (§3.2, Fig.4)
비디오를 **sliding window**(기본 크기 5)로 쌍 추론. 각 프레임은 여러 쌍에 참여하므로, cross-attention 맵을 **query·layer 축으로 평균**한 뒤 **쌍 축으로 평균/표준편차**를 취해 4개 맵을 얻는다:

| 맵 | 무엇이 켜지나 | 근거 |
|---|---|---|
| $A^{ref}_\mu$ | (역으로) 텍스처 없는 영역·미관측 경계 | reference view는 **정합 기준(정적 가정)** 이라 등록에 쓸모없는 영역이 낮게 나옴 |
| $A^{ref}_\sigma$ | **카메라 모션** | 모션 방향에 수직인 픽셀들이 비슷한 flow 속도 → 열 방향으로 유사한 편차 |
| $A^{src}_\mu$ | (역으로) 텍스처 없음 + **동적 물체** | 동적 영역이 DUSt3R가 배운 강체 변환 prior를 위반 → 낮은 attention |
| $A^{src}_\sigma$ | 카메라 + 물체 모션 | 시간에 따라 attention이 계속 변함 |

→ 동적 맵: $A^{dyn}=(1-A^{src}_\mu)\cdot A^{src}_\sigma\cdot A^{ref}_\mu\cdot(1-A^{ref}_\sigma)$ — 앞 두 항으로 동적을 집고, 뒤 두 항의 **역**으로 텍스처 없음·카메라 모션을 빼낸다.

### ② 시간 일관성 (부록 A)
프레임별 분할은 흔들리므로, DUSt3R **인코더 특징을 시간축으로 concat 후 k-means**($k{=}64$)로 군집화 → 군집별 동적 점수 평균 → 픽셀에 되돌려 융합. 임계값은 **Otsu 자동 임계**. 인코더 특징의 군집 배정이 프레임 간 거의 불변이라는 관찰이 근거(Fig.8).

### ③ attention 재가중 (§3.4)
- **입력 이미지를 마스킹하면 안 된다**: 검은 픽셀·mask token은 OOD 입력이 되어 성능이 오히려 떨어짐(MonST3R가 보고). 그래서 **attention 층 내부에서** 죽인다 — $M^{a\leftarrow b}=(1-M^a)\otimes {M^b}^T$로 동적 토큰이 정적 영역에 기여하지 못하게 softmax 전에 0.
- **핵심 비대칭**: 재가중을 **reference view 디코더에만** 적용. source view는 **정적 기준이 필요**하므로 reference의 모든 토큰과 cross-attention해야 한다. 양쪽 다 재가중하면 정적 기준을 잃고 노이즈(ablation Tab.7에서 확인 — Ref만: ATE 0.029 vs Ref+Src 0.030, 재구성 지표도 일관되게 우세).
- **분할 인지 전역 정렬**(선택): 정적 영역 $(1-M)$에서만 투영 flow ↔ optical flow 일치 손실을 추가. 마스크 있을 때 DyCheck ATE 0.026→**0.021**.

## 결과 (2025.10 기준, 벤치마크 명시)
> §E: 아래 우위는 **저자가 전체 시퀀스를 다운샘플해 약 40프레임으로 구성한 더 어려운 설정**(기존은 짧은 클립) 한정. 부록에서 MonST3R·CUT3R 원 프로토콜로도 재확인.

- **동적 분할 (DAVIS, Tab.1)**: Easi3R$_{monst3r}$ DAVIS-16 $J_M$ **57.7**(w/o SAM2) — MonST3R 40.9·DAS3R 41.6 대비 큰 폭. **flow도, 마스크 라벨 학습도 없이** 마스크로 학습한 DAS3R를 능가. SAM2 프롬프트로 쓰면 70.7.
- **2D 분할 전용 방법과 비교(Tab.10)**: zero-shot으로 DAVIS-16 $J_M$ 70.7 — 지도학습 OCLR-TTA(80.8)·FlowSAM(87.1)·SegAnyMo(90.6)에는 **못 미친다**. "이미지만 입력하는 zero-shot 중 SOTA"가 정확한 범위.
- **카메라 포즈 (DyCheck·ADT·TUM, Tab.2·3)**: 백본 무관하게 일관 개선. Easi3R$_{dust3r}$ DyCheck ATE **0.021**(DUSt3R 0.029, CUT3R 0.029, DAS3R 0.033). **flow prior를 쓰는 모델보다 flow 없이도 낫다**는 게 Tab.2의 요지.
- **점군 재구성 (DyCheck, Tab.4·5)**: 두 백본 모두 accuracy·completeness·distance 개선. CUT3R와 대등하거나 우세.
- **정적 장면에서도 개선**(ScanNet, Tab.9) — 재가중이 **저신뢰 영역 일반**을 눌러주기 때문(Fig.10). 동적 전용 기법이 아니라는 부수 발견.
- **ablation(Tab.11)**: 네 attention 맵 중 **어느 하나를 빼도 하락**, 특히 $A^{ref}_\mu$ 제거 시 53.1→33.3으로 최대 낙폭. 군집화 제거도 크게 하락(53.1→40.0). 흥미롭게도 **window size는 3이 5보다 좋다**(76.0 vs 70.7, DAVIS-16) — 제출 설정은 5.

## 한계 (저자 명시)
- **백본이 깊이를 틀리면 그대로 실패** — Easi3R는 전역 정합·동적 영역을 고치지 잘못된 per-view 깊이를 교정하지 않는다. 깊이 정확도 지표에서 격차가 남는 이유(Fig.9).
- 물체 경계 근처 **floater** 잔존.

## 관련
- **직접 기반(research)**: [[DUSt3R]] — 본 논문이 해부한 대상. "cross-attention이 강체 변환을 암묵 학습하며 위반 토큰에 낮은 값을 준다"는 해석이 전부의 출발점 / [[MASt3R]] — CUT3R가 fine-tune한 대상이자 비교군 / [[CroCo]] — DUSt3R attention의 사전학습 뿌리(교차뷰 대응이 여기서 온다).
- **대조군(research)**: [[MONST3R]] — 동적 fine-tune + flow라는 정공법. Easi3R는 이를 **백본으로도 쓰고 비교군으로도 쓴다**(Easi3R$_{monst3r}$가 최고 성능) / [[CUT3R]] — 동시기 fine-tune 계열, 깊이는 정확하나 **동적 분할이 없어 정적·동적이 얽힘** / DAS3R — 마스크 지도학습(과분할 경향).
- **같은 발상의 다른 클러스터(research)**: [[C3G]]·[[C4G]] — "감독 없이 학습된 attention이 이미 대응·역할 분담을 담고 있으니 **그대로 재활용**한다"는 점에서 Easi3R와 동형. C3G는 attention을 feature lifting에, Easi3R는 모션 분할에 재사용 / [[VGGT-Ω]] — register token이 감독 없이 **모션 인지 표현**을 창발시킨다는 관찰(§5)이 본 논문의 주장과 같은 현상을 다른 층위에서 본 것.
- **최적화 기반 대조(research)**: [[MoSca]]·[[ShapeOfMotion]] — 동적 마스크·prior를 외부 모델로 조달하는 계열. Easi3R는 그 prior를 **백본 내부에서** 꺼낸다.
- **개념(다른 영역)**: [[Transformer]]·[[ViT]] — cross/self-attention 디코더가 분석 대상 / [[SfM-COLMAP]] — 동적 장면에서 SfM이 무너지는 지점이 문제의식의 출발 / [[장거리-point-tracking]] — 모션 분할의 고전적 대안(point trajectory 기반)이자 비교 축.
- **출처 메타**: [[2026-08-22-Easi3R-논문]]
