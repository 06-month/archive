---
title: HexPlane · K-Planes (시공간 격자 분해)
area: concepts
created: 2026-08-15
sources: []
tags: [concepts, spatiotemporal-encoding, grid-decomposition, dynamic-NeRF, HexPlane, K-Planes]
---

# HexPlane · K-Planes — 시공간 격자 분해

4D 시공간 $(x,y,z,t)$을 **저랭크 평면 집합**으로 분해해 동적 장면을 인코딩하는 표현법. 동적 NeRF에서 출발해 동적 GS의 변형장 인코더로 계승됨.

## HexPlane (Cao & Johnson, CVPR'23)

- 4D voxel을 **6개 2D 평면**으로 분해: $(x,y),(x,z),(y,z),(x,t),(y,t),(z,t)$.
- 각 평면은 다해상도 격자. 쿼리 좌표 $(x,y,z,t)$에서 bilinear 보간 → 6특징을 **element-wise 곱·합**으로 융합 → 작은 MLP가 색·밀도 예측.
- 복잡도: full 4D grid $O(N^4)$ 대비 $O(6N^2)$. 빠른 학습(~30분)·작은 모델.
- **GS 계승**: [[4DGS]]가 이 인코더를 그대로 차용해 가우시안 변형장의 spatial-temporal structure encoder로 사용 (출처: [[4DGS]] §방법).

## K-Planes (Fridovich-Keil et al., CVPR'23)

- HexPlane과 동시기·독립 제안. 동일 6평면 분해를 **"K개 평면의 텐서 분해"**로 일반화(4D에서 $K=6$, 3D 정적에서 $K=3$).
- 정적·동적 장면을 하나의 프레임워크로 통합. 정규화로 temporal TV 추가.

## 핵심 trade-off

| 장점 | 한계 |
|---|---|
| 학습 빠름(MLP 단독 대비), $O(N^2)$ 메모리 | **저랭크 가정** — 동적 장면은 high-rank라 격자 해상도 상한에 막힘 |
| 공간·시간 구조 명시 인코딩 | 격자 해상도 올려도 개선 둔화 ([[E-D3DGS]] Fig.1에서 실증) |

- [[Deformable3DGS]]가 격자 대신 MLP를 택한 근거가 바로 이 **저랭크 한계** — "동적 장면 + explicit point render는 rank를 더 키워 격자 상한에 막힌다".
- [[E-D3DGS]]는 격자도 MLP 좌표도 쓰지 않고 **per-Gaussian 임베딩**으로 좌표 의존성 자체를 제거.

## 관련
- **직접 차용**: [[4DGS]] — HexPlane 인코더로 가우시안 변형장 구축(vault 내 가장 직접적 사용처).
- **비교·극복 대상**: [[Deformable3DGS]] — 저랭크 한계 비판 후 MLP 선택 / [[E-D3DGS]] — 격자+좌표 모두 배제.
- **baseline 언급**: [[Ex4DGS]]·[[native4DGS]]·[[3D-4DGS]]·[[SC-GS]] — implicit 동적 NeRF 선행작으로 인용.
- **개념 연결**: [[위치인코딩-positional-encoding]] — 다해상도 평면이 위치 인코딩과 같은 계열 / [[Radiance Field-Volume Rendering]] — 인코딩된 특징의 최종 렌더링 토대.
