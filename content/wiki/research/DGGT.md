---
title: DGGT (unposed 주행 영상 → feed-forward 4D 재구성)
area: research
created: 2026-08-22
sources: [DGGT.md]
tags: [research, feed-forward, 4D-reconstruction, driving, pose-free, gaussian-splatting, scene-editing, diffusion-refinement]
---

# DGGT: 포즈를 입력이 아니라 출력으로

> Xiaoxue Chen\*, Ziyi Xiong\*, Yuantao Chen, Gen Li, Nan Wang, Hongcheng Luo, Long Chen, Haiyang Sun†, Bing Wang, Guang Chen, Hangjun Ye, Hongyang Li, Ya-Qin Zhang, Hao Zhao (AIR Tsinghua · Xiaomi EV · HKU · BAAI). *"DGGT: Feedforward 4D Reconstruction of Dynamic Driving Scenes using Unposed Images"*, arXiv:2512.03004v1 (2025.12.02). 코드: github.com/xiaomi-research/dggt (출처: [[2026-08-22-DGGT-논문]])

**한 줄 요약**: 자율주행 로그를 **일상적 전처리 단계**로 쓰려면 4D 재구성이 빨라야 하는데, 동적 장면 기법은 대부분 per-scene 최적화(수십 분)에 의존한다. feed-forward 선행작 STORM도 **포즈를 요구하고 입력 프레임 수가 고정**이라 긴 로그에 못 쓴다. DGGT의 재정식화는 한 줄 — **카메라 포즈를 요구 입력에서 모델 출력으로 옮긴다**. 그러면 unposed 희소 이미지에서 임의 개수 뷰로 확장 가능해지고, 데이터셋별 궤적·카메라 구성에 과적합하지 않아 **zero-shot 전이가 강해진다**. 0.4초에 카메라·3D 가우시안·깊이·동적 맵을 뱉고 **인스턴스 단위 장면 편집**까지 지원. (출처: [[2026-08-22-DGGT-논문]])

## 방법 (§3)
**백본**: [[DINO]] 사전학습 특징 추출기 + **alternating attention**([[VGGT]] 계열)으로 $F_{attn}$ 생성. 학습 시 **특징 추출기와 camera head는 동결**, 나머지 헤드만 scratch 학습.
> 설계 디테일 하나가 중요: $F_{attn}$은 **고수준 의미 위주라 외형 복원에 필요한 디테일이 부족**하다. 그래서 Gaussian head엔 $F_{attn}$과 **원본 DINO 특징을 융합**해 넣는다($G^t=H_{gs}(F_{dino},F_{attn})$). 논문은 비교군 VGGT++의 부진 원인도 같은 이유(attention 특징에 RGB 디테일이 부족)로 지목한다.

**헤드 6종**: camera(extrinsic·intrinsic) · Gaussian(색·위치·회전·스케일·불투명도) · **lifespan** · dynamic(모션 마스크) · motion(3D 변위) · sky.

- **lifespan** $\sigma$: 픽셀 정렬 가우시안 15채널 중 하나. 시간에 따라 불투명도를 감쇠시킨다 — $o^{t'}=o^t\cdot e^{-\frac{1}{2}(t'-t)^2/\sigma^t}$. $\sigma$가 크면 오래 살아남는다. **정적 영역의 외형 변화(조명 변화 등)를 담는 장치**이지 동적 물체용이 아니라는 점이 요점. ablation에서 **가장 결정적**: 제거 시 PSNR 27.41→**24.21**.
- **sky 가우시안**: 반경 $r_{sky}$ 반구에 균일 배치, 색은 입력 이미지에 투영해 뽑고 경량 MLP로 정련. 무한 배경 처리용 별도 집합.
- **동적 분해**: $G^t_s=G^t\odot(1-M^t_d)$, $G^t_d=G^t\odot M^t_d$. 렌더 시 **전 프레임의 정적 가우시안 합집합 + 현재 프레임의 동적 가우시안 + sky**를 합친다 — 정적은 누적해 밀도를 얻고 동적은 현재만 쓰는 비대칭.
- **3D 모션 헤드**: STORM이 가우시안 **속도만** 모델링하는 것과 달리, 픽셀별 **전체 3D 궤적**을 예측해 비선형 운동을 담고 임의 중간 시각을 합성한다. 이미지 다중스케일 특징 + 가우시안 맵의 3D 점으로 **시공간 특징 구름**을 만들고, 동적 맵이 1인 픽셀을 query로 삼아 이웃-이웃 attention으로 궤적을 반복 정련. 중간 시각은 $\mu^{t_i}_d=\mu^{t_a}_d+\omega_{t_i}F(t_a,t_b)$로 선형 보간, 카메라는 평행이동 선형 + 회전 **SLERP**.
- **단일 스텝 확산 정련**: 동결 VAE 인코더 + UNet denoiser + **LoRA 파인튜닝 디코더**. 렌더 이미지와 입력 시퀀스에서 **무작위로 뽑은 참조 이미지**를 프레임 방향으로 concat해 잠재로 인코딩 → 정련. 손실은 $\ell_2$ + LPIPS + **VGG Gram 행렬 style loss**. Waymo 798장면에서 약 2,000클립을 따로 만들어 학습.
- **전체 손실**: $L=L_{rgb}+\lambda_{op}L_{opacity}+\lambda_{dy}L_{dynamic}+\lambda_{life}L_{lifespan}$. opacity·dynamic은 BCE, lifespan은 **"장면 대부분은 정적"이라는 가정 하에 $\lVert1/\sigma\rVert_1$ 정규화**.
- 학습: Waymo 798장면, 8×H200 약 24시간(~5,000 iter 수렴). 입력 $N\in[4,8]$장, 타깃 $2N$장.

## 결과 (2025.12 기준, 벤치마크 명시)
> §E: 아래는 **STORM 프로토콜**(3뷰·프레임 0/5/10/15 입력 → 0~19 예측, Waymo 202장면) 한정. 일부 baseline 수치는 STORM 재현치 인용.

- **Waymo(Tab.1)**: PSNR **27.41**·SSIM **0.846**·D-RMSE **3.47**, 0.39s. STORM 26.38(0.18s)·DeformableGS 25.29(**29분**)·EmerNeRF 24.51(14분)·NoPoSplat 24.31(23.22s)·**VGGT++ 22.50** 대비 우위. 속도는 GS-LRM(0.02s)·LGM(0.06s)이 훨씬 빠르지만 **정적 전용**이라 화질이 낮다 — 정확도·속도 동시 1위는 아니고 **동적+pose-free 조건에서** 최고.
- **zero-shot 전이(Tab.2)**: Waymo만 학습하고 nuScenes **25.31**·Argoverse2 **26.34** PSNR — STORM(17.77/20.83)·NoPoSplat(19.75/22.00)을 크게 앞선다. 저자 해석: **pose-free 설계가 데이터셋별 궤적·카메라 구성 과적합을 막아 도메인 갭을 줄인다.** 논문에서 가장 설득력 있는 결과.
- **뷰 수 확장성(Tab.3)**: 4/8/16뷰에서 DGGT는 NVS PSNR 27.41→27.74→**28.14**로 **오히려 개선**되는 반면 STORM은 26.05→25.44→**22.98**로 급락. "임의 개수 뷰 지원" 주장의 직접 근거.
- **3D 모션(Tab.5, Waymo Scene Flow)**: EPE3D **0.183m**(STORM 0.276·NSFP 0.698), Acc5 85.42·Acc10 90.42, 각오차 **0.328 rad**(STORM 0.658). 렌더링 손실만으로도 신뢰할 대응이 학습된다는 주장.
- **확산 정련(Tab.4)**: PSNR 27.32→27.41로 **수치 이득은 미미**. 저자도 인정하며 — PSNR/SSIM은 픽셀 충실도를 재는데 확산 모듈은 **구조적 결함 보정·누락 영역 복원**을 하므로 편집·희소 입력 같은 **다운스트림 유용성**에서 값어치가 있다고 방어한다.
- **장면 편집(Fig.5)**: 동적 가우시안을 조작해 차량 제거·이동, 다른 장면의 차·자전거 삽입. 확산 정련이 합성 구멍을 메운다.

## 관련
- **직접 대조군(research)**: STORM(ICLR'25) — feed-forward 동적 주행의 선행작. 본 논문의 세 비판(포즈 필요·프레임 수 고정·긴 시퀀스 열화)이 곧 DGGT의 세 설계 결정. ⚠️ vault 노트 없음(데이터 갭) / [[NoPoSplat]] — **pose-free의 정적 선행작**. DGGT는 "pose-free × 동적"으로 확장한 셈이고 Tab.1·2에서 직접 비교 / [[MVSplat]]·[[GS-LRM]]·[[LGM]] — feed-forward GS 계보의 정적 baseline.
- **백본 계보(research)**: [[VGGT]] — alternating attention 백본. 비교군 **VGGT++**(VGGT + Gaussian head)가 22.50에 그친 것을 근거로 "attention 특징만으론 RGB 디테일이 부족하다"며 **DINO 특징 융합**을 도입한 지점이, VGGT를 Gaussianize하는 계열([[MoVieS]]·[[C3G]]·[[NeoVerse]])에 대한 실증적 반론으로 읽힌다 / [[DINO]] — 융합되는 저수준 특징의 출처.
- **동적 4D 계열 비교(research)**: [[4DGT]] — 같은 "life-span/velocity를 가진 4D 가우시안" 발상(본 논문의 lifespan과 유사한 시간 감쇠). 단 4DGT는 일반 단안 영상, DGGT는 주행 특화 + pose-free / [[DGS-LRM]]·[[MoVieS]]·[[StreamSplat]] — feed-forward 동적 GS 형제 / [[Deformable3DGS]]·[[Ex4DGS]] — 최적화 기반 비교군(수십 분 소요).
- **생성 prior 결합(research)**: [[C4G]] — 컴팩트 가우시안의 디테일 손실을 VDM 후처리로 메우는 구조가 DGGT의 단일 스텝 확산 정련과 **같은 자리·같은 역할**. 두 논문 모두 "GS로 기하를 잡고 확산으로 외형을 메운다" / [[Geo4D]] — 반대로 확산을 복원기 **본체**로 쓴다.
- **개념(다른 영역)**: [[3D-Gaussian-Splatting]] — 픽셀 정렬 가우시안·미분가능 래스터화 / [[flow-matching-생성prior]] — 단일 스텝 확산 정련의 개념 앵커 / [[Transformer]]·[[ViT]] — alternating attention·모션 헤드 / [[장거리-point-tracking]] — 3D 모션·scene flow 평가 축 / [[SfM-COLMAP]] — 포즈를 전제로 하던 관행에서 벗어나는 지점.
- **출처 메타**: [[2026-08-22-DGGT-논문]]
