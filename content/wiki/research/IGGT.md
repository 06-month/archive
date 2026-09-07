---
title: IGGT (인스턴스 기반 기하 트랜스포머 — 복원과 이해의 통합 표현)
area: research
created: 2026-08-22
sources: [IGGT.md]
tags: [research, feed-forward, scene-understanding, instance-segmentation, contrastive-learning, VLM, dataset, VGGT-계보]
---

# IGGT: 기하와 인스턴스 의미를 한 표현에 묶기

> Hao Li, Zhengyu Zou, Fangfu Liu, Xuanyang Zhang, Fangzhou Hong, Yukang Cao, Yushi Lan, Manyuan Zhang, Gang Yu, Dingwen Zhang, Ziwei Liu (NWPU · S-Lab NTU · StepFun · THU · MMLab CUHK). *"IGGT: Instance-Grounded Geometry Transformer for Semantic 3D Reconstruction"*, arXiv:2510.22706v3 (2025.10.31, **under review**). 코드: github.com/lifuguan/IGGT_official (출처: [[2026-08-22-IGGT-논문]])

**한 줄 요약**: 기하 복원과 장면 이해가 분리 처리되면 단계 간 오차가 전파되고 서로를 못 돕는다는 진단에서 출발. 기존 해법인 "3D 표현을 특정 VLM(LSeg 등)에 정렬"에는 세 결함이 있다 — ① 저수준 기하를 고수준 텍스트에 억지로 맞추면 **고주파 디테일이 뭉개진다** ② 그 VLM의 성능에 **상한이 묶인다** ③ 2D 이미지-텍스트로 학습된 정렬은 **같은 범주의 서로 다른 객체를 구분하지 못한다**. IGGT는 언어 대신 **인스턴스**를 접점으로 삼는다 — [[VGGT]] 위에 Instance Head를 달아 3D 일관 인스턴스 특징을 함께 학습하고, 거기서 뽑은 마스크를 **어떤 VLM/LMM에든 꽂아 쓰는** plug-and-play 구조로 만든다. (출처: [[2026-08-22-IGGT-논문]])

## InsScene-15K 데이터셋 (§2)
인스턴스 수준 기하-의미 정렬 주석이 없다는 게 병목 → 15,000 장면·2억 이미지 규모로 직접 구축. RGB·포즈·깊이 + **전 뷰에서 ID가 유지되는 3D 일관 인스턴스 마스크**. 출처를 3종으로 나누고 각각 다른 파이프라인:
- **합성**(Aria·Infinigen): 시뮬레이터가 완벽한 GT 마스크를 주므로 후처리 없이 사용.
- **영상 캡처**(RE10K): 첫 프레임에 SAM으로 dense 마스크 제안 → **SAM2로 시간 전파**. 미분할 영역이 임계 이상 늘면 그 프레임을 새 키프레임으로 지정해 SAM 재적용(새 객체 발견 + 드리프트 완화) → 마지막에 **양방향 전파**로 시간 일관성 보강.
- **RGBD 스캔**(ScanNet++): 3D 주석을 2D로 투영하면 **ID는 일관하나 마스크가 거칠다**. 반대로 SAM2 제안은 **모양은 정확하나 ID가 없다**. 둘을 정합해 ID를 부여하고 같은 ID 제안들을 병합 — 전 영역이 덮일 때까지 반복. 부록 Fig.15에서 원본 ScanNet++ GT보다 미주석 영역이 적고 실제 객체에 더 맞음을 보임.

## 방법 (§3)
- **Large Unified Transformer**: [[VGGT]]를 따른 **1B 파라미터**. [[DINO|DINOv2]] 패치 토큰 + 뷰마다 학습가능 camera token, **intra-view self-attention ↔ global-view cross-attention 24블록**으로 통합 토큰 생성. VGGT 가중치로 초기화.
- **두 헤드**: Geometry Head(VGGT 그대로 — 카메라·깊이·point predictor, DPT류) + **Instance Head**(같은 DPT류 구조로 dense 인스턴스 특징).
- **Cross-Modal Fusion Block**이 설계의 핵심 장치: 인스턴스 특징을 query로, **기하 특징을 key·value로** 하는 **sliding window cross-attention** — $\hat F^{ins}=F^{ins}+F_{win}(Q{=}F^{ins},K{=}V{=}F^{pt})$. 전역 attention의 2차 복잡도를 피하면서 객체 경계·공간 배치 민감도를 얻는다. 최종 3×3 conv로 **8차원** 인스턴스 특징.
- **3D 일관 대조 손실** $L_{mvc}$: 같은 3D 인스턴스의 픽셀 특징은 당기고(pull) 다른 인스턴스는 마진 $M$까지 밀어낸다(push). $\lambda_{pull}{=}2.0$·$\lambda_{push}{=}1.0$·$M{=}1.0$. 전체 손실 $L=L_{pose}+L_{depth}+L_{pmap}+L_{mvc}$ — **2D 시각 입력만으로** 3D 일관 클러스터링을 유도한다는 게 요점.
- **학습**: 8×A800 2일. 백본 lr $1\times10^{-6}$, 헤드 $1\times10^{-5}$.

## Instance-Grounded Scene Understanding (§3.3)
학습 후, **HDBSCAN 밀도 기반 클러스터링**(SAMPart3D 착안)으로 인스턴스 특징을 $K$개 군집으로 묶고 픽셀로 되투영 → 3D 일관 2D 마스크. 이 마스크가 **범용 접점**이 된다:
- **인스턴스 공간 추적**: 3D prior 덕에 큰 시점 변화에도 정체성 유지.
- **open-vocab 분할**: 마스크 영역별 VLM 특징을 average mask pooling(OpenSeg 예시) → 마스크가 경계를 날카롭게 하고 국소 범주 단서를 모은다.
- **QA scene grounding**: 인스턴스 영역을 빨갛게 칠해 LMM(Qwen2.5-VL 등)에 **yes/no 질의**를 던지고 "yes" 응답 마스크를 합쳐 최종 분할. 3D 특징을 언어 임베딩에 직접 정렬하지 않으므로 **LMM의 추론력을 그대로 쓴다**.

## 결과 (2025.10 기준, 벤치마크 명시)
> §E: 평가는 **ScanNet·ScanNet++에서 각 10장면·장면당 8~10장**을 뽑은 소규모 프로토콜. 추적 GT는 저자가 **수동 주석**.

- **능력 커버리지(Tab.1)**: 복원·이해·추적 **세 가지를 동시에 하는 유일한 방법**이라는 게 표의 논점.
- **인스턴스 공간 추적**: ScanNet T-mIoU **69.41**/T-SR **98.66** (SAM2\* 53.74/71.25, SpaTracker+SAM 26.43/38.57). ScanNet++ 73.02/98.90. 큰 카메라 모션에서 baseline은 타깃을 놓치는데 IGGT는 유지 — **T-SR이 거의 100%** 라는 게 3D 일관 특징의 직접 증거.
- **open-vocab 분할**: ScanNet 2D mIoU **60.46**/mAcc **81.84**, 3D mIoU **39.68**. ScanNet++ 31.31/70.78/20.14 — 저자 표현으로 mIoU +8.34%p·mAcc +7.88%p·3D mIoU +4.31~4.97%p 개선.
- **복원 정확도**: ScanNet은 [[VGGT]]와 **대등**(Abs Rel 1.90 vs 1.84, $\tau$ 83.71 vs 83.60 — 근소 열세/우세 혼재). ScanNet++에선 VGGT를 소폭 상회(2.61 vs 2.75, 85.66 vs 85.41). 저자는 이를 **의미-기하 공동 학습의 상호 강화** 증거로 제시하나, 폭이 작아 강한 주장으로 보긴 어렵다.
- **VLM 교체 실험(Tab.3)**: LSeg·CLIP·OpenSeg를 갈아끼워도 작동. 전역 맥락이 좋은 LSeg·OpenSeg는 배경 범주(cabinet)에, 텍스트 정렬이 강한 CLIP은 복잡한 고유명(‘DALL-E’·‘Ottolegnghi’)에 강하다 — **plug-and-play 주장의 실증**이자, 최적 VLM이 과제마다 다르다는 관찰.
- **ablation**: cross-modal fusion 없으면 instance head가 고해상도 기하를 못 잡아 **수렴이 어려워지고** PCA에서 의자 경계가 뭉개진다(Fig.11).

## 한계 (저자 명시, 부록 A.7)
- 후처리가 **비지도 클러스터링**이라 **객체 경계 정확도가 SAM2급 분할 모델에 못 미친다**. DETR 계열 instance head와 더 큰 주석 데이터가 후속 방향.

## 관련
- **직접 기반(research)**: [[VGGT]] — 백본·Geometry Head·손실을 그대로 계승하고 **Instance Head를 병렬로 추가**한 구조. 초기화도 VGGT 가중치. "VGGT + 의미"의 대표 사례 / [[DUSt3R]] — pointmap 회귀 뿌리, 관련연구에서 "기하에만 집중" 대상으로 인용.
- **VGGT 생태계 내 위치(research)**: [[VGGT-Ω]](백본 스케일업) · [[StreamVGGT]]·[[InfiniteVGGT]](스트리밍) · [[MoRe]](모션 분리) 와 나란한 **의미·이해 분기**. [[VGGT-백본-생태계]] MOC에 편입될 항목.
- **feature lifting 계열과 대조(research)**: [[C3G]] — 학습된 attention을 재활용해 **임의 2D 특징을 3D로 lifting**(뷰 불변 집계). IGGT는 특징을 lifting하는 대신 **인스턴스 마스크를 만들어 VLM에 넘긴다** — 같은 목표(개방어휘 3D 이해)를 특징 수준 vs 마스크 수준에서 푸는 두 답 / [[C4G]] — 동일 lifting 발상의 4D판.
- **plug-and-play 철학(research)**: [[OR2-온라인동적GS]]·[[Relaxed-Rigidity-동적GS]] — 특정 모델에 종속되지 않는 부착형 설계라는 점에서 같은 계열의 사고.
- **개념(다른 영역)**: [[정보이론-분포거리]] — pull/push 대조 손실이 속한 도구 묶음(InfoNCE류와 이웃) / [[DINO]] — DINOv2 패치 인코더 / [[Transformer]]·[[ViT]] — 통합 트랜스포머·window-shifted cross-attention / [[SfM-COLMAP]] — 분리형 파이프라인(MVS+VLM)의 출발점 / [[3D-Gaussian-Splatting]] — 비교군 LangSplat·Feature-3DGS의 기반 표현.
- **출처 메타**: [[2026-08-22-IGGT-논문]]
