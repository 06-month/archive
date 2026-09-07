---
title: InfiniteVGGT (rolling memory — 유계 KV 캐시로 무한 스트림)
area: research
created: 2026-08-22
sources: [InfiniteVGGT.md]
tags: [research, streaming, kv-cache-pruning, training-free, long-sequence, benchmark, VGGT-계보]
---

# InfiniteVGGT: KV 캐시를 굴려서 무한 길이로

> Shuai Yuan, Yantai Yang, Xiaotian Yang, Xupeng Zhang, Zhonghao Zhao, Lingming Zhang, Zhipeng Zhang (AutoLab, Shanghai Jiao Tong University · Anyverse Dynamics). *"InfiniteVGGT: Visual Geometry Grounded Transformer for Endless Streams"*, arXiv:2601.02281v1 (2026.01.05). 코드: github.com/AutoLab-SAI-SJTU/InfiniteVGGT (출처: [[2026-08-22-InfiniteVGGT-논문]])

**한 줄 요약**: 스트리밍 3D 복원의 딜레마를 **메모리 정책 문제**로 다시 쓴 논문. [[StreamVGGT]]는 KV 캐시가 무한정 자라 OOM으로 죽고, [[CUT3R]]류는 RNN 은닉 상태로 압축해 자원은 묶이지만 **정보를 버려 드리프트**한다. InfiniteVGGT는 그 사이에 **rolling memory** — 유계이되 적응적인 KV 캐시를 놓고, **key 코사인 유사도**를 attention 없이 계산 가능한 중요도 대리지표로 삼아 낡은 토큰을 쳐낸다. **학습 불필요**한 StreamVGGT 위의 순수 추론 최적화. 부산물로 **약 10,000프레임 연속 시퀀스 벤치마크 Long3D**를 만들었다. (출처: [[2026-08-22-InfiniteVGGT-논문]])

## 문제의식 — 4패러다임 정리 (Fig.1)
| 방식 | 대표 | 문제 |
|---|---|---|
| (a) 오프라인·전체 프레임 | [[VGGT]] | 배치 처리, GPU 메모리 폭증 → 라이브 불가 |
| (b) 온라인·암묵 상태 | [[CUT3R]]·TTT3R | 자원은 유계지만 RNN 압축이 정보를 버려 **드리프트·파국적 망각** |
| (c) 온라인·무한 메모리 | [[StreamVGGT]]·Stream3R | 정확하지만 KV가 선형 증가 → **OOM** |
| (d) 온라인·rolling memory | **본 논문** | 유계 + 선택적 보존 |

**핵심 역설(§3.2)이 이 논문의 진짜 발견**: 연속 카메라 궤적은 시점 변화가 작아 KV 캐시에 **토큰 수준 중복이 막대**하다(인접 프레임 패치 토큰 코사인 유사도 **0.95 이상** — [[DINO]] 백본이 의미 인코더라 시점 변화에 불변이기 때문, "어디서 보는가"보다 "무엇을 보는가"를 우선). 프레임당 약 1,000토큰이라 100프레임이면 $O(10^5)$ — 이 규모를 굴리려면 **FlashAttention이 필수**인데, FlashAttention은 $O(N^2)$ attention 행렬을 **명시적으로 만들지 않아** 빠르다. 그런데 전통적 pruning은 바로 그 attention 가중치를 봐야 중요도를 잰다. **캐시를 감당하게 해주는 도구가 캐시를 줄이는 것을 막는다.**

## 방법 (학습 없음)
### ① 불변 anchor 토큰
첫 프레임의 KV 캐시 전체는 **절대 pruning하지 않는다**. [[VGGT]] 구조상 모든 3D 예측이 **첫 프레임 좌표계에 정렬**되므로, 이걸 건드리면 전 시퀀스의 기하 일관성이 되돌릴 수 없이 깨진다. 나머지($t\ge2$)만 후보 집합.
- ablation(Tab.7, 300프레임): anchor 없으면 Acc 0.047 → 있으면 **0.040**.

### ② key 다양성을 중복 대리지표로
- PCA로 보니 현재 프레임의 query와 캐시된 key가 **층마다 거의 직교하는 부분공간**을 차지하고 그게 시간이 지나도 유지된다(Fig.2b) → **key 공간의 유사도가 중복의 안정적 척도**.
- L2 정규화한 key들의 평균 $\mu^{(l,h)}$를 구하고, 각 key의 **음의 코사인 유사도**를 다양성 점수로: $s_{div}(\hat k_i)=-\text{CosSim}(\mu^{(l,h)},\hat k_i)$. 평균에서 먼(=기하적으로 독특한) 토큰이 살아남는다.
- **query와 무관**하게 계산되므로 attention 행렬을 만들 필요가 없다 → FlashAttention 호환. 층·헤드별로 독립 수행.
- ablation(Tab.4): attention 가중치 기반 대비 CD 0.036→**0.032**, 프레임당 지연 0.288→**0.168s**, peak 메모리 17.30→**14.49GB**. 정확도·속도·메모리 **전부** 우세 — attention 기반이 더 정확할 것이라는 직관을 뒤집는다.

### ③ 층별 적응 예산 배분
- 관찰: **얕은 층은 프레임 간 미세 차이를 증폭해 다양성이 높고**, 최초 층(색·밝기 같은 저수준 통계)과 깊은 층(의미로 수렴)은 다양성이 낮다.
- 층별 평균 다양성 $s^l_{div}$의 **softmax**로 예산 비율 $p^l_{bud}$를 정하고 $B_l=p^l_{bud}B_{total}$, TopK로 강제.
- ablation(Tab.6, 500프레임·예산 10000): 균일 배분 Acc 0.098 → 층별 배분 **0.093**. 개선폭은 앞의 두 요소보다 작다.
- 예산 크기 ablation(Tab.5): 10000은 크게 열화(CD 0.062), **25000에서 0.032로 포화**, 50000은 사실상 동일.

## Long3D 벤치마크 (§4)
- 기존 벤치는 ≤1000프레임이거나 7-Scenes처럼 **불연속 클립 모음**이라 장기 무중단 성능을 못 잰다는 진단.
- 핸드헬드 3D 스캐너(IMU + 360°×59° LiDAR + 800×600·10Hz·90° RGB)로 실내외 **5개 시퀀스, 각 약 2,000~10,000프레임** + 전역 GT 점군. ICP 정렬 후 Acc·Comp·CD·NC.

## 결과 (2026.01 기준, 벤치마크 명시)
> §E: 우위는 **장기 시퀀스(300프레임 이상)** 범위 한정 — 저자 스스로 짧은 시퀀스(50~100프레임)에선 baseline과 "무시할 만한 차이"라고 명시(§6).

- **7-Scenes·NRGBD(300~500프레임, stride 2)**: [[VGGT]]와 [[StreamVGGT]]는 **전부 OOM**. 실행 가능한 것 중 InfiniteVGGT가 대체로 최고 — 500프레임 7-Scenes Acc **0.043**(TTT3R 0.062·[[CUT3R]] 0.183), NRGBD NC **0.643**. 프레임이 늘어도 열화가 가장 완만하다는 게 요점.
- **Long3D(2,128~9,545프레임)**: 4개 장면 대부분 지표에서 CUT3R·TTT3R 능가(Library CD 4.146/2.975 → **1.848**, Dormitory 1.050/1.303 → **0.846**). 단 **Comp. 평균은 baseline보다 나쁘다**고 저자가 명시적으로 인정하고 후속 과제로 남김.
- **비디오 깊이(Bonn 200~500프레임 연속)**: Abs Rel 0.063~0.072로 TTT3R(0.068~0.079)·Point3R·CUT3R보다 우수, VGGT·StreamVGGT는 OOM.
- **짧은 시퀀스(Fig.6, 50~100프레임)**: baseline과 차이 미미, **NC만 근소 우세**. 저자 해석 — 다양성 보존이 초기 맥락을 정제해 잡음에 강해지는 부수 효과.

## 관련
- **직접 기반(research)**: [[StreamVGGT]] — 본 논문은 **StreamVGGT 위의 학습 불필요 추론 최적화**다. StreamVGGT가 스스로 한계로 밝힌 "캐시 누적으로 인한 메모리 급증"을 정면으로 푼 것이라, 두 노트는 **문제-해답 쌍**으로 읽어야 한다. StreamVGGT의 윈도우/K-최근접 대책(Tab.8)과 비교하면, 본 논문은 프레임이 아니라 **토큰 단위로** 쳐낸다는 점이 다르다 / [[VGGT]] — 아키텍처 뿌리이자 "첫 프레임이 정준 좌표계"라는 성질이 anchor 설계의 근거.
- **경쟁 축(research)**: [[CUT3R]] — 암묵 상태 압축의 대표. 본 논문이 "정보를 버려 드리프트"라고 비판하는 대상이자 장기 실험의 주 비교군 / TTT3R(Chen et al. 2025) — CUT3R 위에 **test-time training** 규칙을 얹어 길이 일반화를 높인 후속. ⚠️ **저자군이 [[Easi3R]]과 동일**(Xingyu Chen·Yue Chen·Yuliang Xiu·Andreas Geiger·Anpei Chen) — vault에 노트 없음(데이터 갭) / Point3R·Spann3R·Stream3R·WinT3R·VGGT-Long·FastVGGT — 같은 클러스터, 전부 노트 없음.
- **같은 발상의 다른 자리(research)**: [[C3G]]·[[C4G]] — "고정 예산 토큰으로 장면을 담는다"는 문제를 **학습으로** 푼다면, 본 논문은 이미 학습된 캐시를 **사후에** 솎는다. [[ATSplat]]의 불확실도 기반 토큰 확장, [[4D-Scaffold-GS]]의 dynamic-aware anchor growing과 함께 **"한정된 용량을 어디에 줄 것인가"** 라는 vault 공통 축의 또 한 사례(여기선 배분이 아니라 **회수**).
- **개념(다른 영역)**: [[Transformer]] — KV 캐시·causal attention·FlashAttention의 IO 인지 설계가 논증의 전제 / [[DINO]] — 인접 프레임 토큰 유사도 0.95의 원인(의미 인코더의 시점 불변성) / [[정보이론-분포거리]] — 다양성 점수·softmax 예산 배분이 속한 도구 묶음 / [[SfM-COLMAP]] — 전역 BA 대비 온라인 스트리밍의 위치.
- **출처 메타**: [[2026-08-22-InfiniteVGGT-논문]]
