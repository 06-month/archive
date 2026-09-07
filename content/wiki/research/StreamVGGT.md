---
title: StreamVGGT (인과 어텐션 + KV 캐시로 VGGT를 스트리밍화)
area: research
created: 2026-08-22
sources: [StreamVGGT.md]
tags: [research, feed-forward, streaming, causal-attention, kv-cache, knowledge-distillation, VGGT-계보]
---

# StreamVGGT: VGGT를 LLM처럼 causal하게 바꾸기

> Dong Zhuo\*, Wenzhao Zheng\*†, Jiahe Guo, Yuqi Wu, Jie Zhou, Jiwen Lu (Tsinghua University, \*공동1저자 †프로젝트 리드). *"Streaming Visual Geometry Transformer"*, arXiv:2507.11539v2 (2026.03.31, Preprint under review). 프로젝트: wzzheng.net/StreamVGGT (출처: [[2026-08-22-StreamVGGT-논문]])

**한 줄 요약**: [[VGGT]]는 전 프레임이 서로 attend하는 **전역 self-attention**이라 새 프레임이 올 때마다 **시퀀스 전체를 다시 처리**해야 한다 — 오프라인 패러다임이고 스트리밍이 불가능하다. StreamVGGT는 이를 **자기회귀 LLM의 철학**으로 갈아엎는다: 전역 attention을 **temporal causal attention**으로 바꾸고, 과거 key·value를 **암묵 메모리로 캐시**한다. 별도 메모리 모듈을 설계하는 [[CUT3R]]·Spann3R와 달리 **캐시 자체가 메모리**다. 학습 비용은 **VGGT를 교사로 한 지식 증류**로 접는다. (출처: [[2026-08-22-StreamVGGT-논문]])

## 문제의식 — 디코더 정보 통합 방식의 3분류
저자가 기존 연구를 디코더 관점으로 정리한 것이 이 논문의 프레임(§3.1):

| 부류 | 형태 | 대표 | 문제 |
|---|---|---|---|
| **pairwise** | $\{G_1,G_2\}=\text{Dec}(\text{CrossAttn}(F_1,F_2))$ | [[DUSt3R]]·[[MASt3R]] | 다중뷰엔 느린 전역 정렬 후처리 필요 |
| **memory-augmented** | $G_t,M_t=\text{Dec}(\text{CrossAttn}(F_t,M_{t-1}))$ | Spann3R·[[CUT3R]]·Point3R | 후처리는 없앴으나 **인과 구조 탓 오차 누적** |
| **global interaction** | $\{G_t\}=\text{Dec}(\text{GlobalSelfAttn}(\{F_t\}))$ | Fast3R·[[VGGT]] | 정확도 최고, 그러나 $O(N^2)$·**매 프레임 전체 재처리** |
| **본 논문** | $\{G_t\}=\text{Dec}(\text{TemporalSelfAttn}(\{F_t\}))$ | StreamVGGT | 지연 $O(N)$, 스트리밍 가능 |

## 방법
- **구조**: [[VGGT]] 아키텍처를 그대로 두고 $L{=}24$층의 **spatial attention ↔ temporal causal attention** 교대. 전역 self-attention 층을 **전부 temporal 층으로 치환**. 인코더는 [[DINO|DINOv2]], 헤드는 VGGT와 동일(camera·geometry(point+depth+confidence+tracking feature)·track).
- **학습 시엔 전 시퀀스를 한 번에** 넣되 causal mask로 과거만 보게 한다. **추론 시엔** 과거 프레임의 key·value를 캐시 $M\in\mathbb{R}^{T\times N\times C}$로 두고 현재 프레임 토큰이 cross-attend — 학습 때의 causal 동작을 그대로 재현하면서 재계산을 없앤다.
- **첫 프레임을 전역 기준으로** 삼는 학습가능 camera token → 후처리 없이 공통 좌표계에 점진 정렬.
- **지식 증류(§3.3)가 학습 전략의 핵심**: 양방향 [[VGGT]]가 교사, causal 모델이 학생. 교사가 카메라·깊이·pointmap·트랙의 **dense pseudo-GT**를 주므로 ① 데이터셋마다 주석 엔지니어링이 불필요하고 ② soft target·신뢰도가 정규화로 작용한다. 손실은 VGGT를 따르되 GT 자리에 교사 출력을 넣는다($L=L_{camera}+L_{depth}+L_{pmap}$).
- **학습 비용**: VGGT 가중치 초기화, 백본 동결하고 약 9.5억 파라미터를 10 epoch, peak lr **1e-6**, 13개 데이터셋, **4×A800 7일**. FlashAttention-2 통합.

## 결과 (2026.03 기준, 벤치마크 명시)
> §E: 우위 주장은 **스트리밍(온라인) 방법 중** 범위. 교사인 오프라인 [[VGGT]]와는 "약간의 성능 손실"을 저자 스스로 명시.

- **3D 재구성**: ETH3D Overall **0.577** — [[CUT3R]] 1.411을 크게 앞서고 **VGGT 0.686보다도 우수**. 반면 7-Scenes Acc는 0.129로 **CUT3R 0.126에 근소 열세**(Comp·NC는 우세), NRGBD는 대체로 우세.
- **단일프레임 깊이**(Tab.4): 4개 벤치 전부에서 스트리밍 SOTA. Sintel 0.254/68.5는 **오프라인 VGGT(0.276/67.5)도 상회**.
- **비디오 깊이**(Tab.5): Sintel·Bonn은 CUT3R 능가·VGGT에 근접. **KITTI는 0.173/72.1로 CUT3R(0.118/88.1)·Point3R보다 나쁨** — 명확한 약점.
- **카메라 포즈**(Tab.6): ScanNet ATE 0.048·TUM-dynamics 0.026으로 스트리밍 최고. **Sintel은 ATE 0.219로 CUT3R 0.213에 근소 열세**.
- **효율**(Fig.2·Tab.7): 40프레임 시점 현재 프레임 처리에 **216ms/6.6GB** vs VGGT 2089ms/11.4GB. 단 **프레임이 늘수록 캐시가 커져 시간·메모리가 함께 증가**(1프레임 63ms/2.1GB → 40프레임 216ms/6.6GB) — CUT3R는 상태가 고정이라 ~102ms로 평평하다. **긴 시퀀스에선 CUT3R가 유리**해지는 교차점이 존재.
- **캐시의 효과**(Tab.14): ETH3D 40프레임 마지막 프레임 지연 **4.7s → 0.07s**, 정확도는 **완전 동일**(0.753). 캐시가 근사가 아니라 등가 계산임을 보이는 깔끔한 검증.
- **증류의 효과**(Tab.9): 같은 예산에서 KD 없으면 7-Scenes Acc 0.202, KD 있으면 **0.129**(교사 0.088). 증류가 causal 학습의 실질적 가능 조건.
- **긴 시퀀스 대책**(Tab.8, 200프레임): **윈도우 스트리밍**(50프레임 청크 후 예측 extrinsic으로 정렬)이 가장 좋다 — Acc 0.054·219ms·8.2GB로, 무pruning(0.058·733ms·**25.3GB**)보다 **빠르고 가볍고 정확**. K-최근접 프레임 캐싱은 K=50에서 크게 열화(0.157).
- **강건성 부록**: 루프 클로저 드리프트·**스트림 중단**(중간 25프레임 제거)·**노이즈 마스킹**(0/10/25%) 모두 CUT3R보다 낫거나 완만한 열화.
- **동시기 STream3R 비교**(Tab.15~17): 대체로 대등, NRGBD는 STream3R 우세. 저자 논점은 성능이 아니라 **자원** — STream3R는 29개 데이터셋·8×A100·7일, 본 논문은 **13개·4×A800·7일**로 대등에 도달했다는 것(증류의 값어치).

## 한계 (저자 명시)
- **캐시 토큰이 프레임 수에 비례해 누적** → 장기 시퀀스에서 메모리·연산이 급증, 경량·모바일 배포가 어렵다. 메모리 압축이 후속 과제.
- 실패 사례: 심한 동적 가림, 격렬한 자기운동 → 드리프트·위치추정 실패.

## 관련
- **직접 기반(research)**: [[VGGT]] — 아키텍처·헤드·손실을 그대로 계승하고 **전역 attention만 causal로 교체**. 동시에 **교사 모델**이기도 하다(증류). 즉 "VGGT를 스트리밍용으로 증류한 버전"이 가장 정확한 위치 / [[VGGT-Ω]] — 같은 VGGT 후속이나 방향이 반대(**백본 스케일업**·오프라인 정확도). 스트리밍 축의 후속이 본 노트.
- **경쟁 축(research)**: [[CUT3R]] — 온라인의 다른 답. **명시적 상태(고정 크기) vs 암묵적 KV 캐시(증가)** 라는 대비가 정확하다. 정확도는 StreamVGGT가 대체로 우세하나 **장기 시퀀스 비용은 CUT3R가 평평**해 유불리가 갈린다 / Spann3R·Point3R·STream3R — 같은 스트리밍 클러스터(vault 노트 없음, 데이터 갭) / [[InfiniteVGGT]] — **본 노트가 스스로 밝힌 한계(캐시 누적)를 정면으로 푼 후속**. 학습 없이 KV 캐시를 key 다양성으로 솎아 유계로 만든다. 본 노트의 대책(윈도우·K-최근접)이 **프레임 단위**라면 InfiniteVGGT는 **토큰 단위**.
- **계보(research)**: [[DUSt3R]]·[[MASt3R]] — pairwise 원형이자 비교군 / [[MONST3R]] — 동적 pairwise 비교군 / [[Any4D]] — 같은 VGGT 계열 alternating attention을 쓰되 **오프라인 N뷰 배치**로 4D를 푼다.
- **개념(다른 영역)**: [[Transformer]] — causal mask·KV 캐시가 곧 자기회귀 LM의 그것 / [[ViT]]·[[DINO]] — 패치 인코더 / [[SfM-COLMAP]] — 오프라인 BA 대비 저지연 논거의 출발점 / [[Radiance Field-Volume Rendering]] — 비교 대상 NeRF류의 오프라인 최적화 성격.
- **출처 메타**: [[2026-08-22-StreamVGGT-논문]]
