---
title: Flow Matching·생성 prior (Diffusion/Rectified Flow)
area: concepts
created: 2026-07-25
sources: [NeoVerse.md, C4G.md, LatentRFM.md]
tags: [concept, generative-model, flow-matching, rectified-flow, riemannian, manifold, diffusion, video-diffusion, LoRA]
---

# Flow Matching · 생성 prior (확산·정류 흐름)

**한 줄 요약**: 3D/4D 복원 연구가 "관측→기하"를 넘어 **생성(generation)**으로 확장되며 공통으로 차용하는 **2D/영상 생성 prior**의 개념 묶음. 확산(diffusion)·**flow matching**·**rectified flow**는 노이즈↔데이터 사이 경로를 학습하는 생성 모델 계열이고, 이를 사전학습된 대형 모델(Flux·Wan 등)로 가져와 파노라마 인지·novel-view 보강·4D feature lifting에 재활용한다. courses(수학 기초)와 research(3D 생성)를 가로지르는 공통 도구.

## Flow Matching / Rectified Flow
- **생성 모델의 목표**: 단순 분포(가우시안 노이즈 $z_0$)에서 데이터 분포($z_1$)로 가는 변환을 학습.
- **Flow Matching**: 시점 $t$의 잠재 $z_t$에서 **속도 벡터장(velocity) $v_t$**를 예측하도록 학습하고, 추론 시 ODE $z_1=z_0+\int_0^1 v_t\,dt$를 적분해 샘플 생성. 확산의 확률미분방정식(SDE)을 결정론적 ODE로 단순화한 관점.
- **Rectified Flow**: 노이즈-데이터를 **직선 경로**로 잇도록 흐름을 "곧게 펴" 적은 적분 스텝으로 고품질 생성. Stable Diffusion 3·Flux·Wan 등 최신 대형 생성모델의 학습 목표(velocity 예측 $v=z_1-z_0$).
- **DiT(Diffusion Transformer)**: 확산/flow의 backbone을 U-Net 대신 [[Transformer]]([[ViT]] 계열)로 구성. Flux·Wan이 채택.

## 리만 확장 (RFM) — 잠재가 유클리드가 아닐 때
- **문제**: 위 정식화는 잠재가 $\mathbb R^n$이라고 가정한다. 그런데 사전학습 모델의 특징은 흔히 **정규화 층 때문에 초구 위에** 놓인다(post-LayerNorm 토큰, DINOv2 임베딩 등). 이때 유클리드 직선 경로는 **데이터가 없는 초구 내부**를 관통해 mode collapse와 디코딩 모호성을 낳는다.
- **Riemannian Flow Matching**: 다양체 $\mathcal M$ 위에서 직선을 **측지선**으로 바꾼 flow matching. 조건부 목표 속도장은 $u_t(x\mid x_1)=\frac{1}{1-t}\mathrm{Log}_x(x_1)$이고, 보간점은 $x_t=\mathrm{Exp}_{x_0}(t\,\mathrm{Log}_{x_0}(x_1))$. 추론은 유클리드 Euler 대신 **리만 Euler**($x_{t+\Delta t}=\mathrm{Exp}_{x_t}(\Delta t\,v)$)로 적분해 경로가 다양체를 벗어나지 않게 한다.
- **구현 요령**: $1/(1-t)$가 $t\to1$에서 발산하므로 목표 속도를 **평행이동** 형태 $P_{x_0\to x_t}(\mathrm{Log}_{x_0}(x_1))$로 계산(등속 측지선에서 동치).
- **부수 효과**: 흐름을 다양체에 묶어두면 **예측 타깃(x-예측 vs v-예측) 선택의 영향이 거의 사라진다** — 유클리드에선 v-예측이 확실히 유리하지만 리만에선 격차가 한 자릿수 소수점으로 줄어든다(출처: [[LatentRFM]]).
- **적용 범위**: 원래 단백질 백본·분자 도킹·재료·인체 포즈 등 **구조화된 상태공간** 생성에서 쓰이던 도구다. 3D Vision으로는 [[LatentRFM]]이 기하 파운데이션 모델 잠재에 가져온 사례.

## 3D/4D 연구에서의 재활용 패턴
- **사전학습 prior 재활용**: 대규모로 학습된 2D/영상 생성 prior를 **인지·복원 보강**에 전용. 처음부터 학습하는 것보다 강한 일반화.
- **경량 적응(LoRA)**: Low-Rank Adaptation — 사전학습 가중치를 동결하고 저랭크 행렬만 학습해 태스크·모달리티별로 값싸게 적응. 어댑터 여러 개를 갈아끼워 멀티태스크 지원.
- **조건 주입(control branch)**: ControlNet 류 — 생성모델 본체는 동결하고 별도 분기로 조건(depth·mask·카메라 등)을 넣어 제어. distillation 가속과 호환.

## 이 개념을 쓰는 연구 (research, 다른 영역)
- [[NeoVerse]] — **rectified flow + video diffusion**(Wan-T2V 14B)으로 degraded novel-view를 고품질 영상으로 생성, **control branch만 학습**(본체 동결).
- [[C4G]] — feed-forward 4D 복원 후 **VDM(video diffusion, Wan2.1-VACE)**으로 디테일 refine. query token 기반 4D feature lifting.
- [[LatentRFM]] — **리만 FM**을 [[VGGT]] 잠재(네 초구의 곱다양체)에 직접 적용. 위 둘이 생성 prior를 *외부에서 빌려* 정련에 쓰는 반면, 여기선 생성이 **기하 모델의 잠재 안에서** 일어나고 하류 표현(가우시안·메시·비디오 VAE)을 고르지 않는다.

## 관련
- **생성 backbone(다른 영역 아님, concept)**: [[Transformer]]·[[ViT]] — DiT의 토대. [[위치인코딩-positional-encoding]] — 시퀀스·2D 위치 조건.
- **대안 패러다임(concept)**: [[Drifting-Model-원스텝생성]] — 본 노트의 확산·flow matching이 **추론 시** 다단계 적분(ODE/SDE)을 전제하는 자리를, **학습 시간 분포 진화**로 대체해 1-NFE 추론을 얻음(둘 다 pushforward 관점은 공유). 다단계 refine 비용이 문제될 때의 대안 축.
- **대비 개념(concept)**: [[Radiance Field-Volume Rendering]] — 신경 렌더링(관측 재현) vs 생성 prior(새 콘텐츠 합성)의 대비.
- **주의**: 본 노트는 두 논문([[NeoVerse]]·[[C4G]])이 평문으로 의존하던 생성 개념을 묶은 **앵커 노트**. 개별 논문의 전용 raw는 미수집(수학적 정식화는 각 논문 부록 수준으로만 인용).
