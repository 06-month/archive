---
title: 2026-08-22 StreamVGGT 논문 (Zhuo·Zheng et al. Tsinghua 2026)
area: research
created: 2026-08-22
sources: [StreamVGGT.md]
tags: [research, streaming, causal-attention, kv-cache, knowledge-distillation, VGGT-계보, source, paper]
---

# StreamVGGT 논문 (출처 메타)

- **원본**: `raw/StreamVGGT.md` (2248줄, PDF 추출본 18p, 이미지 `raw/assets/StreamVGGT/`)
- **서지**: Dong Zhuo\*, Wenzhao Zheng\*†, Jiahe Guo, Yuqi Wu, Jie Zhou, Jiwen Lu. *Streaming Visual Geometry Transformer*. arXiv:2507.11539v2 (2026.03.31). Tsinghua University. **Preprint under review**(학회 미확정).
- **진입 판정**: [통과] / **영역**: research (VGGT 백본 생태계 — 스트리밍 분기)
- **특이사항**: 18p 전체 통독 — 본문 + References + Appendix A.1(장시퀀스·루프클로저·스트림 중단·노이즈 강건성) + A.2(캐시 검증·시각화·실패사례·STream3R 비교) + A.3(한계·broader impact).

## 핵심 takeaway
1. **디코더 3분류 프레임**(pairwise / memory-augmented / global interaction)이 이 논문의 서술 장치. 본 논문은 네 번째로 **temporal causal**을 추가. → [[StreamVGGT]]
2. **메모리를 설계하지 않는다**: LLM처럼 과거 K·V를 캐시하면 그게 곧 암묵 메모리. [[CUT3R]]의 명시적 상태 설계와 정면 대비.
3. **캐시는 근사가 아니라 등가**(Tab.14): ETH3D 40프레임 마지막 프레임 4.7s→0.07s인데 정확도는 소수점까지 동일(0.753).
4. **증류가 causal 학습의 가능 조건**(Tab.9): 같은 예산에서 KD 없으면 Acc 0.202, 있으면 0.129(교사 VGGT 0.088). 자원 논거로 STream3R(29 데이터셋·8×A100) 대비 13 데이터셋·4×A800으로 대등 주장.
5. **비용 곡선이 상승형**: 프레임↑ → 캐시↑ → 시간·메모리↑(63ms/2.1GB → 216ms/6.6GB). CUT3R는 평평(~102ms). **긴 시퀀스에선 유불리 역전**.
6. **200프레임 대책은 윈도우 스트리밍이 최선**(Tab.8): 무pruning 25.3GB → 8.2GB이면서 더 빠르고 더 정확. K-최근접 캐싱은 K=50에서 붕괴.

## 후속 질문
- **KITTI 비디오 깊이만 유독 나쁘다**(0.173/72.1 vs CUT3R 0.118/88.1). 운전 장면 특유의 원거리·직진 모션이 causal attention에 불리한가, 13개 학습셋 구성 탓인가?
- 캐시 증가 문제 → [[InfiniteVGGT]]·Point3R 등 장문맥 설계와 직접 대조 필요(같은 배치에서 ingest).
- 증류 학생이 교사(VGGT)를 **ETH3D·Sintel 단일프레임에서 능가**하는 현상 — causal 제약이 정규화로 작동한 것인가, 아니면 미세조정 데이터 효과인가? 저자는 설명하지 않음.
- **학회 미확정**(Preprint under review) — raw 표기 그대로. v2가 2026.03이므로 이후 게재 여부 확인 필요.
