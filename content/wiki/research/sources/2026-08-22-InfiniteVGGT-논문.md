---
title: 2026-08-22 InfiniteVGGT 논문 (Yuan et al. SJTU 2026)
area: research
created: 2026-08-22
sources: [InfiniteVGGT.md]
tags: [research, streaming, kv-cache-pruning, training-free, benchmark, VGGT-계보, source, paper]
---

# InfiniteVGGT 논문 (출처 메타)

- **원본**: `raw/InfiniteVGGT.md` (1763줄, PDF 추출본 10p, 이미지 `raw/assets/InfiniteVGGT/`)
- **서지**: Shuai Yuan, Yantai Yang, Xiaotian Yang, Xupeng Zhang, Zhonghao Zhao, Lingming Zhang, Zhipeng Zhang. *InfiniteVGGT: Visual Geometry Grounded Transformer for Endless Streams*. arXiv:2601.02281v1 (2026.01.05). AutoLab, Shanghai Jiao Tong University · Anyverse Dynamics.
- **진입 판정**: [통과] / **영역**: research (VGGT 백본 생태계 — 스트리밍 장문맥 분기)
- **특이사항**: 10p 전체 통독 — 본문 + Long3D 벤치마크 설명 + ablation 4종(선택 정책·예산 크기·층별 배분·anchor) + Discussion(짧은 시퀀스 동등성) + References.
- **raw 품질 이슈**: 결과 표(Tab.1~7)가 PDF 추출 과정에서 **행·열이 뒤섞여** 다른 표의 값과 인터리브됨. 수치는 문맥·단위·서술문과 대조해 복원했고, **카메라 포즈 추정 표는 복원 불가**라 노트에서 제외.
- **본문 오기**: 기여 항목에 "An **unbounded** memory architecture InfiniteVGGT"라 적혀 있으나, 논문 전체 주장은 **bounded**(유계) 메모리다. 저자 오타로 판단해 노트엔 유계로 기록.

## 핵심 takeaway
1. **역설의 발견이 기여**: 캐시가 커야 FlashAttention이 필요한데, FlashAttention은 attention 행렬을 만들지 않아서 attention 기반 pruning을 못 쓴다. "캐시를 감당하게 해주는 도구가 캐시를 줄이는 것을 막는다." → [[InfiniteVGGT]]
2. **key 코사인 유사도 = attention 없는 중요도 대리지표**. query와 무관하게 계산되어 커널 호환. 그런데 attention 기반보다 **정확도·속도·메모리 전부 우세**(CD 0.036→0.032, 0.288→0.168s, 17.3→14.5GB).
3. **anchor 프레임 불가침**: VGGT가 첫 프레임을 정준 좌표계로 쓰므로 첫 프레임 KV는 pruning 제외. ablation에서 명확한 이득(0.047→0.040).
4. **얕은 층이 다양성이 높다** — 프레임 간 미세 차이를 증폭하기 때문. 최초 층(저수준 통계)과 깊은 층(의미 수렴)은 낮음 → softmax로 층별 예산 배분(이득은 상대적으로 작음).
5. **Long3D**: 약 2,000~10,000프레임 연속 5시퀀스 + LiDAR GT 점군. 기존 벤치가 짧거나 불연속 클립이라는 진단에서 출발.

## 후속 질문
- **Comp. 평균이 baseline보다 나쁨**(Long3D)을 저자가 인정 — 다양성 기준이 "독특한" 토큰을 남기다 보니 **반복적이지만 넓은 커버리지를 담당하는 토큰**을 버리는 것 아닌가? 정확도-완전성 trade-off의 구조적 원인일 가능성.
- TTT3R 저자군이 [[Easi3R]]과 동일(Xingyu Chen·Anpei Chen 등). "학습 없이 기존 모델의 내부를 재활용한다"는 성향이 두 논문에 공통 — 계보로 묶을 가치.
- 본 논문의 **회수(eviction)** 와 [[C3G]]·[[ATSplat]]·[[4D-Scaffold-GS]]의 **배분(allocation)** 이 같은 문제의 두 방향인가?
- 예산이 25000에서 포화 — 그 값이 장면 복잡도와 무관한 고정값인데, Long3D 같은 대규모 장면에서도 같은 포화점인지 미검증.
