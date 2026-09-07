---
title: CUT3R (지속 상태를 가진 연속 3D 인지 모델)
area: research
created: 2026-08-22
sources: [CUT3R.md]
tags: [research, feed-forward, online-reconstruction, recurrent-state, pointmap, metric-scale, raymap-query, DUSt3R-lineage]
---

# CUT3R: 상태를 계속 갱신하는 온라인 3D 인지

> Qianqian Wang\*, Yifei Zhang\*, Aleksander Holynski, Alexei A. Efros, Angjoo Kanazawa (UC Berkeley · Google DeepMind, \*공동1저자). *"Continuous 3D Perception Model with Persistent State"* (CUT3R = Continuous Updating Transformer for 3D Reconstruction), arXiv:2501.12387v1 (2025.01.21). 프로젝트: cut3r.github.io (출처: [[2026-08-22-CUT3R-논문]])

**한 줄 요약**: [[DUSt3R]]는 **쌍(pair)** 단위로 예측하고 그걸 합치려면 **오프라인 전역 정렬**이 필요하다 — 새 관측이 와도 재구성을 갱신할 수 없다. CUT3R는 그 자리에 **지속 상태(persistent state) 토큰**을 놓는다. 프레임이 들어올 때마다 **state-update**(상태에 새 정보 기록)와 **state-readout**(상태에서 과거 맥락 회수)이 동시에 일어나고, 그 결과로 **metric 스케일 pointmap + 카메라**를 즉시 뱉는다. 전역 정렬 없이 온라인으로 누적되며, 더 나아가 **가상 카메라(raymap)로 상태를 질의해 아직 관측되지 않은 영역의 구조를 추론**한다. (출처: [[2026-08-22-CUT3R-논문]])

## 문제의식
- 저자 프레이밍은 인간의 **온라인 시각 학습** — 식당에 들어서는 순간 최소 정보로 배치를 추론하고, 관측이 쌓이면 심상 모델을 계속 다듬는다.
- 기존은 두 부류 모두 부족 (출처: [[2026-08-22-CUT3R-논문]]):
  - **tabula rasa**(SfM·SLAM·[[NeRF]]·[[3D-Gaussian-Splatting]]): 매 장면 백지에서 시작 → 희소 관측·퇴화 조건에 취약.
  - **[[DUSt3R]] 계열**: prior는 있으나 **쌍 정식화**에 갇혀 다중뷰는 오프라인 전역 정렬(GA)이 필요하고, 새 관측으로 **동적 갱신 불가**.
- 동시기 Spann3R도 온라인이지만 **메모리가 관측 장면의 캐시**에 그치고 **정적 가정으로만 학습**. CUT3R는 압축된 상태가 관측 내용을 넘어 **미관측 구조까지 추론**한다는 점, 그리고 **동적 장면을 그대로 처리**한다는 점에서 갈린다.

## 방법
### 상태-입력 상호작용 (§3.1)
```
I_t → ViT 인코더 → F_t
[z, F_t], s_{t-1} → 두 개의 맞물린 ViT 디코더 → [z'_t, F'_t], s_t
                    (각 블록에서 양쪽 출력이 서로 cross-attend)
F'_t → Head_self  → X^self_t (카메라 좌표계 pointmap) + 신뢰도
F'_t, z'_t → Head_world → X^world_t (세계 좌표계 pointmap) + 신뢰도
z'_t → Head_pose → P_t (6-DoF, 현재→세계)
```
- **상태는 학습가능 토큰 집합**(768개 × 768차원)으로, 어떤 이미지도 보기 전엔 **모든 장면이 공유하는 초기값** $s_0$.
- $z$는 이미지 토큰 앞에 붙는 **pose token** — 자기운동 같은 이미지 수준 정보를 담는다.
- **세계 좌표계 = 첫 프레임의 좌표계**. 모든 출력이 **metric 스케일(미터)**.
- **중복 출력이 오히려 이득**: $X^{self}$·$X^{world}$·$P$는 서로 유도 가능하지만, 각각 직접 감독을 받을 수 있어 **부분 주석 데이터셋(포즈만·단일뷰 깊이만)까지 학습에 끌어쓸 수 있다**. [[Any4D]]의 인수분해 논리와 같은 동기.
- **Head_world의 modulation은 [[LRM]] 차용** — pose token $z'_t$로 LayerNorm을 변조하는 self-attention 블록 2개를 앞에 둬 **암묵적 강체 변환**을 만든다. LRM의 카메라 adaLN이 여기까지 이어진다.

### 미관측 영역 질의 (§3.2)
- 가상 카메라를 **raymap**(6채널: 광선 원점+방향)으로 인코딩(경량 2블록 인코더) → **같은 디코더**(가중치 공유)로 상태를 읽는다. 이때 **상태는 갱신하지 않는다** — raymap은 새 장면 정보를 주지 않는 순수 질의이므로.
- 추가로 $\text{Head}_{color}$로 색까지 디코딩.
- **MAE 유비**: MAE는 이미지 전역 맥락으로 **패치** 수준을 복원하고, CUT3R는 상태에 담긴 **3D 장면 전역 맥락으로 이미지 수준**을 복원한다.
- 학습 시 raymap 모드는 **metric 주석 데이터에서만** 활성(첫 뷰 제외, 확률 20%로 이미지를 raymap으로 치환). 스케일 미상 데이터에서 켜면 상태의 장면 스케일과 충돌하므로 비활성.

### 학습
- **32개 데이터셋** — 합성·실사, 정적·동적, 실내·실외, 장면·객체. 부분 주석도 수용(RealEstate10K는 카메라만, EDEN·IRS·Synscapes 등은 단일뷰로 취급하고 **뷰마다 상태를 $s_0$로 리셋**해 같은 배치에서 다중뷰와 함께 학습).
- **4단계 커리큘럼**: ① 4뷰·정적 위주(224²·선형 헤드) → ② 동적·부분주석 추가 → ③ 고해상도(장변 512)·DPT 헤드 → ④ **인코더 동결, 디코더·헤드만 4~64뷰 장문맥** 학습.
- 손실: MASt3R식 신뢰도 가중 회귀($L_{conf}$, metric일 땐 $\hat s:=s$로 고정해 metric을 학습) + 포즈(쿼터니언·평행이동) + raymap 입력 시 RGB MSE. ViT-L 인코더(DUSt3R 가중치 초기화) + ViT-B 디코더, RoPE, 8×A100.

## 결과 (2025.01 기준, 벤치마크 명시)
> §E: CUT3R의 우위 주장은 대부분 **"온라인(전역 정렬 없는) 방법 중"** 이라는 범위 한정이 붙는다.

- **단일프레임 깊이**(Tab.1): Bonn 0.063/96.2·NYU-v2 0.086/90.9 선두, KITTI 2위. **Sintel은 0.428로 DUSt3R(0.424)보다도 나쁨** — 전면 우위 아님.
- **비디오 깊이**(Tab.2): 시퀀스 스케일 정렬 기준 KITTI 0.118/88.1로 **MonST3R-GA(0.168/74.4)를 능가**하면서 **약 50× 빠름**(16.58 vs 0.35 FPS). 단 Sintel·Bonn은 MonST3R-GA가 앞선다. metric 스케일 설정에선 MASt3R-GA를 대부분 지표에서 크게 앞섬(KITTI 0.122 vs 0.467).
- **카메라 포즈**(Tab.3): **온라인 방법 중 최고**(Sintel ATE 0.213 vs Spann3R 0.329·DUSt3R 0.290). 저자도 **최적화 기반과는 여전히 격차가 있다**고 명시(MonST3R-GA 0.111).
- **3D 재구성**(Tab.4, 7-Scenes·NRGBD 희소 3~5뷰): 온라인인데도 **DUSt3R-GA와 대등하거나 우세**하면서 25× 빠름. Spann3R는 큰 폭으로 능가.
- **상태 갱신 검증**(Tab.5, "revisiting"): 전 프레임을 본 최종 상태를 **동결**하고 같은 이미지를 다시 처리하면 7-Scenes Acc 0.126→**0.113**. 상태가 관측 누적으로 실제로 개선된다는 직접 증거.
- **미관측 구조 추론**(Fig.6, MapFree·ARKitScenes 미학습 장면): 단일 이미지 입력 + GT 이미지의 raymap 질의만으로 시점 변환을 따라가고, 입력에 없던 **덤불·바닥·오븐·의자**를 생성. 저자 주장 — "일반 장면에서 **metric 스케일로 미관측 구조를 추론한 최초**"(camera intrinsic·pose 불요, 단·다중뷰 모두, 2025.01 기준).

## 한계 (저자 명시)
- **전역 정렬이 없어 매우 긴 시퀀스에서 드리프트** — 명시적/암묵적 전역 정렬 결합이 후속 과제.
- 구조 생성이 **결정론적 회귀**라 입력에서 멀리 외삽하면 **흐릿**. 생성적 정식화가 해법 후보.
- **순환 신경망 학습 자체가 오래 걸림**.

## 관련
- **직접 기반·대조(research)**: [[DUSt3R]] — 쌍 정식화 + 오프라인 GA를 상태 기반 온라인으로 대체한 것이 본 논문. 인코더 가중치도 여기서 초기화 / [[MASt3R]] — metric pointmap·신뢰도 손실을 계승 / [[MONST3R]] — 동시기 동적 확장. 정확도는 앞서나 **GA + optical flow가 필요해 50× 느림**. CUT3R는 정적 장면 성능을 지키면서 온라인 / Spann3R — 동시기 온라인, 그러나 **정적 전용 캐시 메모리**.
- **아키텍처 차용(research)**: [[LRM]] — Head_world의 pose token adaLN modulation이 LRM의 카메라 변조에서 왔다. triplane→pointmap으로 대상이 바뀌어도 **"카메라는 cross-attention이 아니라 변조로"** 라는 설계가 계승된 사례.
- **후속·계승(research)**: [[VGGT]]·[[VGGT-Ω]] — 같은 다중뷰 통합이지만 **alternating attention으로 전 프레임을 한 번에** 본다(오프라인 배치). CUT3R의 순환 상태와는 온라인/배치 축에서 대립 / [[StreamVGGT]] — 같은 온라인 목표를 **암묵적 KV 캐시**로 푼 대안(본 노트의 명시적 상태와 정면 대비). 정확도는 대체로 StreamVGGT가 우세하나, 캐시가 프레임 수에 비례해 커지므로 **장기 시퀀스 비용은 고정 크기 상태인 본 노트가 평평**하다 — 유불리가 시퀀스 길이에서 갈린다. [[InfiniteVGGT]] — 장문맥 축의 후속 / [[Any4D]] — CUT3R를 단일 forward 비교군으로 인용, **부분 주석 학습을 위한 출력 분해**라는 논리를 공유 / [[Easi3R]]·[[Geo4D]] — CUT3R를 동적 복원 비교군으로 인용(Easi3R는 "깊이는 정확하나 **동적 분할이 없어 정적·동적이 얽힌다**"고 지적).
- **개념(다른 영역)**: [[Transformer]]·[[ViT]] — 맞물린 두 디코더·cross-attention·RoPE / [[위치인코딩-positional-encoding]] — raymap(Plücker형 6채널)과 RoPE / [[SfM-COLMAP]] — tabula rasa 대비의 출발점이자 일부 데이터셋 주석 생성 / [[DINO]] — ViT 사전학습 계보.
- **출처 메타**: [[2026-08-22-CUT3R-논문]]
