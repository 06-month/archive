---
title: LatentRFM (VGGT 잠재공간 위의 리만 flow matching 3D 생성)
area: research
created: 2026-09-07
sources: [LatentRFM.md]
tags: [research, generative, flow-matching, riemannian, manifold, VGGT-계보, novel-view-synthesis, sparse-view]
---

# LatentRFM: VGGT의 잠재공간은 유클리드가 아니라 초구의 곱이다

> Lisa Weijler, Irene Ballester, Pedro Hermosilla (TU Wien) · Guofeng Mei (Fondazione Bruno Kessler) · Tolga Birdal (Imperial College London). *"Latent Riemannian Flow Matching for Geometry-Grounded 3D Foundation Models"*, arXiv:2607.19120v1 (2026.07.21, Preprint). (출처: [[2026-09-07-LatentRFM-논문]])

**한 줄 요약**: [[VGGT]] 같은 기하 파운데이션 모델은 **결정론적 feed-forward**라서 입력 뷰가 직접 뒷받침하지 않는 영역을 만들어내지 못한다. 반대로 3D 생성 모델은 강한 기하 prior가 없어 다중뷰 불일치에 시달린다. 이 논문은 **VGGT의 잠재공간에서 직접 flow matching**을 돌려 둘을 잇는다 — 가우시안·메시·비디오 VAE 같은 **명시적 하류 표현에 커밋하지 않는 것**이 요지. 단 그 공간에 유클리드 flow matching을 그대로 쓰면 **mode collapse**가 난다. VGGT 토큰이 **네 개의 zero-mean 초구의 곱다양체(product manifold)** 위에 살기 때문이며, 논문은 이 다양체 위의 **조건부 리만 flow matching(RFM)**으로 이를 해결한다. (출처: [[2026-09-07-LatentRFM-논문]])

## 핵심 관찰 — LayerNorm이 만드는 초구 (§3.2)
잠재공간의 정의부터 특이하다. 저자들은 **DPT 헤드의 입력**, 즉 VGGT 인코더의 4·11·17·23번 attention 층 출력 $h_i$의 concat($C{=}2048$, 총 $x\in\mathbb{R}^{8192}$)을 잠재로 잡는다. 디코딩 단계의 비싼 self/cross-attention을 건너뛰기 위해서다.

여기서 각 $h_i$는 DPT 헤드에 들어가기 전 **별도의 LayerNorm**을 통과한다. LayerNorm은 ① 토큰별 평균 제거(= zero-mean 초평면 $H=\{z:\langle\mathbf 1,z\rangle=0\}$로의 직교 투영) ② 노름을 $\sqrt C$로 고정 — 즉 **초구 $\mathcal S^{C-2}=\{x:\|x\|_2=\sqrt C,\ \langle\mathbf 1,x\rangle=0\}$로의 투영**이다. 따라서 전체 잠재공간은
$$\mathcal M=\left(\mathcal S^{C-2}\right)^{K},\quad K=4$$
**다양체 구조가 가설이 아니라 명시적**이라는 점이 이 논문의 지렛대다. 고차원 잠재가 확산·flow matching에 어렵다는 통설은 보통 manifold hypothesis로 설명되지만, 여기선 정규화 층이 그 다양체를 **직접 만들어낸다**. $\mathbb R^{4C}$ 위의 유클리드 FM은 확률 경로를 초구 **내부의 저밀도 영역**으로 밀어넣어 mode collapse와 디코딩 모호성을 낳는다.

지수·로그 사상은 블록별로 닫힌 형식($\mathrm{Exp}_x(v)=\cos\|v\|\,x+\frac{\sin\|v\|}{\|v\|}v$, $\theta=\arccos\langle x,y\rangle$)이고, 접공간 투영 $\Pi_x(p)=p-\langle\mathbf 1,p\rangle\mathbf 1/C-\langle x,p\rangle x$가 zero-mean·직교 제약을 함께 건다. 곱다양체이므로 모든 사상이 **4블록에 독립적으로** 적용된다.

## 조건부 RFM과 구조 (§3.3~3.4)
- **조건**: 컨텍스트 토큰 $c=\{c^{(1)},\dots,c^{(N)}\}$(**unposed**, 순서 무관, $N{=}1$도 가능) + 목표 카메라 상대 포즈 $\pi\in SE(3)$ 하나. 목표 속도장 $u_t(x\mid x_1)=\frac{1}{1-t}\mathrm{Log}_x(x_1)$은 **끝점에만 의존**하므로 조건은 학습쌍의 결합분포를 바꿀 뿐 측지선 자체는 바꾸지 않는다.
- **구현 요령**: $u_t$를 gradient 형태가 아니라 **평행이동(parallel transport)** 형태 $P_{x_0\to x_t}(\mathrm{Log}_{x_0}(x_1))$로 계산 — 등속 측지선에서 동치이면서 $t\to1$ 근처의 $1/(1-t)$ 발산을 피한다.
- **네트워크**: 약 **50M 파라미터** 트랜스포머($D{=}512$), 4개 구 성분을 각각 $\mathbb R^{D/4}$로 사영해 concat. 블록 배열 SA-CA-SA×4-CA-SA×4. SA는 RoPE + 시간 $t$를 **AdaLN**으로 주입, CA는 잠재 query가 컨텍스트 토큰을 K·V로 참조하며 목표 포즈 $\pi$는 **ProPE**(Cameras as Relative Positional Encoding)로 CA에 직접 주입. 출력은 $\Pi_{x_t}$로 접벡터화.
- **디코딩**: 기하는 **동결된 DPT 헤드** 그대로. VGGT엔 RGB 출력이 없어 **RGB 헤드를 따로 학습**했고(DPT 변형 3곳 수정: 4× 업샘플을 2×+2× 2단계로, 마지막 1×1을 3×3으로, 출력단 위치임베딩 제거 — 모두 블러·체커보드 아티팩트 대응), 추론 시 흐름이 만든 토큰과 GT 토큰의 분포 차를 메우려 **혼합 데이터로 1k 스텝 분포정합 미세조정**을 붙였다.
- **학습**: RE10K + ScanNet++ **59,103 장면**(장면당 등간격 150프레임), 320k 스텝, **16×H100**, 배치 256. 균등 $t$ 대신 **노이즈 쪽으로 치우친 shifted uniform**($t=\tau/(\tau+s(1-\tau))$, $s{=}6.0$). 추론은 리만 Euler **20스텝 · 0.88초**(RTX A6000).

## 결과 (2026.07 기준, 벤치마크·비교군 명시)
> §E: 논문은 "최초"를 주장하지 않고 *"latent-space flow matching on geometric foundation models를 3D 생성의 **실행 가능한 패러다임**으로 확립"* 이라 표현한다. 비교군은 **DepthSplat·Gen3R 단 둘**이며 평가는 ScanNet++·RE10K(각 50장면)·ETH3D(13장면) 한정.

- **깊이 NVS**(ScanNet++, Tab.1): 모든 설정에서 두 baseline을 앞선다(예: two-sided N=4 high overlap RMSE **0.200** vs DepthSplat 0.378). **저중첩 성능이 baseline의 고중첩 성능보다 낫다.** high→low 전환 시 $\delta$ 하락폭이 최소(**7.3%** vs DepthSplat 14.9% · Gen3R 18.1%) — 압축 단계 없이 기하 파운데이션 잠재에서 직접 도는 것의 이득으로 해석.
- **RGB NVS**: ScanNet++에선 대체로 우위이고 저중첩일수록 격차가 커진다. **그러나 RE10K two-sided에선 DepthSplat이 크게 앞선다**(N=2 PSNR 24.61 vs 우리 17.53; N=4 24.20 vs 17.89). RE10K는 전방 이동 위주라 중첩이 매우 높아(union ≥0.87) 재구성 문제가 well-posed해지는 구간. 저자 해석: VGGT 토큰이 **기하용으로 최적화**돼 있어 RGB 헤드가 외형을 "전용(repurpose)"해야 한다.
  > ⚠️ 즉 이 방법의 우위는 **기하 + 저중첩·큰 카메라 이동** 조건에 걸린다. 고중첩 RGB 품질은 명시적 GS 방법이 여전히 강하다.
- **3D scan 생성**(Tab.4, 컨텍스트+생성 프레임을 한 점군으로 융합): Chamfer ScanNet++ **11.20** vs Gen3R 20.03(−44%), ETH3D **46.37** vs 177.7(−74%). 장면이 약 7× 큰 OOD인 ETH3D에서 스케일정규화 Rel%가 1.233으로 안정(Gen3R 8.560) — **OOD 일반화 격차**가 이 논문의 가장 강한 수치.
- **유클리드 vs 리만**(Tab.5, ScanNet++ two-sided N=2 high overlap): 유클리드로 바꾸면 전 지표 하락, **외형이 가장 크게 망가진다**(LPIPS 약 44%↑, RGB FID 약 29%↑, 깊이는 11~18%). 다양체 구조 모델링이 부수적이 아니라 **본질적**이라는 근거.
- **예측 타깃 ablation**(Tab.D.1): 유클리드에선 v-예측이 확실히 낫지만(RMSE 0.270→0.225) **리만에선 순서가 뒤집혀 x-예측이 근소 우위**이고 격차 자체가 작다(RMSE 차 0.003 vs 0.045). 저자 해석 — 흐름을 다양체에 묶어두면 **파라미터화보다 기하가 지배**한다. 최종 모델은 x-예측.
- **ODE 스텝 수**(Tab.D.2): 5~100스텝에서 RMSE 변동 0.02 미만으로 **거의 평평**. 깊이는 오히려 적은 스텝이 근소 유리(가시영역은 이미 컨텍스트로 잘 구속됨), RGB 디테일은 많은 스텝이 유리 → 절충으로 20스텝.

## 평가 프로토콜이 이 논문의 숨은 기여
비교 대상마다 전처리 해상도·FOV가 달라 per-pixel 지표가 원래 비교 불가인데, 논문은 세 방법이 **모두 예측하는 영역의 교집합**을 잡고 **어느 방법도 업샘플되지 않는** 가장 성긴 네이티브 해상도로 공통 격자를 만든다(ScanNet++·ETH3D 215×256, RE10K 256×256). 나아가 목표 뷰를 **VISIBLE / GENERATED / UNKNOWN**으로 나누는데, 이 마스크는 **GT 기하에만 의존**해 방법 간 동일하다. 재구성 지표는 가시영역에서, **FID는 생성영역만** GT 위에 합성해 계산 — "복원을 잘한 것"과 "그럴듯하게 지어낸 것"을 분리하려는 설계. 중첩 등급도 회전(FoV 상대)·측방/광축 이동 3측도로 정의하고 실제 픽셀 커버리지를 함께 보고한다(ScanNet++ 고중첩 union 0.82 → 저중첩 0.47).

## 한계 (저자 명시)
- **목표 뷰를 한 번에 하나만** 생성. 3D scan 실험에서 개별 디코딩 프레임끼리도 일관성이 유지됨은 보였으나, 공동 다중뷰 생성으로 가면 전역 일관성이 더 좋아질 것.
- 반대로 생성 프레임이므로 **흐름을 여러 번 샘플링하면 미관측 영역의 분포**를 얻는다 — feed-forward 모델엔 없는 **불확실도 추정** 경로로 저자가 지목.

## 관련
- **직접 기반(research)**: [[VGGT]] — 인코더·DPT 헤드 모두 **동결**해 쓰고, 그 LayerNorm이 만든 초구 구조가 방법의 전제. VGGT를 "특징 추출기"가 아니라 **생성이 벌어질 공간 그 자체**로 쓴 첫 사례군에 속한다 / [[DUSt3R]]·[[MASt3R]] — 계보 선행.
- **VGGT 생태계 내 위치(research)**: [[VGGT-백본-생태계]] ⑥ 잠재공간 생성. [[NeoVerse]]·[[C4G]]가 VGGT 특징을 **가우시안으로 내린 뒤** 영상 확산으로 정련하는 반면, 본 논문은 **잠재에 머문 채 생성**하고 하류 표현을 고르지 않는다 — 같은 "복원+생성" 목표의 정반대 진입점.
- **동결 파운데이션 특징을 어떻게 건드리나(research)**: [[OmniVGGT]] zero-conv 점진 주입 · [[C3G]] value projection만 학습 · [[DGGT]] 원본 DINO 특징 융합 · 본 노트 **특징 공간의 기하를 존중한 생성**. 네 답이 같은 질문의 변형.
- **주 비교군(research, vault 노트 없음 = 데이터 갭)**: **Gen3R**(arXiv 2601.04090) — 가장 가까운 동시기 연구. 역시 VGGT 토큰을 쓰지만 **유클리드 벡터로 취급**해 영상 확산 잠재로 변환하는 어댑터를 학습하며, 전체 카메라 궤적을 요구한다 / **DepthSplat** — MVS 코스트볼륨 + 3DGS, posed 2뷰 이상 필요([[MVSplat]]·[[pixelSplat]] 계열의 후속).
- **동시기·미수집(research 데이터 갭)**: **VGGT-World**(VGGT 토큰 예측 world model — 역시 속도예측 flow matching이 이 공간에서 불안정하다고 보고) · **GLD**(Depth Anything 3·VGGT 특징을 다중뷰 확산 잠재로) · **RAE**(Representation Autoencoders) · Kumar&Patel(DINOv2 임베딩이 초구에 있음을 지적한 동시기 연구) · latentSplat · ReconFusion · CAT3D.
- **개념(다른 영역)**: [[flow-matching-생성prior]] — flow matching·rectified flow의 토대. 본 논문은 그 **다양체 확장(RFM)**을 3D에 처음 끌어온 축이며, 개념 노트에 §리만 확장으로 요약해 두었다 / [[Drifting-Model-원스텝생성]] — 같은 "생성 경로를 어떻게 잡을까" 축의 다른 답(추론 반복 대신 학습 시간 분포 진화) / [[Transformer]]·[[ViT]] — SA/CA 백본 / [[위치인코딩-positional-encoding]] — RoPE(공간) + ProPE(카메라를 상대 위치 인코딩으로) 이중 사용 / [[3D-Gaussian-Splatting]]·[[NeRF]] — 명시적 표현에 커밋하는 대안 진영.
- **출처 메타**: [[2026-09-07-LatentRFM-논문]]
