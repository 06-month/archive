---
title: OmniVGGT (임의 개수 보조 기하 모달리티를 받는 공간 파운데이션 모델)
area: research
created: 2026-08-22
sources: [OmniVGGT.md]
tags: [research, feed-forward, multi-modal, adapter, zero-conv, VLA, robotics, VGGT-계보]
---

# OmniVGGT: 있는 기하 단서는 다 쓰자

> Haosong Peng\*, Hao Li\*, Yalun Dai, Yushi Lan, Yihang Luo, Tianyu Qi, Zhengshen Zhang, Yufeng Zhan, Junfei Zhang, Wenchao Xu, Ziwei Liu (HKUST · NTU · SYSU · NUS · Alibaba Group). *"OmniVGGT: Omni-Modality Driven Visual Geometry Grounded Transformer"*, arXiv:2511.10560v2 (2025.11.14). 프로젝트: livioni.github.io/OmniVGGT-official (출처: [[2026-08-22-OmniVGGT-논문]])

**한 줄 요약**: 3D 파운데이션 모델은 대개 **RGB만** 받는데, 현실에선 깊이(VR/AR RGB-D·LiDAR)·intrinsic·포즈(로봇)가 **이미 있는 경우가 많다**. 선행 Pow3R가 멀티모달을 시도했으나 **쌍 입력에 최대 2개**로 제한된다. OmniVGGT는 [[VGGT]] 위에 **GeoAdapter**를 붙여 임의 개수의 보조 기하 모달리티를 주입하고, **확률적 멀티모달 융합**으로 학습해 추론 시 어떤 조합이든 받는다. 핵심 기교는 **zero-initialized convolution** — 파운데이션 모델의 표현 공간을 깨뜨리지 않고 점진적으로 정보를 흘려넣는다. 보조 입력이 **없을 때도 VGGT를 능가**한다는 게 이 논문의 가장 중요한 결과. (출처: [[2026-08-22-OmniVGGT-논문]])

## GeoAdapter (§4.2)
설계의 출발점은 **깊이와 카메라의 성질이 다르다**는 것 — 깊이는 픽셀별 dense 단서지만 **카메라 포즈는 전역 속성**이라, 인코딩된 3D 카메라 정보를 그냥 주입하면 대규모 파운데이션 모델의 특징 공간이 흔들려 학습 초기에 무너진다.

**Camera Adapter**
1. 첫 카메라를 원점으로 좌표계 정렬 → 나머지 카메라의 평균 거리 $s$로 **정규화**.
2. intrinsic·정규화 포즈를 $g=\{q,t,f\}$(쿼터니언·평행이동·FoV)로 파라미터화 → AA 블록마다 **독립된 카메라 인코더**($L{+}1$개, 각 단일 선형층)로 보조 카메라 토큰 생성.
3. **zero-conv** 통과 후 카메라 토큰에 덧셈: $e'_{c,i,l}=e_{c,i,l}+ZC_l(m_i e^{aux}_{c,i,l}+(1-m_i)e^{plh}_c)$. 정보가 없는 이미지엔 **placeholder 토큰**(영벡터).

**Depth Adapter**
1. 배치 단위로 유효 픽셀 평균 깊이로 정규화, 마스크와 채널 결합 $X=[D;M]$.
2. **단일 conv(kernel 14)** 로 patchify해 spatial token 차원에 맞춤.
3. **zero-conv 없이** spatial token에 바로 덧셈 — ablation에서 깊이 분기에 zero-conv를 붙이면 **모델이 깊이를 노이즈로 해석해** 이득이 줄었다(Tab.7의 (c)). 카메라엔 필수, 깊이엔 해로운 **비대칭**이 이 논문의 실증적 발견.

총 추가 파라미터 **26.8M**. 추론 속도는 보조 입력이 여럿이어도 **VGGT와 동급(~0.2s)**.

## 확률적 멀티모달 융합 (§4.3)
길이 $S$ 시퀀스마다 카메라 GT 개수 $Q\sim U[0,S]$를 뽑아 **앞쪽 $Q$장**에, 깊이 GT 개수 $O\sim U[0,S]$를 뽑아 **무작위 인덱스**에 배정. 추가로 배치의 **10%는 RGB만** 처리해 보조 없는 경우를 안정화. 저자 주장의 핵심은 이 확률적 배정이 단순한 학습 편의가 아니라 — 모델이 **보조 단서에 과적합해 입력→출력 사상을 외우는 대신, 더 일반적이고 견고한 공간 표현을 배우게** 만든다는 것. RGB-only 성능이 VGGT를 넘는 사실이 그 근거로 제시된다.

## 결과 (2025.11 기준, 벤치마크 명시)
> §E: "임의 개수 보조 입력을 받는 최초"는 `저자 주장`(Pow3R는 쌍·최대 2개 대비, 2025.11 기준).

- **보조 정보 비율 실험**(Tab.1, Sintel zero-shot·100장면 10장씩): 보조 없이도 VGGT를 앞선다(Abs Rel 0.722→**0.558**). 깊이 30%만 넣어도 Abs Rel **69.71% 감소**(0.558→0.169). **깊이를 넣으면 포즈도 좋아진다**(깊이 100%에서 AUC@30° +6.33) — 입력→출력 직결 사상이 아니라 공간 표현 자체가 개선된다는 주장의 근거. ARKitScenes·OmniWorld-Game에서도 재현.
  > 단 **비대칭이 있다**: 깊이 주입은 깊이·포즈 모두 개선하지만, 카메라 주입은 포즈를 크게 올리고 **깊이는 거의 그대로**(0.558→0.553).
- **단안 깊이**(Tab.2, zero-shot): RGB-only로 Sintel 0.250/68.2·NYU-v2 0.058/95.8로 [[VGGT]](0.271/67.7, 0.060/94.8)·[[CUT3R]]·[[MONST3R]] 상회. 깊이 100% 투입 시 Bonn·NYU-v2에서 **δ 99.9%**. Pow3R w/D(99.7·99.8)와의 격차는 근소.
- **다중뷰 깊이**(Tab.3, Robust-MVD 프로토콜): RGB-only 평균 rel 2.1/τ 85.9로 VGGT(2.0/85.8)와 **사실상 동률**. 깊이 투입 시 평균 **1.0/94.8**로 도약. 흥미롭게도 **(K+RT)만 넣으면 개선이 없다**(2.1/85.9) — 깊이가 다중뷰 깊이 과제의 병목임을 시사.
- **카메라 포즈**(Tab.4): RGB-only Re10K AUC@30° **85.9**·CO3Dv2 **88.4**로 VGGT(85.3/88.2) 근소 상회. K+RT 투입 시 88.5/93.4. **Pow3R 대비 Re10K에서 최대 16% 우위이면서 약 30× 빠름**(0.2s vs >7s).
- **3D 재구성**(Tab.5, 7-Scenes 희소 3~5뷰): RGB-only Acc 0.104(VGGT 0.087에 **열세**). 그런데 **카메라 투입 시 0.036으로 65.4% 개선**되며 전 baseline을 크게 앞선다. 저자 해석 — 7-Scenes는 뷰 중첩이 거의 없어 **from-scratch 포즈 추정이 심각한 병목**이고, 보조 포즈가 그 병목을 정확히 푼다.
- **VLA 응용**(Tab.6, CALVIN·Kosmos-VLA 1.6B): 공간 토큰을 VLM 토큰과 융합. ABCD→D에서 Avg.Len **4.08**(점군 인코더 baseline 4.04). zero-shot ABC→D에서 **RGB-only 3.92 vs Kosmos w/RGB 3.49(+0.43)** 로 큰 폭. 단 **ABC→D에서 rgb-d끼리는 3.96 vs 3.97로 사실상 동률**(근소 열세) — 저자가 강조하는 건 RGB-only 비교 쪽이다.
- **학습**: 19개 데이터셋, VGGT 가중치 초기화, **32×A100 10일**. 배치마다 2~24 프레임(총 24 고정), **카메라 포즈 유사도로 순위를 매겨 앵커 프레임 주변에서 샘플링**.

## 관련
- **직접 기반(research)**: [[VGGT]] — 아키텍처($L{=}24$ AA 블록)·헤드·손실을 그대로 쓰고 **어댑터만 덧붙인다**. 가중치도 VGGT 초기화. "VGGT + 멀티모달 입력"이 정확한 위치 / [[DUSt3R]]·[[MASt3R]]·[[CUT3R]]·Fast3R·Spann3R — 관련연구·비교군으로 인용된 공간 파운데이션 계보.
- **직접 대조군(research)**: Pow3R — 유일한 선행 멀티모달 시도이나 **쌍 입력·최대 2개**. OmniVGGT의 존재 이유이자 주 비교 대상. ⚠️ vault 노트 없음(데이터 갭).
- **VGGT 생태계 내 위치(research)**: [[VGGT-Ω]] — **백본을 키우는** 스케일업 축. OmniVGGT는 백본을 그대로 두고 **입력 modality를 넓히는** 직교 축이라, 둘은 결합 가능한 방향 / [[StreamVGGT]]·[[InfiniteVGGT]] — 시간·메모리 축 / [[IGGT]] — 의미 축. 넷을 나란히 놓으면 VGGT 후속의 확장 방향이 **모델 크기·입력 모달리티·시퀀스 길이·출력 의미** 넷으로 갈린다.
- **어댑터 계보(research)**: zero-conv를 통한 점진적 주입은 ControlNet 계열의 기법을 3D 파운데이션 모델에 옮긴 것. [[C3G]]의 **value projection만 학습**(attention 동결)과 같은 부류의 "사전학습 표현을 깨지 않고 새 신호를 얹는" 전략 / [[DGGT]] — 반대로 attention 특징만으론 부족해 **원본 DINO 특징을 융합**한 사례. 둘 다 "파운데이션 특징을 어떻게 건드릴 것인가"의 서로 다른 답.
- **로보틱스 연결(research)**: [[VGGT-Ω]]의 register token을 OpenVLA-OFT에 붙여 LIBERO 성공률을 올린 실험과 **같은 종류의 응용**(3D 표현 → VLA). 두 논문 모두 "공간 표현이 조작 정확도를 올린다"를 주장하나 벤치마크가 달라(CALVIN vs LIBERO) 직접 비교 불가.
- **개념(다른 영역)**: [[Transformer]]·[[ViT]] — alternating attention·토큰 주입 / [[DINO]] — 패치 토크나이저 / [[위치인코딩-positional-encoding]] — 카메라를 $\{q,t,f\}$로 파라미터화해 토큰화하는 방식 / [[SfM-COLMAP]] — 비교군이자 intrinsic·포즈가 실제로 조달 가능한 경로.
- **출처 메타**: [[2026-08-22-OmniVGGT-논문]]
