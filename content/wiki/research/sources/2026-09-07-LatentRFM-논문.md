---
title: 2026-09-07 LatentRFM 논문 (Weijler et al. TU Wien·FBK·Imperial 2026)
area: research
created: 2026-09-07
sources: [LatentRFM.md]
tags: [research, generative, flow-matching, riemannian, manifold, VGGT-계보, source, paper]
---

# LatentRFM 논문 (출처 메타)

- **원본**: `raw/LatentRFM.md` (2484줄, PDF 추출본 25p, 이미지 `raw/assets/LatentRFM/`)
- **서지**: Lisa Weijler, Irene Ballester, Guofeng Mei, Tolga Birdal, Pedro Hermosilla. *Latent Riemannian Flow Matching for Geometry-Grounded 3D Foundation Models*. arXiv:2607.19120v1 (2026.07.21). TU Wien · Fondazione Bruno Kessler · Imperial College London.
- **진입 판정**: [통과] / **영역**: research (VGGT 백본 생태계 — 잠재공간 생성 분기)
- **학회 미표기**: raw에 "Preprint"만. 학회 정보 없음.
- **통독 범위**: 25p 전체 — 본문(§1~5) + References + Appendix A.1(RCFM 정의 1~5·평행이동 동치 증명·최적 커플링 RFM) + B.1(RGB 헤드 구조·손실·분포정합 미세조정) + B.2(baseline 재현 설정) + C.1~C.4(공통 격자 통일·스케일 정렬·가시/생성 영역 분할·중첩 등급 임계) + D.1~D.2(예측 타깃·ODE 스텝 ablation).
- **raw 품질 이슈**: 수식이 LaTeX 소스 파편(`\ label {eq:...}` 등 공백 삽입)으로 추출돼 본문 흐름과 뒤섞임. 식 번호·문맥으로 복원했고, 노트에는 복원 신뢰도가 높은 식(초구 정의·Exp/Log·조건부 속도장)만 실었다. 부록 A.9~A.15의 최적 커플링 RFM 식들은 **본 논문 최종 모델에 채택된 근거가 본문에 없어**(대안으로만 제시) 노트에서 제외.
- **자금 출처 기록**: Birdal은 UKRI EPSRC Future Leaders Fellowship, 계산자원은 UK AI Research Resource(AIRR).

## 핵심 takeaway
1. **LayerNorm이 다양체를 만든다**: VGGT DPT 헤드 앞의 층별 LayerNorm은 평균 제거(zero-mean 초평면 투영) + 노름 $\sqrt C$ 고정 = **초구 투영**. 그래서 잠재는 네 개 zero-mean 초구의 곱다양체이고, 이는 manifold **가설**이 아니라 아키텍처가 강제한 **명시적** 구조다. → [[LatentRFM]]
2. **유클리드 FM은 실패한다**: $\mathbb R^{4C}$ 경로가 초구 내부 저밀도 영역을 지나 mode collapse. ablation(Tab.5)에서 외형이 가장 크게 무너짐(LPIPS +44%).
3. **하류 표현에 커밋하지 않음**: 가우시안·메시·비디오 VAE 잠재로 내리지 않고 잠재에 머문 채 생성 → 동결 DPT 헤드가 그대로 기하를 디코딩. VGGT엔 RGB 출력이 없어 RGB DPT 헤드를 별도 학습해야 했다.
4. **가장 강한 수치는 OOD**: ETH3D(장면 7× 큼)에서 Chamfer 46.37 vs Gen3R 177.7, 스케일정규화 Rel% 1.233 vs 8.560.
5. **리만화하면 파라미터화 선택이 무의미해진다**: x-예측 vs v-예측 격차가 유클리드 0.045 → 리만 0.003. "기하가 파라미터화를 지배한다."
6. **평가 프로토콜 자체가 재사용 가치**: 방법별 FOV·해상도를 **아무도 업샘플되지 않는 공통 격자**로 통일 + GT 기하로만 정의된 VISIBLE/GENERATED 마스크 + 생성영역 한정 FID.

## 주의 · 범위 한정
- 비교군이 **DepthSplat·Gen3R 둘뿐**이다. 우위 주장은 이 두 방법 대비로만 읽어야 한다.
- **RE10K two-sided RGB는 명확한 열세**(PSNR 17.53 vs DepthSplat 24.61). 중첩이 매우 높은 전방 이동 구간에선 명시적 GS가 강하다. 저자도 "VGGT 토큰이 기하용으로 최적화돼 RGB 헤드가 전용해야 한다"고 인정.
- 저자는 "최초"를 주장하지 않고 "실행 가능한 패러다임 확립"이라 표현 — [[raw-wiki-규칙]] §E 기준으로 우선권 충돌 없음.

## 후속 질문
- 초구 구조는 **post-LayerNorm 트랜스포머 특징 일반**의 성질이다. [[VGGT-Ω]](DINOv3 백본·register attention)나 [[StreamVGGT]](causal 캐시)의 잠재에도 같은 곱다양체 구조가 성립하는가? 성립한다면 이 프레임워크는 백본 교체에 무관해진다.
- 한 번에 목표 뷰 하나만 생성한다. 공동 다중뷰 생성으로 확장하면 [[C4G]]·[[NeoVerse]] 식 4D 생성과 어디서 만나는가?
- 샘플링 반복으로 **미관측 영역 불확실도 분포**를 얻는다는 제안이 실험으로는 없다. [[VGGT]] 계열의 결정론적 출력에 신뢰도를 붙이는 실용 경로로 유망.
- 동시기 **VGGT-World**도 이 공간에서 **속도예측 flow matching이 불안정**하다고 독립 보고했다(본 논문은 리만화로, VGGT-World는 다른 방식으로 대응). 같은 현상에 대한 두 진단을 대조할 필요.
- 부록의 **최적 커플링 RFM**(식 A.9~A.15)은 정식화만 있고 채택 여부·실험이 없다. 왜 쓰지 않았는지 raw로는 알 수 없음.
