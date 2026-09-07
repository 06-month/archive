# 로그 (Log)

wiki의 시간순 append-only 기록. 최근 항목: `grep "^## \[" log.md | tail -5`
형식: `## [YYYY-MM-DD] ingest|query|lint|bootstrap | 요약`

## [2026-06-11] bootstrap | vault 초기화
- LLM Wiki 패턴 부트스트랩. 도메인: 학업·연구 통합 지식베이스.
- 4영역: courses / research / concepts / system(운영).
- 생성: CLAUDE.md(7섹션), wiki/system/raw-wiki-규칙.md(헌법), index.md, log.md, README.md, 슬래시 커맨드 3종(/ingest /query /lint).
- raw/BlockChain.md(+이미지 134장) 보존 — /ingest 대기.

## [2026-06-11] ingest | 블록체인 강의 (175p PDF)
- raw/BlockChain.md → [통과] → courses/블록체인 (+ concepts 1건 승격)
- 생성: 허브 [[블록체인]], source [[2026-06-11-블록체인-강의]], 개념 7p(ECC·ECDSA·직렬화·트랜잭션·2.0/알트코인·스마트계약·지갑채굴), 공통 [[유한체와-군]]
- index 갱신(courses/concepts). 압축 ~4205줄→9노트(각 ≤200줄), cross-link 타영역 ≥1 충족.

## [2026-06-11] lint | all
- 모순 0, 고립 0, 미해결 링크 0. 노트 전부 ≤200줄.
- 발견: 오링크 1([[ECDSA-디지털서명|영지식증명]]), 데이터 갭 4(페르마 소정리·해시함수·영지식증명·Script), 미처리 raw 2(Zotero 논문), §C 타영역링크 누락 2(스마트계약·지갑채굴).
- 자동 수정 X. 권고: 오링크 수정 / Zotero research ingest / concepts 갭 페이지.

## [2026-06-13] ingest | 3D Gaussian Splatting (14p 논문)
- raw/3dgs.md → [통과] → research (research 영역 첫 자료)
- 생성: research [[3D-Gaussian-Splatting]] + source [[2026-06-13-3DGS-논문]], concepts [[Radiance Field-Volume Rendering]]·[[구면조화함수-SH]]
- index 갱신(research·concepts). 압축 2357줄→4노트(각 ≤200줄), cross-link 타영역(concepts↔research) ≥1 충족.
- 미해결 forward link: [[NeRF]]·[[lighthouseGS]]·[[Relaxed-Rigidity-동적GS]] (raw 대기 중 — 다음 ingest에서 해소).

## [2026-06-13] ingest | NeRF (ECCV'20, 25p)
- raw/NeRF.md → [통과] → research
- 생성: research [[NeRF]] + source [[2026-06-13-NeRF-논문]], concept [[위치인코딩-positional-encoding]] (신규 공통개념)
- [[NeRF]] forward link 해소. 압축 2328줄→3노트.

## [2026-06-13] ingest | LighthouseGS (실내 파노라마 3DGS, 2026)
- raw/lighthouseGS.md → [통과] → research
- 생성: research [[lighthouseGS]] + source [[2026-06-13-LighthouseGS-논문]]
- [[lighthouseGS]] forward link 해소. 압축 1356줄→2노트.

## [2026-06-13] ingest | Relaxed Rigidity (동적/4D GS, 2026)
- raw/Relaxed Rigidity…GS.md → [통과] → research
- 생성: research [[Relaxed-Rigidity-동적GS]] + source [[2026-06-13-RelaxedRigidity-논문]]
- [[Relaxed-Rigidity-동적GS]] forward link 해소. 압축 2977줄→2노트.
- research 일괄 ingest 완료: 4논문(NeRF·3DGS·lighthouseGS·동적GS) + concepts 3(Radiance Field·SH·위치인코딩). 미처리 raw 0(Zotero 2건 제외).

## [2026-06-13] lint | all
- 노트 24개. 모순 0, 압축위반 0(전부 ≤200줄·cross-link≥3), 고립 0(raw-wiki-규칙=1은 헌법, CLAUDE.md서 참조).
- 발견: 오링크 1(잔존 [[ECDSA-디지털서명|영지식증명]]), 데이터 갭 5(SfM/COLMAP·페르마소정리·해시함수·영지식증명·Script), 미처리 raw 2(Zotero Mamba·Hands3D), 의도적 미해결링크 1(`Mamba-선형시간시퀀스`(삭제됨)), 잔여 템플릿 1(New Zotero Literature Note.md).
- 자동 수정 X. 권고: 오링크 수정 / concepts SfM 페이지 / Zotero 2건 ingest.

## [2026-06-13] lint-조치 | 갭 메우기 + 오링크 수정
- 오링크 수정: [[ECDSA-디지털서명|영지식증명]] → [[영지식증명]] 신규 페이지로 교정.
- concepts 신규 4: [[SfM-COLMAP]]·[[해시함수-SHA256]]·[[페르마의-소정리]]·[[영지식증명]]. courses 신규 1: [[Script]].
- 상호링크 보강(research 4노트에 [[SfM-COLMAP]], 블록체인 노트들에 새 개념 역링크) → 신규 페이지 전부 백링크 ≥3.

## [2026-06-13] 반려/규칙변경 | Zotero ingest 영구 금지
- 사용자 절대 지시: `Zotero/`는 ingest 대상 아님 — `raw/` 전용. 진행 중이던 Zotero Mamba ingest **취소**(노트 삭제), Hands3D ingest **미실행**.
- 규칙 반영: CLAUDE.md §2 + [[raw-wiki-규칙]] §A 상단에 **Q0 출처위치 게이트**(raw/ 외 즉시 거부) 추가.
- `Mamba-선형시간시퀀스`(삭제됨) forward link 제거(위치인코딩 노트서 평문화). 이전 lint의 "미처리 raw 2(Zotero)"는 **반려 처리**로 종결.

## [2026-06-13] 규칙변경 | ingest 멱등성 가드 추가
- [[raw-wiki-규칙]] §A에 **Q0.5 멱등성 가드** 추가: raw 본문 읽기 전 log.md·`sources:` grep으로 기존 ingest 여부 확인 → 이미 박제된 raw는 기본 skip(재처리는 명시 요청 시만).
- ingest.md 절차 0번(사전 점검)·제약에 반영. 목적: 동일 raw 재처리로 인한 토큰 중복 지불 방지.

## [2026-06-13] 규칙변경 | ingest 전체 통독 원칙
- 사용자 지시: ingest 대상 raw는 **전체 통독**(선택/표적 읽기 금지 — 부록·표·각주 누락 방지). 토큰 절약은 Q0.5(이미 처리한 raw skip)로만.
- [[raw-wiki-규칙]] §C 표 + ingest.md 절차1에 반영.

## [2026-06-13] ingest | 신규 raw 10건 (3D 손/인체 복원 클러스터)
- 멱등성 가드 작동: 기존 4건(3dgs·NeRF·Relaxed·lighthouseGS) skip. 신규 10건 전체 통독 후 ingest.
- **concepts 6**: [[Transformer]]·[[ViT]]·[[SSM]]·[[Mamba-선형시간시퀀스]](아키텍처) + [[SMPL]]·[[MANO]](파라메트릭 모델). (mamba.md는 raw/ 내부라 ingest 허용 — Zotero 제한과 무관.)
- **research 4**: [[HMR]](인체 SMPL 회귀) · [[HaMeR]](ViT 손) · [[Hamba]](Mamba+graph 손) · [[WiLoR]](검출+복원) + source 노트 4.
- cross-link: 손복원 research ↔ MANO/ViT/Mamba concepts 가교 형성. [[위치인코딩-positional-encoding]]에 [[Transformer]]·[[Mamba-선형시간시퀀스]] 재연결.
- index 갱신(research 2계보·concepts 4그룹 재편). 전부 통독·압축.

## [2026-06-16] ingest | CoherentRaster (LFD용 3DGS, SIGGRAPH'26)
- 멱등성 가드: 신규 raw(`raw/CoherentRaster.md`, 14p) — 부록 포함 전체 통독 후 ingest. [통과]/research.
- **research 신규**: [[CoherentRaster]] — 라이트필드 디스플레이 서브픽셀 3DGS. ① Cross-view Coherent Attribute Reuse(클러스터별 공분산·깊이·SH 재사용) ② View-coherent Remapping(시점 정렬 룩업 Ψ로 warp coalescing 복원). full-frame 3DGS 대비 7.6×, 4K 71뷰 23 FPS. + source 노트 [[2026-06-16-CoherentRaster-논문]].
- cross-link: [[3D-Gaussian-Splatting]](기반)·[[구면조화함수-SH]]·[[Radiance Field-Volume Rendering]]·[[SfM-COLMAP]](concepts)·[[NeRF]]·[[Relaxed-Rigidity-동적GS]]. index Radiance Field 계보에 응용으로 편입.

## [2026-06-16] ingest | VGGT + MonST3R (DUSt3R 계보 2논문)
- 멱등성 가드: 신규 raw 2건(`raw/VGGT.md` 20p·`raw/MONST3R.md` 24p) — 부록 포함 전체 통독 후 ingest. 둘 다 [통과]/research.
- **research 신규 2**: [[VGGT]](Oxford·Meta, arXiv'25) — 1.2B feed-forward 트랜스포머, 카메라·깊이·포인트맵·트랙 단일 forward(<1s), Alternating-Attention, over-complete 예측, +BA SOTA / [[MONST3R]](Berkeley·DeepMind, ICLR'25) — "Motion DUSt3R", per-timestep pointmap로 동적 장면, 인코더 freeze 소규모 fine-tune + sliding-window 전역최적화(align+smooth+flow), 동영상 깊이·포즈. + source 2 [[2026-06-16-VGGT-논문]]·[[2026-06-16-MONST3R-논문]].
- cross-link: 두 논문 상호(정적 다중뷰 ↔ 동적 영상) + 공통 기반 [[DUSt3R]](forward link, raw 미수집) + [[ViT]]·[[Transformer]]·[[SfM-COLMAP]](concepts) + [[3D-Gaussian-Splatting]]·[[Relaxed-Rigidity-동적GS]](응용). 
- index: research에 신규 계보 "Feed-forward 3D 복원(DUSt3R 계보)" 추가. 전부 통독·압축(각 ≤200줄). 미해결 forward link [[DUSt3R]] — raw 수집 시 해소(lint 갭 예상).

## [2026-06-16] ingest | DUSt3R + POMATO + MoRe (DUSt3R 계보 뿌리 + 동적 분기)
- 멱등성 가드: 신규 raw 3건(`raw/DUSt3R.md` 23p·`raw/POMATO.md` 14p·`raw/MoRe.md` 15p) — 부록 포함 전체 통독 후 ingest. 모두 [통과]/research. (log의 기존 [[DUSt3R]]는 forward link였을 뿐 sources 미등재 → 처음 ingest)
- **research 신규 3**: [[DUSt3R]](Naver Labs, CVPR'24) — 계보 **뿌리**, 보정·포즈 없는 쌍에서 pointmap 회귀, CroCo+ViT 2-디코더 cross-attention, confidence 손실, 3D 투영오차 전역정렬 / [[POMATO]](NTU·Zhejiang, 2025) — DUSt3R에 pointmap matching 헤드(Head3)로 동적 대응 모호성 해소 + temporal motion module, dynamic mask=‖Xm−X‖, 3D point tracking SOTA(MonST3R 초기화) / [[MoRe]](Tsinghua·Li Auto, 2026) — VGGT 기반 attention-forcing 모션분리 + grouped causal attention 스트리밍 + BA-like refinement. + source 3 [[2026-06-16-DUSt3R-논문]]·[[2026-06-16-POMATO-논문]]·[[2026-06-16-MoRe-논문]].
- **forward link 해소**: 기존 [[VGGT]]·[[MONST3R]]의 미해결 [[DUSt3R]] 링크가 뿌리 노트 생성으로 전부 연결됨.
- cross-link: DUSt3R↔(VGGT·MONST3R·POMATO·MoRe) 계보 형제 + [[ViT]]·[[Transformer]]·[[SfM-COLMAP]](concepts) + [[NeRF]]·[[3D-Gaussian-Splatting]](응용). POMATO↔MONST3R(초기화 체크포인트), MoRe↔VGGT(백본·동기).
- index: DUSt3R 계보 그룹을 정적([[VGGT]])/동적([[MONST3R]]→[[POMATO]], [[MoRe]]) 분기로 재편, 5논문+5source 정리. 전부 통독·압축.

## [2026-06-16] ingest | 4DGT + DGS-LRM + MoVieS + StreamSplat (feed-forward 4D GS 클러스터)
- 멱등성 가드: 신규 raw 4건(`raw/4DGT.md` 20p·`raw/DGS-LRM.md` 15p·`raw/MoVieS.md` 18p·`raw/StreamSplat.md` 24p) — 부록 포함 전체 통독 후 ingest. 모두 [통과]/research. (4DGT·DGS-LRM·MoVieS는 직전 turn에 삭제됐다 재생성된 raw, sources 미등재 → 처음 ingest)
- **research 신규 4** (feed-forward 동적/4D Gaussian 복원): [[4DGT]](Meta, NeurIPS'25) — 4DGS(2DGS+life-span/velocity)로 정적·동적 통일, opacity-histogram density control + multi-level spatiotemporal attention, 실세계 posed 단안 학습 / [[DGS-LRM]](Meta, 2025) — per-pixel deformable 3DGS + 3D scene flow, temporal tokenization, Kubric 멀티뷰+GT flow 학습, flow chaining 3D tracking / [[MoVieS]](PKU·ByteDance·CMU, 2026) — VGGT 백본 + dynamic splatter pixel(정적GS+deformation), depth/splatter/motion 3헤드(AdaLN), NVS·깊이·tracking 통합 1초+zero-shot scene flow/seg / [[StreamSplat]](UBC·Vector·NTU, ICLR'26) — uncalibrated 스트림 온라인 동적 3DGS, orthographic canonical + probabilistic position sampling + bidirectional deformation + adaptive Gaussian fusion(opacity life-cycle), 1200×. + source 4.
- cross-link: 4편 상호(feed-forward 4D GS 클러스터) + [[3D-Gaussian-Splatting]]·[[NeRF]](표현/Radiance Field) + [[VGGT]]·[[DUSt3R]]·[[MONST3R]]·[[MoRe]]·[[POMATO]](DUSt3R 계보 동적) + [[Relaxed-Rigidity-동적GS]](동적GS) + [[ViT]]·[[Transformer]]·[[Radiance Field-Volume Rendering]]·[[위치인코딩-positional-encoding]](concepts). MoVieS는 [[VGGT]] 백본 직접 차용.
- index: research에 신규 그룹 "Feed-forward 4D/동적 GS 복원(Radiance Field×DUSt3R 교차)" 추가. 미해결 forward link [[GS-LRM]] — 4DGT·DGS-LRM 공통 정적 LRM 기반(raw 미수집, lint 갭 예상). 전부 통독·압축(각 ≤200줄).

## [2026-06-17] 누락보고 | GS-LRM raw 부재 (DGS-LRM과 혼동 방지)
- 사용자 `/ingest GS-LRM.md` 요청했으나 `raw/GS-LRM.md` 미존재. 유사명 `raw/DGS-LRM.md`(이미 박제, Deformable)와 **별개 논문**(정적 GS-LRM, Zhang et al. ECCV'24)임을 보고하고 임의 대체 박제 안 함. 변환 후 재요청 안내.

## [2026-06-17] ingest | GS-LRM (정적 GS LRM 뿌리, ECCV'24)
- 멱등성 가드: 신규 raw(`raw/GS-LRM.md` 22p, 13:48 생성) — sources에 `GS-LRM.md` 미등재(DGS-LRM.md와 구별) → 처음 ingest. 부록(pseudo code·Gaussian parameterization) 포함 전체 통독. [통과]/research.
- **research 신규**: [[GS-LRM]](Adobe·Cornell, ECCV'24) — 2~4 posed sparse 이미지 → **per-pixel 3D Gaussian** 을 단순 트랜스포머(patchify→self-attention→linear decode)로 0.23s 예측. Plücker ray 채널결합 pose conditioning, ray distance로 가우시안 중심 unproject. 객체(Objaverse)·장면(RealEstate10K) 통합, +4dB(Triplane-LRM)·+8dB(LGM)·+2.2dB(pixelSplat). + source [[2026-06-17-GS-LRM-논문]].
- **forward link 해소**: 직전 turn [[4DGT]]·[[DGS-LRM]]이 가리키던 미해결 [[GS-LRM]] 링크가 뿌리 노트 생성으로 연결됨.
- cross-link: [[4DGT]]·[[DGS-LRM]]·[[MoVieS]](후계)·[[StreamSplat]] + [[3D-Gaussian-Splatting]]·[[NeRF]](표현/대조) + [[VGGT]]·[[DUSt3R]](feed-forward 다른 분기) + [[ViT]]·[[Transformer]]·[[위치인코딩-positional-encoding]]·[[SfM-COLMAP]]·[[구면조화함수-SH]]·[[Radiance Field-Volume Rendering]](concepts).
- index: 그룹명을 "Feed-forward GS 복원(LRM 계보: 정적→4D/동적)"으로 재편, GS-LRM을 뿌리로 명시. 압축(≤200줄).

## [2026-06-17] lint | all
- 노트 44개(non-source) + source 20개. 압축위반 0(전부 ≤180줄·cross-link≥3), 고립 0([[raw-wiki-규칙]]=백링크2는 헌법, CLAUDE.md서 참조). 미처리 raw 0(raw 25건 전부 sources 매핑). [[DUSt3R]]·[[GS-LRM]] forward link 해소 확인.
- **발견**: ① **오링크 1종×3곳** — `[[GS-LRM|L4GM]]`(4DGT.md 2곳·DGS-LRM.md 1곳): L4GM(Ren et al. NeurIPS'24, 합성 4D GS LRM)을 GS-LRM(Zhang et al. ECCV'24, 정적)으로 잘못 별칭. **별개 논문 — 두 페이지를 하나로 오표기**. ② 데이터 갭: [[DINO]](DINOv2) — VGGT·4DGT·StreamSplat 3노트서 `[[DINO|DINOv2]]` 링크하나 concepts 페이지 부재(ViT·Transformer는 있음). ③ 데이터 갭 후보(평문 다출현·무페이지): CroCo(6)·pixelSplat(6)·MASt3R(5)·SpatialTracker(4)·CUT3R(3).
- 모순 0. 모호 로그 누적 0(여전히 "아직 없음").
- 자동 수정 X. 권고: L4GM 오링크 교정(평문화 또는 L4GM 노트 신설) / DINO concepts 페이지 / CroCo·MASt3R ingest 검토.

## [2026-06-17] 누락보고 | GS-LRM 요청 시 raw 부재 → 재생성 후 처리
- (별도 turn) `/ingest GS-LRM.md` 1차엔 `raw/GS-LRM.md` 부재(DGS-LRM과 혼동 방지 안내), 사용자가 raw 생성 후 2차에 [[GS-LRM]] 정상 박제.

## [2026-06-17] ingest | CroCo + DINO/DINOv2 + MASt3R (lint 갭 해소)
- 입력 `Croro.md`(오타→`CroCo.md`)·`Dino.md`·`DINOv2.md`·`MASt3R.md`. 멱등성 가드: 4 raw 모두 sources 미등재 → 신규. 부록·증명 포함 전체 통독. 모두 [통과].
- **concepts 신규 1**: [[DINO]] — DINO(Caron ICCV'21, self-distillation no labels)+DINOv2(Oquab TMLR'24, 큐레이션 LVD-142M 스케일업, DINO+iBOT+SK+KoLeo, frozen 피처로 깊이·분할 SOTA)를 **한 페이지로 통합**(sources 2건). 범용 자기지도 ViT 백본 → [[VGGT]]·[[4DGT]]·[[StreamSplat]]·[[MoVieS]] 인코더. concepts 패턴상 별도 source-meta 노트 없음([[ViT]]·[[Transformer]] 선례).
- **research 신규 2**: [[CroCo]](Naver, NeurIPS'22) — cross-view completion 사전학습, [[DUSt3R]]·[[MASt3R]]·[[MONST3R]] 인코더 토대 / [[MASt3R]](Naver, ECCV'24) — DUSt3R+dense feature 매칭헤드(InfoNCE)+fast reciprocal matching, Map-free +30%p, DTU zero-shot MVS. + source 2 [[2026-06-17-CroCo-논문]]·[[2026-06-17-MASt3R-논문]].
- **lint 갭 해소**: 직전 lint의 데이터 갭 [[DINO]](wikilink) + 평문 CroCo·MASt3R 전부 페이지화. DUSt3R 계보에 누락이던 **MASt3R**(DUSt3R→MASt3R 분기점)와 **CroCo**(사전학습 뿌리) 채워 계보 그래프 완성.
- 영역 판정 근거: DINO/DINOv2=범용 비전 백본 → concepts([[ViT]] 급). CroCo/MASt3R=3D vision 논문 → research(§B②). cross-link: 계보 형제 + [[ViT]]·[[Transformer]]·[[SfM-COLMAP]] concepts + [[DINO]]↔[[CroCo]] 사전학습 대조.
- index: DUSt3R 계보에 CroCo(사전학습)·MASt3R(매칭) 편입, concepts ML백본에 [[DINO]] 추가. 전부 통독·압축(각 ≤200줄).
- **잔여 오링크**: `[[GS-LRM|L4GM]]`(4DGT 2곳·DGS-LRM 1곳) 미교정 — 이번 ingest는 갭 해소 범위, L4GM 교정은 별도(승인 대기).

## [2026-06-17] lint-조치 | 직전 lint 오류 일괄 교정
- 직전 [2026-06-17] lint 발견사항 전부 종결:
  - **① 오링크 [[GS-LRM|L4GM]] ×3 → 교정 완료**: 4DGT.md(2곳)·DGS-LRM.md(1곳)의 잘못된 별칭을 평문 `L4GM`으로 수정. L4GM(Ren et al. NeurIPS'24, 합성 4D)≠[[GS-LRM]](Zhang et al. ECCV'24, 정적) 별개 논문이라 link 제거(L4GM raw 미수집 → 평문이 정확, forward link로 두면 새 데이터갭 생성하므로 평문 선택). 4DGT.md 계보줄은 이미 올바른 사용([[GS-LRM]] link + 평문 L4GM)이라 유지.
  - **② 데이터 갭 [[DINO]] → 해소**: 직전 ingest로 concepts [[DINO]](DINO+DINOv2) 생성, VGGT·4DGT·StreamSplat·MoVieS 백본 링크 연결.
  - **③ 평문 다출현 CroCo·MASt3R → 해소**: research [[CroCo]]·[[MASt3R]] 생성.
- 잔여 데이터갭 후보(pixelSplat·SpatialTracker·CUT3R 평문)는 raw 미수집이라 보류 — 다음 ingest 대상. 재검 결과 **노트 내 미해결 wikilink 0, 오링크 0**.

## [2026-06-18] ingest | Ex4DGS (완전 명시적 동적 4D GS, NeurIPS'24)
- 멱등성 가드: 신규 raw(`raw/Ex4DGS.md` 19p) — sources 미등재 → 처음 ingest. 부록(ablation·occlusion·장기영상·per-scene 분해표) 포함 전체 통독. [통과]/research.
- **research 신규**: [[Ex4DGS]](Lee et al., GIST, NeurIPS'24) — 동적 가우시안을 sparse 키프레임에만 저장+보간(**CHip 위치·Slerp 회전·GMM opacity**), 마스크 없이 정적/동적 자동 분리(이미지공간 이동량 상위 2%), progressive training + point-backtracking pruning. 희소 point cloud(첫 프레임 COLMAP) 강건, 62fps(2080Ti)/120fps(4090), 115MB. + source [[2026-06-18-Ex4DGS-논문]].
- **영역**: Radiance Field NVS(§B② 3D Vision) — 최적화 기반 동적 4DGS, [[Relaxed-Rigidity-동적GS]]와 같은 그룹.
- **핵심 연결**: [[Relaxed-Rigidity-동적GS]]와 **동일 저자(GIST Lee·Jeon)** — RR이 Ex4DGS(spline base)에 plug-in 정규화 부착. RR 노트의 평문 "Ex4DGS"를 [[Ex4DGS]] 링크로 승격(양방향 연결).
- cross-link: [[3D-Gaussian-Splatting]](기반)·[[NeRF]](implicit 동적 대조)·[[Relaxed-Rigidity-동적GS]](확장)·[[Radiance Field-Volume Rendering]]·[[구면조화함수-SH]]·[[SfM-COLMAP]](concepts) + feed-forward 4D 대조 [[4DGT]]·[[DGS-LRM]]·[[MoVieS]]·[[StreamSplat]](최적화 vs feed-forward).
- index: Radiance Field NVS 동적에 Ex4DGS 편입. 전부 통독·압축(≤200줄).

## [2026-06-18] ingest | 3D-4DGS (하이브리드 3D-4D GS, 2025)
- 멱등성 가드: 신규 raw(`raw/3D-4DGS.md` 16p) — sources 미등재 → 처음 ingest. 부록(CUDA rasterization Alg.1·per-scene 곡선) 포함 전체 통독. [통과]/research.
- **research 신규**: [[3D-4DGS]](Oh et al., SKKU·Yonsei, arXiv'25) — 정적=3D·동적=4D 가우시안 **하이브리드**. 전부 4D로 시작 → **시간축 scale > τ(=정적) 가우시안을 매 densification마다 4D→3D 변환**(μ_t 폐기·R4D→q3D). 정적 3D 매 iter 갱신 + opacity reset 제거로 4DGS 5.5h → **12분**(3~5× 가속), 208 FPS, N3V 32.25dB. 통합 CUDA rasterization(4D를 시각 t에서 slice). + source [[2026-06-18-3D-4DGS-논문]].
- **영역**: Radiance Field NVS(§B② 3D Vision) — 최적화 기반 동적 4DGS, [[Ex4DGS]]·[[Relaxed-Rigidity-동적GS]]와 같은 그룹.
- **핵심 연결**: [[Ex4DGS]]를 직접 비교 baseline으로 사용(둘 다 최적화 기반 동적 4DGS) — Ex4DGS 노트에 [[3D-4DGS]] peer 역링크 추가(양방향).
- cross-link: [[3D-Gaussian-Splatting]]·[[NeRF]]·[[Ex4DGS]]·[[Relaxed-Rigidity-동적GS]] + concepts [[Radiance Field-Volume Rendering]]·[[구면조화함수-SH]]·[[SfM-COLMAP]] + feed-forward 4D 대조 [[4DGT]]·[[DGS-LRM]]·[[MoVieS]]·[[StreamSplat]].
- index: Radiance Field NVS 동적에 3D-4DGS 편입(`동적 [[Ex4DGS]]·[[3D-4DGS]]·[[Relaxed-Rigidity-동적GS]]`). 전부 통독·압축(≤200줄).
- 후속 후보: 기반 **4DGS(Yang et al., 4D rotor)**·**4DGaussians(deformation)** — Ex4DGS·3D-4DGS·4DGT·DGS-LRM 등 다수 노트서 평문 다출현, 동적 GS 뿌리로 ingest 가치(현재 raw 미수집이라 평문 유지).

## [2026-06-19] lint | all 영역 건강 진단
- 진단만(자동 수정 X). 노트 47개·sources 24개 스캔.
- **모순 0 / 미처리 raw 0**(top-level raw 31건 전부 sources 등재) / **압축 위반 0**(최대 콘텐츠 노트 85줄, 모든 노트 outgoing link ≥3).
- **고립 1**: [[CoherentRaster]] — index·log만 링크, peer 노트 역링크 0(out=8인데 backlink 콘텐츠 0).
- **데이터 갭(raw 미수집)**: 최우선 **4DGS(Yang et al., 4D rotor)** 9개 노트 평문 언급·무페이지. 그 외 deformation/Deformable3D(7)·pixelSplat(4)·SpatialTracker(4)·4DGaussians(3)·CUT3R(2)·L4GM(2).
- 잔여 오링크 0(직전 L4GM alias→평문 교정 확인). 모호 사례 로그 비어있음.

## [2026-06-19] fix | CoherentRaster 고립 해소 (lint 후속)
- 직전 lint 권고①. peer 역링크 0 → 2개 추가: [[3D-Gaussian-Splatting]] 후속/응용 줄 + [[lighthouseGS]] 관계 줄에 [[CoherentRaster]] 역링크(양방향화). 콘텐츠 backlink 0→2.
- 데이터 갭(4DGS 등)은 raw 미수집이라 미조치(평문 유지) — 자동 박제 안 함(§A Q0).

## [2026-06-20] ingest | 동적 GS 뿌리 4 + 정적 구조/feed-forward 2 (신규 raw 6건)
- 멱등성 가드: 신규 raw 6건(`raw/4DGS.md` 15p·`Deformable3DGS.md` 15p·`native4DGS.md` 26p·`SpacetimeGS.md` 27p·`Scaffold-GS.md` 14p·`MVSplat.md` 23p) — sources 미등재 → 처음 ingest. 부록·참조 포함 전부 전체 통독. 모두 [통과]/research. lint(2026-06-19) 데이터 갭(4DGS·deformation·pixelSplat) 직접 해소.
- **동적 GS 모션 뿌리 4**: [[4DGS]](Wu, canonical+HexPlane deformation) · [[Deformable3DGS]](Yang, 순수 MLP 변형장+AST) · [[native4DGS]](Yang Fudan, native 4D primitive+4DSH) · [[SpacetimeGS]](Li OPPO, 시간opacity+다항식모션+feature splatting). 기존 [[Ex4DGS]]·[[3D-4DGS]]·[[Relaxed-Rigidity-동적GS]]가 인용하던 평문 baseline을 실노트로 승격.
- **⚠️ 동명 disambiguation**: "4DGS"가 둘 — [[4DGS]](Wu et al., CVPR'24, deformation)와 [[native4DGS]](Yang et al., ICLR'24 확장, native 4D primitive)는 별개 논문. 양 노트에 `[!warning]` 콜아웃 + 상호 인용 명시. [[4DGS]] 문제의식 줄에 native4DGS 역링크 추가.
- **정적 구조 1**: [[Scaffold-GS]](Lu, anchor+neural Gaussian view-adaptive, 저장 4~10×↓) — Radiance Field NVS에 편입, 압축/anchor 계보로 [[native4DGS]] 4DGSC와 연결. **feed-forward 1**: [[MVSplat]](Chen, cost volume sparse-view→GS, pixelSplat 10×↓) — feed-forward GS 섹션 편입, [[GS-LRM]]·[[DUSt3R]]/[[VGGT]] 대조.
- index: Radiance Field NVS에 Scaffold-GS + 신규 "동적 GS 모션 표현 뿌리(최적화 기반 4D)" 하위섹션 + feed-forward GS에 MVSplat 추가. sources 줄 6건 등재. 전부 ≤200줄 압축.
- 잔여: pixelSplat·Splatter Image·4D-Rotor-GS 등 평문 다출현 — raw 미수집이라 보류(다음 ingest 후보).

## [2026-06-20] lint | all 영역 건강 진단 (6건 ingest 후)
- 진단만. 콘텐츠 노트 53 + sources 30 스캔.
- **모순 0 / 미처리 raw 0 / 압축 위반 0 / 오링크 0**(최대 콘텐츠 85줄, 신규 6노트 ≤50줄).
- **고립 1**: [[MVSplat]] — index·log만 링크, peer 역링크 0(out 풍부하나 backlink 콘텐츠 0). 직전 ingest 신규.
- **데이터 갭(raw 미수집)**: 최우선 **pixelSplat**(6노트, [[MVSplat]] 직접 baseline). 그 외 **HexPlane**(8)·**K-Planes**(6, NeRF voxel분해 → concepts 후보)·4DGaussians(4)·Dynamic3DGS/DynMF(4)·SpatialTracker(4)·4D-Rotor-GS(3)·CUT3R(2)·Splatter Image(1).
- 모호 사례 로그 비어있음.

## [2026-06-20] fix | MVSplat 고립 해소 (lint 후속)
- 직전 lint 권고①. peer 역링크 0 → 2개 추가: [[GS-LRM]] 계보형제 줄 + [[DGS-LRM]] 계보 줄에 [[MVSplat]] 역링크(같은 feed-forward GS, cost volume vs self-attention 대조 명시). 콘텐츠 backlink 0→2.
- 데이터 갭(pixelSplat·HexPlane·K-Planes 등)은 raw 미수집이라 미조치(평문 유지, §A Q0).

## [2026-06-20] 연결 | blog 리뷰 ↔ wiki 교차링크 (본문 미수정)
- 사용자 요청: blog 게시글을 위키와 연결만(ingest 아님). 6개 블로그 글 끝에 "관련 위키" 푸터 추가(blog→wiki), 본문 무수정.
- **blog→wiki**: NeRF리뷰→[[NeRF]] / 3DGS리뷰→[[3D-Gaussian-Splatting]] / MANO리뷰→[[MANO]] / 손포즈 3편(Depth-Based·Model-based·REN)→손복원 클러스터([[MANO]]·[[HaMeR]]·[[Hamba]]·[[WiLoR]]·[[HMR]]·[[SMPL]]) 선행으로 연결.
- **wiki→blog**(1:1 대응 3개): [[NeRF]]·[[3D-Gaussian-Splatting]]·[[MANO]] 관련 섹션에 "블로그 리뷰" 역링크 추가. 양방향 오링크 0.

## [2026-06-20] lint | all 영역 건강 진단 (방사장→Radiance Field 치환 후)
- 진단만. **모순 0 / 미처리 raw 0 / 압축 위반 0 / 고립 0 / 미해소 위키링크 0**(전 vault — 노트명 변경 `방사장-볼륨렌더링`→`Radiance Field-Volume Rendering` 27개 링크 정합 확인).
- 잔여 '방사장'·'볼륨렌더링' 0(raw 제외). MVSplat 고립도 직전 fix로 해소 유지.
- **데이터 갭(raw 미수집, 변동 없음)**: pixelSplat·HexPlane·K-Planes·Dynamic3DGS/DynMF·SpatialTracker·4D-Rotor·CUT3R·Splatter Image. 모호 로그 비어있음.

## [2026-06-25] ingest | pixelSplat (feed-forward generalizable GS 시초)
- 멱등성 가드: 신규 raw(`raw/PixelSplat.md` 16p) — sources 미등재 → 처음 ingest. 부록(학습 상세·3뷰·아키텍처·한계) 포함 전체 통독. [통과]/research.
- **lint(2026-06-20) 1순위 데이터 갭 해소**: pixelSplat 6노트 평문 언급 → 정식 노트 [[pixelSplat]] 생성. MVSplat·GS-LRM의 직접 baseline.
- **핵심**: 이미지 2뷰→feed-forward 3DGS. ① 스케일 모호성=epipolar transformer(삼각측량 깊이 PE) ② local minima=깊이 확률분포+샘플링, reparameterization(α=φ_z, VAE 영감). RE10k 26.09·ACID 28.27, ~650× 빠름. 인코더 DINO ResNet+ViT.
- 고립 방지: [[MVSplat]]·[[GS-LRM]] 계보 줄의 평문 "pixelSplat"→[[pixelSplat]] 전환(역링크 2). index feed-forward GS에 시초로 편입.
- 잔여 데이터 갭(다음 후보): HexPlane·K-Planes(concepts 후보)·Dynamic3DGS·SpatialTracker 등.

## [2026-07-01] ingest | OR² (online 동적 3DGS 시간 일관성, SIGGRAPH'25)
- 멱등성 가드: raw/ 39개 md 중 유일한 미처리 `raw/onlinedynamic3DGS.md`(13p, sources 미등재) → 처음 ingest. 부록 A~E(Algorithm 1·구현·offline/V3/노이즈레벨/뷰수 비교·per-scene 표)+References 전체 통독. [통과]/research.
- **핵심**: 관측=이상신호+시변오차(센서노이즈, 8-bit<4). online 재구성은 매 프레임 과적합→정적영역 깜빡임. 해결=뷰·프레임별 **학습 residual map** $\hat M^v_t$로 오차 흡수($\tilde I_t=\hat I_t+\hat M_t$), 가우시안은 이상관측만 학습. baseline-무관 plug-in(3DGStream/HiCoM/Dynamic3DG†).
- 효과: mTV↓(시간일관성), PSNR/SSIM↑, 가우시안 수↓($G_0$0.69×·$G^{new}$0.28×)→학습가속. residual은 학습때만 저장X. SH degree 3 유지·new Gaussian 재사용이 ablation 핵심.
- cross-link: [[3D-Gaussian-Splatting]]·[[NeRF]] / offline 비교군 [[SpacetimeGS]]·[[4DGS]]·[[Deformable3DGS]]·[[Ex4DGS]]·[[3D-4DGS]] / online 이웃 [[StreamSplat]] / 개념 [[구면조화함수-SH]]·[[SfM-COLMAP]](타영역) / 유사 plug-in [[Relaxed-Rigidity-동적GS]]. index "동적 GS 모션 표현 뿌리(최적화 기반)"에 편입.
- 잔여 데이터 갭(평문 다출현, raw 미수집): 3DGStream·HiCoM·Dynamic3DGS·HexPlane·K-Planes·NeRFPlayer 등.

## [2026-07-14] ingest | C4G (compact query-based feed-forward 4D GS, 2026)
- 멱등성 가드: raw/ 40개 md 중 유일한 미처리 `raw/C4G.md`(27p, sources 미등재) → 처음 ingest. 본문(§1~5)+부록 A~F(아키텍처·loss·feature lifting·VDM·데이터셋·평가 프로토콜·포즈정렬·ablation·tracking·attention 시각화·한계)+References 전체 통독. [통과]/research.
- **핵심**: per-pixel 4D의 실패(중복 가우시안 ghost·view-dependent bias occlusion) 원인=표현 과잉 overfit. 해결=timestamp 조건 **learnable query token(N=2048)** 로 전 시간 컨텍스트 aggregate → global motion 학습. [[VGGT]] 백본·L=2 full self-attention·SH degree 0. 2K 가우시안(경쟁 802K의 0.007×↓)·포즈 불필요 SOTA, ∆t 강건.
- **창발**: 2 attention 층 상보(L1 공간대응·L2 시간근접) → 재활용해 최초 feed-forward 4D feature lifting(query/key 재사용, value만 학습). VDM(Wan2.1-VACE) refine으로 디테일 보강. 정적 선행작 **C3G** 가중치 초기화.
- cross-link: per-pixel 대조군 [[4DGT]]·[[MoVieS]](겨냥 대상)·[[DGS-LRM]]·[[StreamSplat]] / 백본 [[VGGT]] / 표현 [[3D-Gaussian-Splatting]]·[[NeRF]] / 개념(타영역) [[Transformer]]·[[위치인코딩-positional-encoding]]·[[구면조화함수-SH]]·[[DINO]]·[[Radiance Field-Volume Rendering]]. index "Feed-forward GS 복원(LRM 계보)"에 편입.
- 잔여 데이터 갭(평문, raw 미수집): C3G(정적 2K 자매작)·NeoVerse·MoGe-2·CowTracker·VACE/Wan 등.

## [2026-07-07] system | Hermes Agent 활용 가이드북 생성
- 생성: [[Hermes-Agent-활용-가이드북]] — 사용자가 Hermes로 할 수 있는 일을 wiki 운영·코딩·조사·문서화·자동화 중심으로 정리.
- 공식 Hermes docs(도구·슬래시 커맨드·스킬·메모리·cron)와 현재 vault 규칙([[raw-wiki-규칙]])을 반영.
- index system 섹션에 신규 운영 문서로 등재.

## [2026-07-25] ingest | VGGT-Ω + OmniX (신규 raw 2건)
- 멱등성 가드: raw/ 41개 md 중 미처리 2건(`raw/VGGT-Ω.md` 28p·`raw/OmniX.md` 26p, sources 미등재) → 처음 ingest. 나머지 39건 skip. 부록·References 포함 전체 통독. 둘 다 [통과]/research.
- **[[VGGT-Ω]]**: [[VGGT]] 직계 스케일업(Oxford·Meta 동일팀). 모델 0.2B→10B·데이터 2K→2M seq 거듭제곱법칙. 효율 3종(register attention 25% 대체·단일 dense head·pixel-shuffle)로 학습메모리 70%↓→15× 데이터. 동적 주석 파이프라인(VLM·Grounding DINO·COLMAP·앙상블 필터, 40M→0.8M seq) + teacher-student 자기지도. Sintel 카메라 AUC@3° 22.5→40.0(+77%), MegaSaM 50×↑, 1000+프레임/A100. register→VLA(LIBERO 97.1→98.5)·언어정렬. index "Feed-forward 3D 복원(DUSt3R 계보)"에 편입.
- cross-link: [[VGGT]]·[[DUSt3R]]·[[MASt3R]]·[[MONST3R]]/파생대조 [[MoRe]]·[[MoVieS]]/개념(타영역) [[DINO]]·[[Transformer]]·[[ViT]]/응용 [[3D-Gaussian-Splatting]]·[[NeRF]].
- **OmniX(철회)**: 신규 하위영역(3D 장면 생성·파노라마 2D-lifting·inverse rendering). 2D flow matching(Flux.1-dev) 재활용 통합 파노라마 생성·인지·완성. 기하+PBR재질(albedo·roughness·metallic) 인지→PBR-레디 3D 장면. Circular Synchronization(seam 근본해결)·Separate-Adapter(모달리티별 LoRA)·PanoX 데이터셋(UE5 합성, 실내외+재질주석 최초). 생성·내재분해 SOTA. index에 신규 섹션 "3D 장면 생성" 추가.
- cross-link: 개념(타영역) [[Transformer]]·[[ViT]]/2D-lifting 이웃 [[3D-Gaussian-Splatting]]/기하인지 대조 [[VGGT-Ω]]/image formation [[NeRF]].
- 잔여 concepts 갭(평문, 페이지 없음): flow matching·rectified flow / inverse rendering·PBR / LoRA / register token. 향후 ingest 시 신설 검토.
- 압축: VGGT-Ω 3811줄→노트 ~70줄, OmniX 1840줄→노트 ~55줄(각 ≤200줄·직접인용 ≤3줄·cross-link 타영역 ≥1 충족). 미처리 raw 0.

## [2026-07-25] fix | VGGT-Ω sources 유니코드 정규화 교정
- 멱등성 스캔이 `raw/VGGT-Ω.md`를 미처리로 오탐 → 원인: 파일명 Ω는 **U+2126(OHM SIGN, e2 84 a6)**, 노트 `sources:`는 **U+03A9(GREEK OMEGA, ce a9)** — 시각 동일·코드포인트 상이(NFC에서 U+2126→U+03A9 분해라 불일치 발생).
- 조치: `wiki/research/VGGT-Ω.md`·source meta 2파일의 `sources:` 값을 raw 실제 파일명 코드포인트(U+2126)로 교정. 재스캔 결과 VGGT-Ω 정상 매칭. (wiki 내부 wikilink/파일명은 U+03A9로 일관 유지 — 외부 참조인 sources만 교정.)

## [2026-07-25] ingest | NoPoSplat + NeoVerse (신규 raw 2건)
- 멱등성 가드: raw/ 43개 md 중 미처리 2건(`raw/NoPoSplat.md` 21p·`raw/NeoVerse.md` 15p, sources 미등재) → 처음 ingest. 나머지 skip. 부록·References 포함 전체 통독. 둘 다 [통과]/research.
- **[[NoPoSplat]]**: pose-free generalizable 3DGS(ETH·NVIDIA, ICLR'25). 첫 뷰를 **정준공간**으로 앵커, 모든 뷰 가우시안을 그 안에서 직접 예측(transform-then-fuse 탈피)→포즈 불필요. 광도손실만 학습(GT depth 불요), intrinsic token으로 스케일 모호성 해결, 순수 ViT(기하 prior 없음). 저overlap서 pose-required([[pixelSplat]]·[[MVSplat]]) 능가, 2단계 포즈추정(PnP+광도 refine)으로 DUSt3R·MASt3R·RoMa 상회. 66fps. index "Feed-forward GS 복원(LRM 계보)"에 편입.
- cross-link: [[pixelSplat]]·[[MVSplat]]·[[GS-LRM]]/DUSt3R교차 [[DUSt3R]]·[[MASt3R]]/개념(타영역) [[ViT]]·[[SfM-COLMAP]]·[[구면조화함수-SH]]/후속 [[NeoVerse]]·[[VGGT]].
- **[[NeoVerse]]**: 복원+생성 하이브리드 4D 세계모델(CASIA·CreateAI, 2026). [[VGGT]] Gaussianize + **양방향 모션 모델링**(4DGT 단방향 대조)으로 pose-free feed-forward 4DGS 복원. **온라인 degradation 시뮬**(Gaussian culling·average geometry filter)로 단안 영상만으로 학습쌍 생성→in-the-wild 1M clip 스케일러블. degraded novel-view 렌더 조건으로 Wan-T2V+Rectified Flow 생성(control branch만 학습). 정적(VRNeRF·ScanNet++)·동적(ADT·DyCheck) 복원 + 생성(VBench) SOTA. index "Feed-forward GS 복원(LRM 계보)" 4D에 편입.
- cross-link: 백본 [[VGGT]]/4D peer [[4DGT]]·[[MoVieS]]·[[StreamSplat]]·[[C4G]]/pose-free 대조 [[NoPoSplat]]·[[MONST3R]]/표현 [[3D-Gaussian-Splatting]]/개념(타영역) [[DINO]]·[[Transformer]]·[[ViT]].
- 잔여 concepts 갭(평문, 페이지 없음): rectified flow / video diffusion(Wan) / LoRA / ControlNet식 control branch — OmniX(철회)·[[C4G]]와 공유. 향후 신설 검토.
- 압축: NoPoSplat 1876줄→노트 ~70줄, NeoVerse 2185줄→노트 ~70줄(각 ≤200줄·직접인용 ≤3줄·cross-link 타영역 ≥1 충족). 미처리 raw 0.

## [2026-07-25] ingest | C3G (컴팩트 2K 가우시안 정적 GS)
- 멱등성 가드: NoPoSplat·NeoVerse ingest 후 재스캔에서 `raw/C3G.md`(28p, 3597줄) 신규 출현(세션 중 Drive 동기화, 02:44 생성). sources 미등재 → 처음 ingest. 부록 A~F 포함 전체 통독. [통과]/research.
- **[[C3G]]**: KAIST CVLAB·ETH·Sony. per-pixel 대신 **N=2048 학습가능 query token**으로 필수 위치 컴팩트 가우시안(~2K, LSM 65×↓·메모리 4.1MB)만 예측. 광도손실만 학습해도 **각 토큰이 뷰 간 일관 영역에 attend하는 창발** → 이 attention 재활용(C3G-F, value projection만 학습)해 임의 2D 피처(LSeg·MaskCLIP·DINOv2/v3·VGGT tracking)를 view-invariant 3D로 압축 없이 lift. VGGT 인코더·SH degree 0·RAIN-GS low-pass. NVS 경쟁적(2K vs 수백만), 3D open-vocab seg·다중뷰 대응(PCK) SOTA. index "Feed-forward GS 복원(LRM 계보)"에 편입.
- **갭 해소**: [[C4G]] 노트가 평문 참조하던 "정적 선행작 C3G"(같은 KAIST CVLAB, C4G가 C3G 가중치로 초기화)를 [[C3G]] 링크로 승격. 겸사겸사 C4G 노트의 NeoVerse 평문도 [[NeoVerse]] 링크로 교정.
- cross-link: 직계후속 [[C4G]]/대조 [[NoPoSplat]]·[[pixelSplat]]·[[MVSplat]]·[[GS-LRM]]/백본 [[VGGT]]/표현 [[3D-Gaussian-Splatting]]/개념(타영역) [[DINO]]·[[구면조화함수-SH]]·[[Transformer]]·[[ViT]].
- 압축: C3G 3597줄→노트 ~75줄(≤200줄·직접인용 ≤3줄·cross-link 타영역 ≥1 충족). 미처리 raw 0.

## [2026-07-25] lint | all 영역 건강 진단 (신규 5건 ingest 후)
- 모순 0 / 미처리 raw 0 / 압축 룰 위반 0(콘텐츠 노트 전부 ≤200줄·cross-link ≥3, rulebook만 예외=거버넌스 문서) / 모호 로그 비어있음.
- **깨진 링크 1(상)**: [[OR2-온라인동적GS]]의 출처 인용이 raw 파일명(`onlinedynamic3DGS`)을 가리켜 미해결 — research 노트 37개 중 유일하게 **source-meta 노트 없음**(2026-07-01 ingest 시 누락). 조치: `sources/2026-07-01-OR2-논문.md` 신설 + OR² 인용 링크 교정 + index _sources_ 등재.
- **고립(중)**: 확립된 노트 중 peer 역링크 0 = [[OR2-온라인동적GS]](2026-07-01, 동적GS뿌리 클러스터인데 peer 무연결)·OmniX(철회)(신규 단독 하위영역). 금세션 신규(VGGT-Ω·C3G·NoPoSplat·NeoVerse)는 inbound 낮으나 정상(누적 예정).
- **데이터 갭(중)**: 생성형 확산 prior 개념군(flow matching[OmniX·C4G]·rectified flow[NeoVerse]·video diffusion/VDM[NeoVerse·C4G]·control branch·LoRA) — research 3+노트가 의존하나 concepts 페이지 없음. 후보: [[flow-matching-생성prior]] 신설. (baseline 평문 AnySplat·MegaSaM·Splatt3R·DA3·PI3는 raw 미수집이라 유지.)
- 진단만, 자동수정 X. 조치는 사용자 승인 후 별도.

## [2026-07-25] fix | lint 권고 3건 일괄 조치 (사용자 승인)
- **깨진 링크/source-meta 누락 해소**: [[2026-07-01-OR2-논문]] source-meta 신설(기존 OR² 노트·log 기반, raw 재읽기 없이) → OR² 인용 링크를 raw 파일명(onlinedynamic3DGS) 대신 이 source-meta로 교정, index _sources_ 등재. research/source-meta 37:37 일치.
- **데이터 갭 해소**: concepts [[flow-matching-생성prior]] 신설(flow matching·rectified flow·video diffusion·LoRA·control branch 앵커). OmniX(철회)·[[NeoVerse]]·[[C4G]] 3노트의 평문 생성개념을 이 페이지로 양방향 링크(각 노트 개념 line 교정). index concepts에 "생성 prior" 소섹션 추가.
- **고립 해소**: [[OR2-온라인동적GS]]에 peer 역링크 부여([[StreamSplat]]·[[NeoVerse]]→OR², 0→2). OmniX(철회)도 [[NeoVerse]]·concepts→링크로 0→2. flow-matching 페이지 inbound 3.
- **부수 정리**: [[StreamSplat]] 본문 평문 pixelSplat·MVSplat·NoPoSplat를 위키링크화. lint 로그 내 자기참조 raw 파일명 표기를 코드/평문으로 정리(broken link 재생성 방지).
- 재검: 미해결 wikilink 0(blog 리뷰·asset embed 제외), 미처리 raw 0, ≥200줄 콘텐츠 노트 0.

## [2026-07-25] system | VGGT 백본 생태계 MOC 신설 (lint C-tier 제안)
- 생성: [[VGGT-백본-생태계]] — [[VGGT]]를 백본/인코더로 쓰는 후속작을 index 클러스터 넘어 "무엇을 VGGT 위에 얹었는가" 축으로 재편한 MOC(가로지르는 지도). 뿌리 [[VGGT]] + ①스케일업 [[VGGT-Ω]] ②동적/스트리밍 [[MoRe]] ③Gaussianize [[MoVieS]]·[[C3G]]·[[C4G]]·[[NeoVerse]]. 대비군(VGGT 백본 아님) [[NoPoSplat]]·[[DUSt3R]]·[[MASt3R]] 명시.
- 등재: index research 섹션 상단에 MOC 포인터 1줄, [[VGGT]] 노트 관련에 "후속 생태계(MOC)" 링크(inbound 확보).
- 부수 효과: MOC가 6개 VGGT 의존 노트(신규 4건 포함)에 inbound 부여 → 금세션 신규 노트 고립도 추가 완화.
- 개념(타영역) [[DINO]]·[[Transformer]]·[[ViT]] 링크로 §C cross-link 규칙 충족. 미해결 wikilink 0 유지.

## [2026-07-26] ingest | Shape of Motion (단안 영상 4D 복원 + 장거리 3D 트래킹)
- 멱등성 가드: raw/ 42개 md 중 유일한 미처리 `raw/ShapeOfMotion.md`(17p, 2202줄, 세션 중 Drive 동기화 출현) → sources 미등재 → 처음 ingest. 본문 + References + Supplement A~G(전처리·학습·평가·시각화·NVIDIA·DynMF 재구현) 전체 통독. [통과]/research.
- **[[ShapeOfMotion]]**: UC Berkeley(Wang·Ye·Gao·Kanazawa), CVPR'25. 단안 영상 하나에서 **영속 장거리 3D 모션 궤적** 복원. 핵심=(1) 3D 모션을 소수 **SE(3) 모션 기저(B=10)** 선형결합으로 표현→저차원 강체 그룹 소프트 분해, (2) off-the-shelf 노이즈 prior(MegaSaM 포즈·Depth Anything 깊이·TAPIR 2D트랙·Track-Anything 마스크)를 전역 일관 4D로 융합. rigidity·시간평활 정규화. iPhone·Kubric 3D/2D 트래킹·NVS SOTA, per-scene 최적화(A100 2h·140fps). index "동적 GS 모션 표현 뿌리(최적화 기반 4D)"에 **모션 기저 분해** 패러다임으로 편입.
- cross-link: 최적화 4D 형제 [[4DGS]]·[[Deformable3DGS]](직접 baseline D-3DGS)·[[SpacetimeGS]]·[[native4DGS]]·[[OR2-온라인동적GS]] / feed-forward 트래킹 대비 [[MoVieS]]·[[StreamSplat]]·[[NeoVerse]]·[[C4G]] / 표현 [[3D-Gaussian-Splatting]]·[[NeRF]] / 개념(타영역) [[SfM-COLMAP]]·[[Radiance Field-Volume Rendering]]·[[위치인코딩-positional-encoding]].
- 잔여 concepts 갭(평문): 장거리 point tracking(TAPIR·CoTracker·TAP-Vid) — MoVieS·StreamSplat·본 논문 공유, 향후 앵커 검토. baseline 평문 MegaSaM·Depth Anything·DynMF·SpatialTracker·DELTA는 raw 미수집이라 유지.
- 압축: 2202줄→노트 ~55줄(≤200줄·직접인용 ≤3줄·cross-link 타영역 ≥1 충족). 미처리 raw 0.

## [2026-07-26] ingest | LGM + Long-LRM + BTimer (LRM 계보 확장 3건)
- 멱등성 가드: raw/ 43개 md 중 미처리 3건(`LGM.md` 20p·`Long-LRM.md` 14p·`BTimer.md` 14p, 세션 중 Drive 동기화 출현) → sources 미등재 → 처음 ingest. 부록·References 포함 전체 통독. 모두 [통과]/research, "Feed-forward GS 복원(LRM 계보)"에 편입.
- **[[LGM]]**(PKU·NTU, ECCV'24): 텍스트/이미지→3D **객체 생성** ~5초. off-the-shelf 멀티뷰 확산(MVDream·ImageDream) 4뷰 → 비대칭 U-Net per-pixel 가우시안(65,536)·512 해상도, grid distortion·camera jitter augmentation, Gaussians→NeRF→mesh 추출. [[GS-LRM]]의 생성 분파. cross-link: [[GS-LRM]]·[[pixelSplat]]·[[flow-matching-생성prior]](멀티뷰 확산)·[[3D-Gaussian-Splatting]]·[[NeRF]]·[[구면조화함수-SH]]·[[Transformer]].
- **[[Long-LRM]]**(OSU·Adobe, 2025): 32뷰 960×540 → 360° **광범위 장면** 3DGS 1초(GS-LRM 대비 토큰 60×·250K). **Mamba2+트랜스포머 하이브리드**({7M1T}×3)로 선형 복잡도 확보 + token merging(1/4) + Gaussian pruning(opacity L1). depth 정규화(DepthAnything). 최적화 3DGS 대비 800×. cross-link: [[GS-LRM]]·[[BTimer]]·[[Mamba-선형시간시퀀스]]·[[SSM]]·[[Transformer]]·[[3D-Gaussian-Splatting]]·[[Scaffold-GS]]. **개념 교차**: Mamba/SSM(원래 Hamba 손복원 전용)을 3D 장면 복원으로 확장 → 두 concepts 노트에 backlink 추가.
- **[[BTimer]]**(NVIDIA, NeurIPS'25): **bullet-time 정식화** — context에 목표 timestamp 임베딩 → 그 순간 완전한 3DGS aggregate. 정적·동적 통일·RGB 손실만·GS-LRM ViT 백본. NTE(3D-free) 빠른 모션 보강. curriculum(정적→동적 co-train +PANDA-70M→long-context). 12뷰 150ms. cross-link: [[GS-LRM]]·[[Long-LRM]]·[[ShapeOfMotion]](최적화 대비)·[[4DGT]]·[[MoVieS]]·[[StreamSplat]]·[[NeoVerse]]·[[3D-Gaussian-Splatting]]·[[Transformer]].
- index: LRM 계보 계보줄에 **스케일업 축**(뷰·범위 Long-LRM / 시간 BTimer / 객체 생성 LGM) 명시 + 항목 3줄. _sources_ 등재. Mamba 개념 index 라인에 Long-LRM 병기.
- 잔여 평문(raw 미수집): L4GM(4D LGM·BTimer 선행)·LVSM(BTimer NTE 착안)·Gamba/MVGamba(Mamba 객체)·MVDream/ImageDream·DepthAnything. 
- 압축: LGM 1045→~60줄·Long-LRM 1974→~60줄·BTimer 1223→~60줄(각 ≤200·직접인용 ≤3·cross-link 타영역 ≥1). 미처리 raw 0.

## [2026-07-26] lint | all 영역 건강 진단 (LRM 확장 3건 ingest 후)
- 규모: research 42(+MOC 1 포함)·source-meta 41·concepts 16·courses 9. 미처리 raw 0 / 미해결 wikilink 0 / ≥200줄 콘텐츠 노트 0 / cross-link <3 노트 0(rulebook 예외) / 모호 로그 비어있음.
- **모순 후보 1(상)**: [[BTimer]] "단안 동적 실시간 feed-forward **최초**"(arXiv 2412.03526, 2024-12) vs [[DGS-LRM]] "**최초의** feed-forward deformable GS LRM"(arXiv 2506.09997, 2025-06). 범위가 다르고(bullet-time 장면 복원 vs deformable GS+scene flow) 시점도 BTimer가 선행이라 양립 가능하나, **두 노트가 서로를 전혀 참조하지 않아** 교차 독해 시 충돌로 보임. 조치: 양쪽에 범위 한정어 + 상호 링크(또는 `> [!warning] 모순` 콜아웃).
- **고립(중)**: peer 역링크 0~1 = [[LGM]](0)·[[BTimer]](1)·[[ShapeOfMotion]](1)·[[VGGT-백본-생태계]](1, MOC라 inbound 적은 게 자연스러움)·[[Hermes-Agent-활용-가이드북]](0, system 문서). 앞의 3건은 금일·전일 신규라 out-link만 풍부한 상태 — LRM 계보 peer 간 상호 링크로 해소 가능.
- **데이터 갭(중)**: ① **포인트 트래킹 개념군**(TAPIR·CoTracker·SpatialTracker·TAP-Vid) — research 7노트(POMATO·NeoVerse·VGGT·MoVieS·DGS-LRM·C4G·ShapeOfMotion) 공유하나 concepts 페이지 없음. 가장 넓게 퍼진 미개설 개념. ② **L4GM** — 4노트(LGM·BTimer·4DGT·DGS-LRM) 평문 공유, 과거 `[[GS-LRM|L4GM]]` 오링크를 유발했던 이력(2026-06-17 교정). ③ MegaSaM(3)·AnySplat(2)·LVSM(2). 전부 raw 미수집이라 현행 평문 유지가 원칙.
- 진단만, 자동수정 X. 조치는 사용자 승인 후 별도.

## [2026-07-26] fix | lint 권고 3건 일괄 조치 (사용자 승인)
- **모순 후보 해소(상)**: [[BTimer]]·[[DGS-LRM]] 양쪽 "최초" 주장에 **범위 한정어** 부여(BTimer=bullet-time 장면 NVS·2024-12 선행 / DGS-LRM=deformable GS+scene flow 명시 예측·2025-06 후속) + 두 노트 관련 섹션에 **상호 링크**("최초 범위 대조") 추가 → 교차 독해 시 충돌로 읽히던 문제 제거. 콜아웃 대신 범위 명시를 택함(실제 모순이 아니라 scoping 문제이므로).
- **데이터 갭 해소(중)**: concepts [[장거리-point-tracking]] 신설 — TAP 문제 정의·난점(장거리 drift·occlusion·2.5D 리프팅 모호성)·주요 방법(TAPIR·CoTracker·SpatialTracker·TAP-Vid·RAFT-3D 지표)·3D 연구에서의 **3역할**(입력 prior / 평가 축 / 부가 출력) + frame-space↔world-space, 2.5D↔4D 대비 구도 정리. research 6노트([[ShapeOfMotion]]·[[MoVieS]]·[[POMATO]]·[[VGGT]]·[[NeoVerse]]·[[C4G]]) + [[DGS-LRM]] 개념/tracking 라인에서 양방향 링크. index concepts에 "모션·대응" 소섹션 추가.
- **고립 해소(중)**: [[LGM]] 0→1([[GS-LRM]]의 평문 "LGM(concurrent)"을 링크화 + 객체 생성 분기 설명). [[BTimer]] 1→3(GS-LRM "스케일업 후계" 라인 신설 + DGS-LRM 상호 링크). [[Long-LRM]]도 GS-LRM서 역링크 획득. [[ShapeOfMotion]] 1→2([[Deformable3DGS]]에 "직접 baseline으로 인용됨" 추가 — D-3DGS가 ShapeOfMotion의 비교군인 실제 관계).
- 재검: 미해결 wikilink 0, 미처리 raw 0, ≥200줄 콘텐츠 노트 0, cross-link <3 노트 0.

## [2026-07-27] 철회(retract) | OmniX — 동명이 논문 오박제 자료 삭제
- 사용자 확인: 2026-07-25 ingest한 OmniX는 **의도한 논문이 아니었음**(같은 이름 다른 논문을 raw에 넣은 실수). 관련 wiki 자료 전면 삭제 요청.
- **오박제된 논문**: "OmniX: From Unified Panoramic Generation and Perception To Graphics-Ready 3D Scenes" (Huang et al., HKU·Kuaishou, arXiv:2510.26800) — 파노라마 생성·인지·PBR.
- **현재 `raw/OmniX.md`(2026-07-27 교체됨)**: "OmniX: Any-view and Any-time 4D Reconstruction via Feed-forward Trajectory Fields" (Jiang et al., CAS·Tencent Hunyuan, arXiv:2607.10840, 19p/1401줄) — **별개 논문, 아직 미박제**.
- 삭제: `wiki/research/OmniX.md`, `wiki/research/sources/2026-07-25-OmniX-논문.md`.
- index: **"3D 장면 생성 (2D lifting·파노라마·inverse rendering)" 섹션 전체 제거**(OmniX 전용 섹션이었음) + _sources_ "장면생성" 항목 제거 + concepts flow-matching 설명에서 OmniX 삭제.
- 참조 정리: [[NeoVerse]](생성 이웃 링크)·[[2026-07-25-NeoVerse-논문]](갭 문구)·[[flow-matching-생성prior]](본문·frontmatter `sources`)에서 OmniX 제거. flow-matching 앵커는 [[NeoVerse]]·[[C4G]]가 여전히 근거이므로 **노트 자체는 유지**.
- raw/는 룰 §제약대로 **미수정**(`raw/OmniX.md`·`raw/assets/OmniX/` 보존) — 현재 파일은 의도한 신규 논문이므로 삭제 대상 아님.
- ⚠️ **멱등성 주의**: 본 log 엔트리와 위 과거 ingest 엔트리에 문자열 `OmniX.md`가 남아 있어, 다음 `/ingest` 스캔이 raw/OmniX.md를 "이미 처리됨"으로 오판할 수 있음. 신규 4D OmniX 박제는 **사용자가 명시 요청**해야 진행(Q0.5 예외 경로).
- 후속 정리: 과거 ingest/lint 엔트리의 OmniX 노트·source-meta 위키링크를 `OmniX(철회)` 평문으로 중립화(기록 내용은 보존, dangling link만 제거). 미해결 wikilink 0 복구.

## [2026-07-27] ingest | OmniX (4D 궤적장) — 철회 후 올바른 동명 논문 재박제
- **Q0.5 예외 경로**: log에 `OmniX.md` 문자열이 남아 스캔은 "처리됨"으로 보이나, 이는 2026-07-27 철회된 **다른 논문**(arXiv:2510.26800 파노라마)의 기록. 현재 raw는 별개 논문이고 **사용자가 명시 요청**하여 진행. 19p 전체 통독.
- **[[OmniX]]**(CASIA·Tencent Hunyuan, arXiv:2607.10840, 2026-07): any-view·any-time **feed-forward 4D 복원**. 동적 전경 모션과 정적 기하를 **명시적으로 분리**, 모션의 희소·저랭크 구조로 상위 20% **dynamic token**만 궤적 변환 기저를 예측(**SSA**) → **DTSH**의 deformable 샘플링으로 per-pixel 궤적·dynamic score 획득(토큰 선택 미분 가능). 단안/시간단절 영상쌍/이미지+영상 혼합 입력, 카메라 모션 180°까지 강건. **UE5 데이터 엔진 80K 장면·1.28M 다중뷰 영상**. dense 궤적·TAPVid-3D SOTA, depth(KITTI 0.024)·포즈(Sintel ATE 0.108) 경쟁력, 2.15s. index "Feed-forward 3D 복원(DUSt3R 계보)"에 **4D 궤적장**으로 편입.
- **핵심 교차**: [[ShapeOfMotion]]의 궤적 변환 정식화를 **명시 인용**(§3.1) → 최적화 SE(3) 모션 기저를 feed-forward 궤적장 기저로 이식. 양 노트 상호 링크로 "저차원 모션 기저"의 최적화↔feed-forward 축 형성. [[장거리-point-tracking]] 앵커에도 "반복 트래킹→dense 회귀 전환" 사례로 등재.
- cross-link: [[DUSt3R]]·[[VGGT]]·[[MONST3R]]·[[POMATO]]·[[MoRe]]·[[VGGT-Ω]] / [[ShapeOfMotion]] / 개념(타영역) [[장거리-point-tracking]]·[[Transformer]]·[[ViT]]·[[위치인코딩-positional-encoding]]·[[SfM-COLMAP]].
- source-meta에 **동명이 논문 주의 콜아웃** 명기(철회된 파노라마 OmniX와 무관함을 영구 기록).
- 잔여 평문(raw 미수집): DepthAnything3(백본)·VDPM·TraceAnything·St4RTrack·SpatialTrackerV2·π³·PAGE-4D·D4RT.
- 압축: 1401줄→노트 ~55줄(≤200·직접인용 ≤3·cross-link 타영역 ≥1). 미처리 raw 0.

## [2026-07-27] lint | all 영역 건강 진단 (OmniX 철회·재박제 후)
- 규모: research 42(MOC 1 포함)·source-meta 41·concepts 17·courses 9·system 2. 미처리 raw 0 / 미해결 wikilink 0 / ≥200줄 콘텐츠 노트 0 / cross-link <3 노트 0 / **frontmatter 필수키(area·created·sources·tags) 누락 0** / 모호 로그 비어있음.
- **모순 후보 1(상)**: [[POMATO]](2025) "TAPVid-3D 3D point tracking SOTA"(PointOdyssey·ADT·PStudio) vs [[OmniX]](2026) "TAPVid-3D 전부 SOTA"(ADT·DriveTrack·PStudio). **ADT·PStudio 두 서브셋이 겹쳐** 시점 정보 없이는 충돌로 읽힘. OmniX→POMATO 링크는 있으나 POMATO→OmniX 역참조 없음. 2026-07-26 [[BTimer]]/[[DGS-LRM]] 건과 **동일 패턴**(SOTA 주장에 시점·범위 한정어 부재).
- **고립(중)**: peer 역링크 0~1 = [[Hermes-Agent-활용-가이드북]](0, system 문서)·[[VGGT-Ω]](1)·[[VGGT-백본-생태계]](1, MOC)·[[raw-wiki-규칙]](1, 헌법)·[[블록체인]](1, 과목 허브). **[[VGGT-Ω]]는 OmniX 철회의 부작용** — 삭제된 파노라마 OmniX가 유일한 peer 인바운드("기하 인지 대조")였어서 2→1로 하락. 신규 [[OmniX]](2)는 같은 DUSt3R 계보 2026년 진전이라 연결 여지 있음.
- **데이터 갭(중)**: ① **SpatialTracker/SpatialTrackerV2** — research 5노트([[OmniX]]·[[POMATO]]·[[ShapeOfMotion]]·[[MoVieS]]·[[DGS-LRM]]) + [[장거리-point-tracking]] 앵커까지 6곳 언급, **현재 위키에서 가장 많이 인용된 미수집 연구**. ② **L4GM** 4노트([[LGM]]·[[4DGT]]·[[BTimer]]·[[DGS-LRM]]). ③ MegaSaM 3노트. 전부 raw 미수집이라 평문 유지가 원칙이나 ①②는 ingest 가치 높음.
- 진단만, 자동수정 X. 조치는 사용자 승인 후 별도.

## [2026-07-27] fix | lint 권고 3건 + 룰북 개정 (사용자 승인)
- **룰북 §E 신설(재발 방지, 상)**: [[raw-wiki-규칙]]에 **"우선권 주장 표기(SOTA·최초)"** 섹션 추가 — "최초"는 `저자 주장`+범위·기준연월 한정, "SOTA"는 **벤치마크·서브셋+연도** 명시, 선·후행 노트 **상호 링크**, 갱신 시 선행 노트에 "후속 X가 갱신" 1줄. 판정 기준(범위·시점 다르면 모순 아님 / 같은데 결과 다르면 진짜 모순→콜아웃)도 명문화. CLAUDE.md §6.5로 요약 반영. → 2026-07-26 [[BTimer]]/[[DGS-LRM]], 금일 [[POMATO]]/[[OmniX]] 두 사례의 **개별 수정이 아닌 구조적 예방**.
- **룰북 Q0.6 신설(멱등성 약점 보강)**: Q0.5에서 "이미 있음"이면 바로 skip하지 않고 **헤더 ~30줄만 읽어 제목·arXiv ID·저자·created·줄수를 대조**. 불일치(동명이 자료 교체)면 처음 보는 raw로 간주 + 기존 박제분 철회 여부 확인. 근거: 2026-07-27 OmniX 오판 사례. "파일명은 키가 아니라 힌트"로 명시. CLAUDE.md §4에도 게이트 순서(Q0→Q0.5→Q0.6) 반영.
- **모순 후보 해소(상)**: [[POMATO]] "TAPVid-3D SOTA"→**"2025년 기준 SOTA"** + "이후 [[OmniX]](2026)가 ADT·PStudio 포함 갱신" 명시 + 관련에 "후속 갱신" 항목 신설. [[OmniX]]도 **"2026년 기준 SOTA"** + 선행 POMATO와 서브셋 겹침 명시 → 신설 §E를 첫 적용.
- **고립 해소(중)**: [[VGGT-Ω]] 1→2 — [[OmniX]]에 "2026 계보 진전 대비" 추가(VGGT-Ω=**백본 축** 스케일업 vs OmniX=**출력 축** 궤적장, 상보 관계). OmniX 철회로 잃었던 인바운드를 같은 계보 신규 노트로 복구.
- **데이터 갭 보강(중)**: SpatialTracker/V2는 raw 미수집이라 페이지 신설 불가(§C 인용 원칙) → 대신 [[장거리-point-tracking]] 앵커의 해당 항목을 **박제된 5노트의 서술로 확장**([[POMATO]]·[[DGS-LRM]]·[[MoVieS]]·[[ShapeOfMotion]]·[[OmniX]] 각각이 보는 위치 + 공통 한계). raw 수집 시 **최우선 ingest 후보**로 유지.
- 재검: 미해결 wikilink 0, 미처리 raw 0, ≥200줄 노트 0, cross-link <3 노트 0, frontmatter 누락 0.

## [2026-07-31] ingest | GMD + BeyondEntropy (모호 2건 → 사용자 판정 후 박제)
- 멱등성 가드: 미처리 2건(`raw/GMD.md` 28p·`raw/BeyondEntropy.md` 30p). **둘 다 3D Vision이 아니라** 룰북 §A Q1/§B ④ **[모호]** 판정 → §D에 따라 전체 통독 전에 발췌+2옵션 제시 → 사용자 선택 후 각각 [통과]. 이후 부록·References 포함 전체 통독. 모호 사례 로그 2건 기록(룰북 §D).
- **[[Drifting-Model-원스텝생성]]** (concepts, GMD): Kaiming He 팀. 확산·flow matching이 **추론 시** 반복 갱신하는 것을 **학습 시간 pushforward 분포 진화**로 옮겨 **1-NFE** 달성. **drifting field**의 반대칭($V_{p,q}=-V_{q,p}$)이 $q=p\Rightarrow V=0$ 평형을 보장, stop-gradient 타깃으로 손실 정의(손실값=$\|V\|^2$). mean-shift식 인력/척력 + softmax 정규화 커널(InfoNCE 유사), 자기지도 피처 공간 필수(latent-MAE > MoCo·SimCLR). ImageNet 256² latent FID **1.54**·pixel **1.61** 원스텝 SOTA, Diffusion Policy 1-NFE 대체. 한계: $V\to0\Rightarrow q\to p$ 역방향 미보장.
- cross-link: [[flow-matching-생성prior]](직접 대안)·[[Transformer]]·[[ViT]]·[[DINO]] / 연구 연결 [[NeoVerse]]·[[C4G]](다단계 VDM refine을 원스텝으로 바꿀 여지 — 미검증 명시).
- **[[BeyondEntropy-ICT]]** (research, **도메인 확장**): RLVR의 엔트로피 붕괴↔폭발 딜레마를 **토큰 로짓 분포편차**로 해소. 2차 Rényi $H_2$ + **strategy purity** $\beta$ 기준 분기 이론(고확신→붕괴, 롱테일→폭발), 그룹평균과 **JS divergence** 상위 10% unique token만 갱신(Sparse-GRPO, 보상·advantage·KL 불변). Qwen2.5 0.5B~7B·7벤치서 GRPO/20-Entropy/STAPO 상회, **P@4 상승폭 > P@1**(탐색 다양성). JS > Wasserstein > KL. 한계: 1차 근사가 다토큰 결합·모멘텀 생략(저자도 "국소 진단"이라 명시).
- **도메인 확장 반영**: CLAUDE.md §1 정체성에 LLM/RL 추가 + 확장 이력 명시, index research에 "LLM/강화학습" 별도 클러스터 신설(3D 계보와 무관함을 주의로 병기). 이후 Q1 판정에서 "3D Vision 아님"만으로 반려 금지.
- **구조 신설**: `wiki/concepts/sources/` — GMD의 유일한 박제처가 concepts라 `{영역}/sources/` 관례를 concepts에도 적용(기존엔 research·courses만 보유).
- ⚠️ **raw 데이터 품질**: `raw/GMD.md`에 **null 바이트 8개**가 있어 `file`이 바이너리로 판정, `grep`이 `-a` 없이는 이 파일을 조용히 스킵함(초기 주제어 스캔이 전부 0을 반환한 원인). Read 도구는 정상. raw/ 수정 금지라 원본 유지, source-meta에 경고 기록.
- 압축: GMD 3451줄→노트 ~45줄, BeyondEntropy 2667줄→노트 ~50줄(각 ≤200·직접인용 ≤3·cross-link 타영역 ≥1). 미처리 raw 0.

## [2026-07-31] lint | all 영역 건강 진단 (GMD·BeyondEntropy ingest 후)
- 규모: research 43(MOC 1 포함)·research-sources 42·concepts 18·concepts-sources 1·courses 9·system 2. 미처리 raw 0 / 미해결 wikilink 0 / ≥200줄 0 / cross-link <3 노트 0 / frontmatter 누락 0.
- **모순 0**: §E 우선권 표기 규칙 도입 후 신규 2건 모두 SOTA 주장에 벤치마크·연도를 명시(ImageNet 256² 원스텝 SOTA / Qwen2.5 7벤치)해 충돌 없음. 규칙이 실제로 작동.
- **단방향 링크 1(중)**: [[Drifting-Model-원스텝생성]]→[[flow-matching-생성prior]]는 "**직접 대안**"으로 2곳 참조하나 **역방향 없음**. flow-matching 앵커만 읽는 독자는 대안 패러다임의 존재를 모름. §E "선·후행 노트 상호 링크" 정신과 어긋남(SOTA 주장은 아니나 같은 territory 관계).
- **고립(중)**: peer 역링크 ≤1 = [[Hermes-Agent-활용-가이드북]](0, system 문서)·[[BeyondEntropy-ICT]](1)·[[VGGT-백본-생태계]](1, MOC)·[[raw-wiki-규칙]](1, 헌법)·[[블록체인]](1, 과목 허브). **[[BeyondEntropy-ICT]]는 구조적 고립** — LLM/RL 도메인의 유일 노트라 peer가 없음(3D 노트와 계보 무관). 신규 [[Drifting-Model-원스텝생성]]은 2로 정상 안착.
- **데이터 갭(중)**: ① **SpatialTracker** 6곳(research 5 + 앵커) — 여전히 최다 인용 미수집. ② **Depth Anything** 5곳(Long-LRM·OmniX·4DGT·ShapeOfMotion·StreamSplat) — 신규 ingest로 3→5곳 증가, 여러 4D 논문의 공통 depth prior. ③ L4GM 4곳 ④ MegaSaM 3곳. ⑤ **정보이론 개념군**(KL/JS divergence·엔트로피·InfoNCE)이 이제 5노트(MoRe·MASt3R·VGGT-Ω·BeyondEntropy-ICT·Drifting)에 분산 — 도메인 확장으로 3D와 LLM을 **가로지르는** 개념이 됨.
- **모호 로그**: 첫 2건 기록됨(GMD·BeyondEntropy). 누적 패턴 판단엔 아직 표본 부족.
- 진단만, 자동수정 X. 조치는 사용자 승인 후 별도.

## [2026-08-01] fix | lint 권고 3건 조치 (사용자 승인)
- **단방향 링크 해소(중)**: [[flow-matching-생성prior]]에 "대안 패러다임" 항목 추가 → [[Drifting-Model-원스텝생성]]으로 역링크. 기존엔 Drifting→flow-matching 단방향이라 앵커만 읽는 독자가 대안의 존재를 몰랐음(§E "선·후행 상호 링크" 정신 적용).
- **정보이론 앵커 신설(중)**: concepts [[정보이론-분포거리]] — 엔트로피($H_1$·2차 Rényi $H_2$)·KL(비대칭 mode-seeking)·JS(대칭·유계)·InfoNCE의 정의와 성질 + **"같은 도구, 다른 목적" 표**(매칭 [[MASt3R]] / 자기지도·언어정렬 [[VGGT-Ω]] / 모션분리 [[MoRe]] / 탐색 [[BeyondEntropy-ICT]] / 생성 [[Drifting-Model-원스텝생성]]·[[flow-matching-생성prior]]) + 실무 선택 기준(대칭성·categorical 어휘·롱테일). 5개 노트에 양방향 링크.
- **고립 해소(중)**: [[BeyondEntropy-ICT]] 1→2. **구조적 고립**(LLM/RL 도메인 단독 노트라 peer 부재)이었으므로 억지 링크 대신 [[정보이론-분포거리]] 경유로 [[VGGT-Ω]]·[[MASt3R]]와 **수학적 간접 연결**을 명시. 도메인 확장의 다리를 개념 축으로 놓은 셈.
- index concepts에 "정보이론 (3D ↔ LLM 가로지름)" 소섹션 신설.
- 재검: 미해결 wikilink 0, 미처리 raw 0, ≥200줄 0, cross-link <3 노트 0, frontmatter 누락 0.

## [2026-08-01] ingest | SC-GS + MoSca + 4D Scaffold-GS + ATSplat (동적 GS 3 + 컴팩트 feed-forward 1)
- 멱등성 가드: 미처리 4건(`SC-GSS.md` 11p·`MoSca.md` 13p·`4DScaffold-GS.md` 17p·`ATSplat.md` 18p, 총 8161줄) → sources 미등재 → 처음 ingest. 부록·References 포함 전체 통독. 모두 [통과]/research(3D Vision).
- **[[SC-GS]]**(HKU, CVPR'24): 모션=희소 제어점(~512)·외형=조밀 가우시안(~100K) **명시적 분해**. 제어점당 MLP가 시변 6-DoF → KNN 이웃 4개를 RBF 가중 **LBS 보간**. **ARAP**(궤적 기반 이웃·SVD 국소회전)로 강체성 강제. 적응적 제어점 prune/clone. **control graph 조작으로 학습 밖 모션 편집**. D-NeRF 43.31(4D-GS 34.01). 한계: 포즈 부정확·specular 취약.
- **[[MoSca]]**(UPenn·Stanford, 2024): casual 단안 **완전 자동 pose-free** 시스템. 6-DoF 궤적 노드 + **curve distance** 엣지(위상 변화 처리) + **DQB**(SE(3) 다양체 보간). 2D foundation prior(깊이·장거리 트랙·epipolar error)를 3D lift 후 ARAP·속도·가속도로 정련 → **전 시점 가우시안 전역 융합**(4/8 프레임만 쓰면 19.32→16.96/17.26 급락, 핵심). tracklet BA로 포즈·초점거리 자체 해결(Sintel·TUM서 MONST3R·DUSt3R 능가). 대응 PCK-T 0.824로 **입력 트래커(0.779)보다 향상**.
- **[[4D-Scaffold-GS]]**(연세대, 2025): 저장 절감을 위해 가우시안 **수를 줄이는 대신 anchor 특징으로 압축**. **Scaff-naive 실패 진단** — Scaffold-GS의 anchor growing이 전 프레임 그래디언트를 평균해 짧게 등장하는 동적 영역이 신호를 못 받음 → **dynamic-aware anchor growing**(활성 시에만 누적 + 커버리지 σ 역가중, ablation 최대 기여 29.57→25.77). 선형 모션(3파라미터) + **일반화 가우시안 시간 불투명도**. N3DV 동적 28.86@149MB vs 4DGS 27.65@6194MB.
- **[[ATSplat]]**(연세대·NUS, 2026): feed-forward 3DGS가 per-pixel 회귀로 잃은 **적응적 용량 배분** 복원. 성긴 **3D anchor token + 상대 offset**(픽셀격자 탈피) + **ATE**(토큰 불확실도를 예측하되 중간 가우시안의 실제 오차맵을 래스터화해 지도 — feed-forward가 렌더 오차를 못 보는 한계 우회). 가우시안 5.7×↓(23K)로 SOTA, 저overlap·외삽서 특히 강함, 불확실도 임계로 장면별 동적 예산.
- **주목할 교차**: [[4D-Scaffold-GS]]·[[ATSplat]]은 **같은 연세대 그룹**(In Cho·Seon Joo Kim 공저)의 "어디에 용량을 더 줄 것인가"라는 동일 질문의 두 답 — 전자는 **최적화 기반 시간 커버리지 보정 그래디언트**, 후자는 **feed-forward 학습된 불확실도**. 양 노트에 상호 링크. [[SC-GS]]·[[MoSca]]·[[ShapeOfMotion]]은 **희소 모션 기저** 3계열(제어점/그래프 노드/전역 SE(3) 기저)로 묶어 index 계보줄에 명시.
- index: 동적 GS 계보줄에 "모션 기저 분해"·"anchor 압축" 패러다임 추가 + 항목 3줄, feed-forward 클러스터에 ATSplat 1줄, _sources_ 4건 등재.
- 압축: 각 1596/1835/2556/2174줄 → 노트 ~50줄(각 ≤200·직접인용 ≤3·cross-link 타영역 ≥1). 미처리 raw 0.

## [2026-08-10] ingest | E-D3DGS (가우시안별 임베딩 기반 변형)
- 멱등성 가드: `raw/ED3DGS.md`(1570줄, 22p) — log·sources 미등재 → 처음 ingest. 본문 §1~5 + References + **Appendix A·B 전체 통독**. [통과] / research(동적 GS 모션 표현 뿌리).
- **[[E-D3DGS]]**(연세대·ETRI, arXiv:2404.03613v5 2024-07-26): 변형장에서 **좌표를 제거**. 3DGS는 단일 좌표장이 아니라 가우시안 중심 장들의 혼합이므로 변형도 가우시안마다 정의되어야 한다는 진단 → $\mathcal{F}_\theta:(z_g\in\mathbb{R}^{32}, z_t\in\mathbb{R}^{256})\to(\Delta x,\Delta r,\Delta s,\Delta\sigma,\Delta Y)$. 시간 격자 $Z$를 **1/5 downsample**한 것을 coarse 디코더에 넣어 느린/빠른 모션 분해(Fig.7 색 시각화로 검증). 임베딩 KNN(k=20) 평활 정규화가 물리 기반 강체 정규화(Luiten)보다 우수(32.34 vs 32.08).
- **주장의 핵심은 반증 실험**: 디코더에 좌표 $x$를 *추가* 주입하면 29.70→29.60으로 **하락**. 좌표 제거가 단순화가 아니라 성능 요인. 또 [[4DGS]]에 최대해상도 2배 격자를 더해도 개선 미미함을 보여 병목이 해상도가 아닌 설계임을 논증.
- **성능**(§E 규칙대로 벤치마크·연도 한정): N3DV 31.31/0.945/0.037·74.5fps·35MB, Technicolor 33.24, HyperNeRF 25.43. 단 **전승 아님** — `cook_spinach`는 [[native4DGS]] 33.54 > 32.96, `sear_steak`는 [[4DGS]] 34.02 > 33.45. 우위는 빠른 모션 장면(flame_salmon 전 구간, Birthday 32.90 vs 28.03)에서 발생. **학습 시간은 [[4DGS]]의 50분 대비 1h52m로 열세**.
- **명명 충돌 정리(중요)**: 논문의 "4DGaussians"=[[4DGS]] / "4DGS"=[[native4DGS]] / "D3DGS"=[[Deformable3DGS]] / 본 노트 [[E-D3DGS]] — 넷 다 별개. index 동적GS 계보줄에 ⚠️ 경고 블록 신설.
- **부수 오류 정정**: `OR2-온라인동적GS`가 E-D3DGS를 `[[Deformable3DGS|E-D3DGS]]` 별칭으로 잘못 링크(2곳) → [[E-D3DGS]]로 수정. `4D-Scaffold-GS`의 평문 "E-D3DGS"도 링크화 + 해당 노트의 "변형 기반=느리고 화질↓" 요약이 E-D3DGS 실측과 어긋남을 단서로 명시(같은 저자군 Seoha Kim·Jeongmin Bae·Youngjung Uh 공저 사실 포함).
- 역링크 보강: [[4DGS]]·[[Deformable3DGS]] 각 노트에 "후속의 반박/대안 설계" 1줄씩 추가(§E 선·후행 상호 링크).
- index: 계보줄에 변형장 3번째 항목 추가 + 항목 1줄 + _sources_ 등재. 압축: 1570줄 → 노트 약 100줄(≤200·직접인용 0줄·cross-link 타영역 3개[[구면조화함수-SH]]·[[Radiance Field-Volume Rendering]]·[[SfM-COLMAP]]]). 미처리 raw 0.
- **[2026-08-11 보정]** 학회 확정: **ECCV 2024** (사용자 확인). raw 본문엔 LNCS 서식만 있고 학회명이 없어 ingest 시엔 미표기로 남겼던 항목 — [[E-D3DGS]]·[[2026-08-10-ED3DGS-논문]]·index 3곳 갱신. source-meta에 "raw 근거 아님(사용자 확인)" 구분 명시.

## [2026-08-11] lint | 전체(129노트 / research 48·concepts 19·courses 9·system 2)
- **정상**: 미처리 raw 0 · frontmatter 누락 0 · ≥200줄 본문 노트 0 · cross-link <3 노트 0 · index 미등재 노트 0.
- **모순 1건(상)**: **N3DV 평균 PSNR이 노트 간 비교 불가**인데 그렇게 보이지 않음. [[E-D3DGS]] 31.31은 flame_salmon을 **4구간 모두** 포함한 **9시퀀스 평균**(Tab.S2 재계산으로 확인). [[SpacetimeGS]] 32.05·[[4D-Scaffold-GS]] 32.03·[[4DGS]] 31.15는 **6장면**(flame_salmon 1구간) 기준. E-D3DGS를 같은 6장면으로 재계산하면 **32.04** — 즉 셋이 사실상 동률인데 현재 위키만 읽으면 E-D3DGS가 0.7dB 뒤진 것으로 오독된다. §E "범위 다르면 모순 아님 → 범위 명시로 해소" 사안.
- **운영 리스크 1건(상, 신규 유형)**: `raw/` 47개 중 **27개가 `file`상 비텍스트(data)** 로 판정 → 옵션 없는 `grep`이 **아무 것도 출력하지 않고 종료**(SpacetimeGS·VGGT·NeRF·Scaffold-GS 등 포함). Q0.6 동일성 확인과 /query의 raw 측 grep이 **조용한 false negative**를 낼 수 있음 — 2026-07-27 OmniX 오판과 같은 실패 모드. 대응: raw 대상 grep은 항상 `grep -a`.
- **고립 노트 4건(중, 전부 구조적)**: [[Hermes-Agent-활용-가이드북]] 0 · [[VGGT-백본-생태계]] 1(MOC) · [[raw-wiki-규칙]] 1(참조는 CLAUDE.md 경유) · [[블록체인]] 2(과목 허브). `sources/` 노트의 백링크 1은 설계상 정상이라 집계 제외.
- **데이터 갭(중)**: ① **HexPlane 10곳 + K-Planes 7곳** — 격자 기반 시공간 인코딩의 자체 페이지 부재. [[4DGS]]·[[Deformable3DGS]]·[[E-D3DGS]]·[[4D-Scaffold-GS]]가 모두 이걸 축으로 논쟁하는데 정작 앵커가 없음(신규 최상위). ② **HyperNeRF 9곳**(방법이자 벤치마크). ③ SpatialTracker 8곳(앵커 [[장거리-point-tracking]] 있음, 전용 페이지는 여전히 부재). ④ **ARAP 6곳**([[SC-GS]]·[[MoSca]] 등 — 기하 정규화 공통 도구). ⑤ L4GM 6 · CoTracker 6 · Dynamic3DG(Luiten) 5 · MegaSaM 5 · Depth Anything 3.
- **경미**: log.md:373 삼중괄호 오타(`[[[구면조화함수-SH]]`) — 2026-08-10 엔트리, 링크 1개 미해석. blog `- 리뷰` 링크 3건은 `blog/`에 실파일 존재해 정상(위키 밖 참조).
- **모호 로그**: 누적 2건(GMD·BeyondEntropy)으로 지난 lint 이후 증가 없음 — 패턴 판단엔 여전히 표본 부족.
- 진단만, 자동수정 X. 조치는 사용자 승인 후 별도.

## [2026-08-15] lint | 전체(129노트 — 08-11 이후 변동 없음)
- 08-11 lint 이후 새 raw·wiki 변경 0건. 기존 진단 상태 유지.
- **잔존**: 모순 1(N3DV PSNR 범위차) · 고립 4(구조적) · 데이터 갭 상위 5(HexPlane·K-Planes·HyperNeRF·SpatialTracker·ARAP) · log:373 삼중괄호 오타 · raw grep -a 운영 리스크.
- 진단만, 자동수정 X.

## [2026-08-15] fix | lint 권고 3건 조치
- **① N3DV PSNR 범위 명시**: [[E-D3DGS]] 결과 테이블에 "9시퀀스(flame_salmon 4구간 전체)" 명시 + 6장면 기준 재계산(~32.04) 행 추가. [[SpacetimeGS]]·[[4D-Scaffold-GS]]·[[4DGS]]는 6장면 기준이라 수정 불요.
- **② HexPlane/K-Planes 개념 페이지**: concepts/[[HexPlane-KPlanes]] 신규 생성(raw 없음, wiki 내 17+9회 언급 기반). index에 등재.
- **③ log:373 삼중괄호 오타**: `[[[구면조화함수-SH]]` → `[[구면조화함수-SH]]` 수정.

## [2026-08-22] ingest | LRM (단일 이미지 → triplane NeRF, LRM 계보 명명 원형)
- `raw/LRM.md` 1899줄(25p) 전체 통독 → [[LRM]] 신규 생성 + 출처 메타 [[2026-08-22-LRM-논문]].
- **구조적 갭 해소**: index의 "Feed-forward GS 복원 (LRM 계보)" 클러스터가 LRM을 계보 뿌리로 명시해 왔으나 정작 LRM 노트가 부재했음. [[GS-LRM]]·[[Long-LRM]]·[[LGM]]·[[BTimer]]가 이름을 따온 실물을 박제.
- 핵심: ① 스케일링 질문 설정(트랜스포머·거대데이터·단순손실을 3D로 이식) ② triplane $O(N^2)$·3072토큰이 스케일링을 먹히게 한 요인이라는 저자 해석(Point-E 4K·Shap-E 16K 대비) ③ 카메라는 cross-attention이 아닌 **adaLN modulation**으로 분리 주입 ④ ablation 최대 요인은 **카메라 정규화**(PSNR 15.3→19.0).
- **§E 우선권 표기**: "최초의 대규모 3D 복원 모델"은 `저자 주장` + 단일이미지→3D 범위·2023.11 기준으로 한정. GSO 우위는 **100객체·20참조뷰** 조건 명시.
- **미확정**: raw에 학회명 없음(ICLR 서식으로 보이나 명시 부재) → 노트·source-meta 양쪽에 미확정 표기. 사용자 확인 시 갱신.
- index: 계보줄에 명명 원형 추가 + 항목 1줄 + _sources_ 등재. 압축: 1899줄 → 노트 약 95줄(≤200 · 직접인용 0줄 · cross-link 타영역 6개 [[DINO]]·[[Transformer]]·[[ViT]]·[[Radiance Field-Volume Rendering]]·[[위치인코딩-positional-encoding]]·[[HexPlane-KPlanes]]·[[구면조화함수-SH]]).

## [2026-08-22] ingest | Any4D (통합 feed-forward 미터스케일 4D 복원)
- `raw/Any4D.md` 2144줄(14p) 전체 통독 → [[Any4D]] 신규 + 출처 메타 [[2026-08-22-Any4D-논문]].
- 핵심: ① **인수분해 출력**(egocentric ray·깊이 / allocentric 포즈·scene flow / 전역 metric scale)이 부분 감독 데이터 혼합을 가능케 한 설계 기여 ② 모션 파라미터화 ablation에서 **allocentric 직접 예측 > 모션 후 3D 점**(St4RTrack식은 경계·배경 붕괴) ③ 정적 점 지배 문제 → 동적 영역 10× 가중 ④ 4뷰 학습이 다중뷰 일반화 조건.
- **§E 우선권 표기**: "유일한 metric scale 4D"는 `저자 주장` + concurrent 대비·2025.12 기준. 트래킹 우위는 **저자가 재구성한 allocentric 벤치마크**(TAPVid-3D에서 ADT 제외 + Dynamic Replica·LSFOdyssey, 약 170시퀀스) 한정으로 명시. PStudio scene flow τ는 MapAnything·VGGT 조합에 밀린다는 사실도 함께 기록(전 지표 석권 아님).
- **[[OmniX]]와 territory 중첩** — 둘 다 dense 3D 모션 단일 forward. 파라미터화(궤적장 vs 첫뷰 기준 scene flow)와 벤치마크 구성이 달라 **범위 명시로 해소**(§E), 양쪽 상호 링크.
- **신규 데이터 갭**: **MapAnything**(Keetha et al., 3DV'26) — 본 논문의 초기화 체크포인트이자 아키텍처 원형인데 vault에 노트 없음. 저자군도 겹침.
- index: DUSt3R 계보줄 + 항목 1줄 + _sources_ 등재. 압축: 2144줄 → 노트 약 75줄(≤200 · 직접인용 0줄 · cross-link 타영역 4개 [[장거리-point-tracking]]·[[DINO]]·[[Transformer]]·[[ViT]]·[[SfM-COLMAP]]).

## [2026-08-22] ingest | Easi3R (학습 없이 DUSt3R attention 분해로 4D 복원)
- `raw/Easi3R.md` 2941줄(15p) 전체 통독 → [[Easi3R]] 신규 + 출처 메타 [[2026-08-22-Easi3R-논문]].
- 핵심: ① **attention 4분해**($A^{ref}_\mu$·$A^{ref}_\sigma$·$A^{src}_\mu$·$A^{src}_\sigma$)로 동적/카메라/텍스처없음을 분리, 역 attention 곱으로 동적만 추출 ② **입력이 아닌 attention을 마스킹**(검은 픽셀은 OOD) ③ **reference 디코더에만 재가중**(source는 정적 기준 필요) ④ 인코더 특징 k-means(k=64)+Otsu로 시간 일관성.
- **§E 우선권 표기**: DAVIS 분할 우위는 **"이미지만 입력하는 zero-shot" 범위** 한정으로 명시 — 지도학습 2D 분할(SegAnyMo 90.6·FlowSAM 87.1)에는 미달(Tab.10). 포즈·재구성 우위는 저자가 재구성한 **전체 시퀀스 40프레임 설정** 한정.
- **클러스터 횡단 연결(신규)**: "감독 없이 학습된 attention을 그대로 재활용한다"는 발상이 [[C3G]]·[[C4G]](feature lifting·역할 분담)·[[VGGT-Ω]](register의 모션 인지 표현)와 동형인데 **세 논문이 서로 인용하지 않음**. Easi3R 노트에 상호 링크로 연결.
- **미확인**: window size ablation에서 3이 5보다 우수한데 제출 설정은 5 — raw에 근거 없음(source-meta에 기록).
- index: DUSt3R 계보줄 + 항목 1줄 + _sources_ 등재. 압축: 2941줄 → 노트 약 70줄(≤200 · 직접인용 0줄 · cross-link 타영역 3개 [[Transformer]]·[[ViT]]·[[SfM-COLMAP]]·[[장거리-point-tracking]]).

## [2026-08-22] ingest | Geo4D (비디오 생성모델을 4D 기하 복원기로 전용)
- `raw/Geo4D.md` 2240줄(17p) 전체 통독 → [[Geo4D]] 신규 + 출처 메타 [[2026-08-22-Geo4D-논문]].
- 핵심: ① 3D 주석 대신 **비디오 확산모델(DynamiCrafter) prior**를 사전학습 소스로 교체 — 합성 5종만 학습하고 실사 zero-shot ② **point/disparity/ray map 3 modality**의 상보성(무한원점·dynamic range·장면 무관)을 학습 감독과 추론 융합 양쪽에서 분리 검증 ③ point map만 VAE 디코더 fine-tune + 불확실도 분기 ④ DUSt3R 쌍 정렬을 **그룹 단위**로 확장.
- **§E 우선권 표기**: 비디오 깊이 우위는 **MonST3R 프로토콜**(50~110프레임) 한정 명시. 카메라 포즈는 **회전만 우수, 평행이동은 MonST3R에 열세**(Sintel ATE 0.185 vs 0.108)임을 함께 기록 — "포즈 SOTA"로 뭉뚱그리지 않음. "생성모델로 동적 장면 카메라 추정한 최초"는 `저자 주장`+2025.04 기준.
- **[[Easi3R]]과 짝 관계**: 같은 전제(4D 데이터 부족)에 정반대 답(학습 없음 vs 타 도메인 사전학습 전용). Geo4D가 Easi3R를 인용 — 양쪽 노트 상호 링크.
- **raw 품질 이슈**: 수식 블록이 LaTeX 소스 파편(`\label{...}`)으로 깨져 추출됨. 식 번호·문맥으로 복원해 정제(source-meta에 기록).
- **신규 데이터 갭**: GeometryCrafter(전용 point map VAE, 이중 인코더-디코더) — Geo4D가 스스로 병목이라 밝힌 지점을 다룬 동시기 연구인데 vault에 노트 없음.
- index: DUSt3R 계보줄 + 항목 1줄 + _sources_ 등재. 압축: 2240줄 → 노트 약 70줄(≤200 · 직접인용 0줄 · cross-link 타영역 5개 [[flow-matching-생성prior]]·[[위치인코딩-positional-encoding]]·[[Transformer]]·[[Radiance Field-Volume Rendering]]·[[SfM-COLMAP]]).

## [2026-08-22] ingest | CUT3R (지속 상태 기반 온라인 연속 3D 인지)
- `raw/CUT3R.md` 2681줄(17p) 전체 통독 → [[CUT3R]] 신규 + 출처 메타 [[2026-08-22-CUT3R-논문]].
- 핵심: ① DUSt3R 쌍 정식화 + 오프라인 GA를 **지속 상태 토큰(768×768)의 update/readout**으로 대체 ② $X^{self}$·$X^{world}$·$P$ **중복 출력**으로 부분 주석 데이터셋(포즈만/단일뷰만)까지 학습 투입 ③ **raymap 질의**로 미관측 구조 추론(상태는 미갱신, MAE 유비) ④ revisiting 실험으로 상태 누적 효과 직접 검증.
- **§E 우선권 표기**: 대부분의 우위가 **"온라인 방법 중"** 범위 한정 — 최적화 기반(MonST3R-GA ATE 0.111)과는 격차 존재를 저자가 명시. Sintel 단일프레임 깊이는 DUSt3R보다 열세(0.428 vs 0.424)임도 기록. "metric 스케일 미관측 구조 추론 최초"는 `저자 주장`+2025.01 기준.
- **계보 발견**: CUT3R의 Head_world modulation이 **[[LRM]]의 카메라 adaLN 차용**(부록 B 명시). LRM 노트에 역링크 추가 — triplane LRM의 설계가 pointmap 계열로 건너온 경로가 확인됨.
- index: DUSt3R 계보줄 + 항목 1줄 + _sources_ 등재. 압축: 2681줄 → 노트 약 75줄(≤200 · 직접인용 0줄 · cross-link 타영역 4개 [[Transformer]]·[[ViT]]·[[위치인코딩-positional-encoding]]·[[SfM-COLMAP]]·[[DINO]]).

## [2026-08-22] ingest | StreamVGGT (인과 어텐션 + KV 캐시로 VGGT 스트리밍화)
- `raw/StreamVGGT.md` 2248줄(18p) 전체 통독 → [[StreamVGGT]] 신규 + 출처 메타 [[2026-08-22-StreamVGGT-논문]].
- 핵심: ① 디코더 정보통합 **3분류**(pairwise/memory-augmented/global) 프레임에 **temporal causal**을 네 번째로 추가 ② 메모리 모듈을 설계하지 않고 **과거 K·V 캐시 자체를 암묵 메모리로** — CUT3R의 명시적 상태와 정면 대비 ③ 캐시가 **근사 아닌 등가**(4.7s→0.07s, 정확도 동일) ④ **VGGT 교사 지식 증류**가 causal 학습의 가능 조건(Acc 0.202→0.129).
- **§E 우선권 표기**: 우위는 **스트리밍 방법 중** 한정. 열세 항목도 병기 — 7-Scenes Acc는 CUT3R에 근소 열세, **KITTI 비디오 깊이는 뚜렷한 약점**(0.173 vs 0.118), Sintel 포즈도 근소 열세. 교사 VGGT 대비 "약간의 손실"은 저자 명시.
- **CUT3R와 trade-off 명시**: StreamVGGT 비용은 프레임 수에 비례 상승(63→216ms), CUT3R는 고정 상태라 평평(~102ms) → **긴 시퀀스에서 유불리 역전**. 양쪽 노트에 상호 기록(§E 범위 명시로 해소).
- **미확정**: 학회 — raw에 "Preprint. Under review"만 표기(v2가 2026.03).
- **데이터 갭 추가**: Spann3R · Point3R · STream3R · Fast3R — 스트리밍 클러스터의 주요 비교군인데 vault 노트 없음.
- index: DUSt3R 계보줄 + 항목 1줄 + _sources_ 등재. 압축: 2248줄 → 노트 약 65줄(≤200 · 직접인용 0줄 · cross-link 타영역 4개 [[Transformer]]·[[ViT]]·[[DINO]]·[[SfM-COLMAP]]·[[Radiance Field-Volume Rendering]]).

## [2026-08-22] ingest | InfiniteVGGT (rolling memory — 유계 KV 캐시로 무한 스트림)
- `raw/InfiniteVGGT.md` 1763줄(10p) 전체 통독 → [[InfiniteVGGT]] 신규 + 출처 메타 [[2026-08-22-InfiniteVGGT-논문]].
- 핵심: ① **역설의 정식화** — FlashAttention은 attention 행렬을 만들지 않아 빠른데, 전통 pruning은 그 행렬을 봐야 한다 ② **key 코사인 유사도**를 query 무관 중요도 대리지표로(커널 호환 + attention 기반보다 정확도·속도·메모리 전부 우세) ③ **첫 프레임 anchor 불가침**(VGGT의 정준 좌표계) ④ 얕은 층 다양성이 높다는 관찰 기반 층별 softmax 예산 ⑤ **Long3D**(약 2,000~10,000프레임 연속 5시퀀스, LiDAR GT) 신설.
- **§E 우선권 표기**: 우위는 **장기 시퀀스(300프레임+)** 한정 — 저자가 짧은 시퀀스(50~100)에선 baseline과 차이 미미하다고 §6에서 직접 명시. **Long3D의 Comp. 평균은 baseline에 열세**임도 저자 인정, 노트에 기록. "10,000프레임 연속 평가를 가능케 한 최초 벤치마크"는 `저자 주장`+2026.01 기준.
- **[[StreamVGGT]]와 문제-해답 쌍**: StreamVGGT가 한계로 밝힌 캐시 누적을 본 논문이 학습 없이 해소. 대책의 단위가 다름(프레임 vs 토큰) — 양쪽 상호 링크.
- **raw 품질 이슈**: 결과 표 행·열이 뒤섞여 추출됨. 문맥 대조로 복원했고 **카메라 포즈 표는 복원 불가라 노트에서 제외**(source-meta 기록). 또한 기여 항목의 "unbounded memory architecture"는 저자 오타로 판단(논지는 bounded).
- **데이터 갭 추가**: **TTT3R**(Chen et al. 2025, CUT3R + test-time training) — 장기 실험의 주 비교군인데 노트 없음. ⚠️ 저자군이 [[Easi3R]]과 동일. 그 외 Point3R·Stream3R·WinT3R·VGGT-Long·FastVGGT·Fast3R·Spann3R.
- index: DUSt3R 계보줄 + 항목 1줄 + _sources_ 등재. 압축: 1763줄 → 노트 약 65줄(≤200 · 직접인용 1줄 · cross-link 타영역 4개 [[Transformer]]·[[DINO]]·[[정보이론-분포거리]]·[[SfM-COLMAP]]).

## [2026-08-22] ingest | IGGT (기하 + 인스턴스 의미 통합 표현)
- `raw/IGGT.md` 1648줄(18p) 전체 통독 → [[IGGT]] 신규 + 출처 메타 [[2026-08-22-IGGT-논문]].
- 핵심: ① **접점을 언어 → 인스턴스로 이동** — VLM 정렬의 3결함(고주파 기하 뭉갬·성능 상한·동일 범주 개체 구분 불가)을 우회 ② **Cross-Modal Fusion Block**(인스턴스=Q, 기하=K·V, window cross-attention)이 없으면 instance head 수렴 실패 ③ 3D 일관 pull/push 대조 손실로 2D 입력만으로 3D 일관 클러스터링 ④ **InsScene-15K** 구축(투영 GT의 ID 정확성 + SAM2의 모양 정확성을 정합·병합).
- **§E 우선권 표기**: 평가는 **ScanNet·ScanNet++ 각 10장면·8~10장** 소규모 프로토콜 + 저자 수동 추적 GT임을 명시. **복원 정확도 이득은 미미**(ScanNet Abs Rel 1.90으로 VGGT 1.84에 근소 열세)이므로 "의미-기하 상호 강화"는 저자 해석으로만 기록. "복원·이해·추적을 동시에 하는 유일한 방법"은 `저자 주장`+Tab.1 비교군 범위·2025.10 기준.
- **VGGT 생태계 MOC 갱신**: [[VGGT-백본-생태계]]에 ②스트리밍(StreamVGGT·InfiniteVGGT·Any4D) 항목 추가 + **④ 의미·장면 이해** 분기 신설(IGGT).
- **미확정**: 학회 — raw에 "Under review as a conference paper"만 표기.
- index: DUSt3R 계보줄 + 항목 1줄 + _sources_ 등재. 압축: 1648줄 → 노트 약 60줄(≤200 · 직접인용 0줄 · cross-link 타영역 5개 [[정보이론-분포거리]]·[[DINO]]·[[Transformer]]·[[ViT]]·[[SfM-COLMAP]]·[[3D-Gaussian-Splatting]]).

## [2026-08-22] ingest | DGGT (unposed 주행 영상 → feed-forward 4D 재구성)
- `raw/DGGT.md` 1976줄(15p) 전체 통독 → [[DGGT]] 신규 + 출처 메타 [[2026-08-22-DGGT-논문]].
- 핵심: ① **포즈를 입력이 아니라 출력으로** 재정식화 → 임의 뷰 수 + 데이터셋 과적합 회피 ② **lifespan**($e^{-(t'-t)^2/2\sigma}$)이 ablation 최대 요인이나 용도는 **정적 영역의 외형 변화** ③ $F_{attn}$은 의미 위주라 **원본 DINO 특징 융합** 필요(비교군 VGGT++ 부진의 원인으로 지목) ④ 정적은 전 프레임 누적·동적은 현재만 ⑤ 모션을 속도가 아닌 **전체 3D 궤적**으로.
- **§E 우선권 표기**: Waymo 우위는 **STORM 프로토콜**(3뷰·프레임 0/5/10/15 입력→0~19 예측·202장면) 한정, 일부 baseline은 STORM 재현치 인용임을 명시. 속도는 GS-LRM 0.02s·LGM 0.06s가 앞서므로 "정확도·속도 동시 1위"가 아니라 **동적+pose-free 조건 최고**로 한정. 확산 정련의 수치 이득이 미미함(27.32→27.41)도 저자 인정과 함께 기록.
- **VGGT Gaussianize 계열에 대한 실증적 경고**로 읽히는 지점 기록: attention 특징만으론 RGB 디테일 부족 → [[MoVieS]]·[[C3G]]·[[NeoVerse]] 계열과 대조 링크.
- **데이터 갭 추가**: **STORM**(ICLR'25) — 본 논문의 주 대조군이자 feed-forward 동적 주행의 선행작인데 노트 없음. 그 외 DepthSplat·Flash3D·EmerNeRF·PVG.
- **미인용 관계 발견**: DGGT의 lifespan · [[4DGT]]의 life-span · [[4D-Scaffold-GS]]의 일반화 가우시안 시간 불투명도가 **같은 함수족의 변형**인데 서로 인용하지 않음(source-meta에 후속 질문으로 기록).
- index: feed-forward GS 계보줄 + 항목 1줄 + _sources_ 등재. 압축: 1976줄 → 노트 약 60줄(≤200 · 직접인용 0줄 · cross-link 타영역 5개 [[3D-Gaussian-Splatting]]·[[flow-matching-생성prior]]·[[Transformer]]·[[ViT]]·[[장거리-point-tracking]]·[[SfM-COLMAP]]).

## [2026-08-22] ingest | OmniVGGT (임의 개수 보조 기하 모달리티를 받는 공간 파운데이션 모델)
- `raw/OmniVGGT.md` 3453줄(20p) 전체 통독 → [[OmniVGGT]] 신규 + 출처 메타 [[2026-08-22-OmniVGGT-논문]].
- 핵심: ① **GeoAdapter의 비대칭 주입** — 카메라는 전역 속성이라 zero-conv로 점진 주입해야 표현 공간이 안 깨지고, 깊이는 zero-conv를 붙이면 **모델이 노이즈로 해석**해 오히려 손해(Tab.7) ② **확률적 멀티모달 융합**이 정규화로 작동해 **RGB-only에서도 VGGT 상회** ③ 깊이 주입이 **포즈까지 개선**(AUC +6.33) — 단 카메라 주입은 깊이를 거의 못 올리는 역방향 비대칭 존재 ④ 추가 26.8M·~0.2s(Pow3R >7s 대비 30×).
- **§E 우선권 표기**: "임의 개수 보조 입력을 받는 최초"는 `저자 주장`(Pow3R의 쌍·최대 2개 대비, 2025.11 기준). 열세 항목 병기 — **7-Scenes RGB-only는 VGGT에 열세**(0.104 vs 0.087, 보조 투입 시 역전), **다중뷰 깊이는 VGGT와 동률**이고 (K+RT)만으로는 개선 0, **VLA zero-shot rgb-d는 baseline과 사실상 동률**(3.96 vs 3.97).
- **VGGT 생태계 MOC 갱신**: [[VGGT-백본-생태계]]에 **④ 입력 모달리티 확장** 분기 신설(OmniVGGT), 기존 의미 분기는 ⑤로 이동. 이로써 VGGT 후속의 확장 축이 **모델 크기([[VGGT-Ω]]) · 입력 모달리티(OmniVGGT) · 시퀀스 길이([[StreamVGGT]]·[[InfiniteVGGT]]) · 출력 의미([[IGGT]])** 넷으로 정리됨.
- **데이터 갭 추가**: **Pow3R** — 유일한 선행 멀티모달 연구이자 주 비교군인데 노트 없음. 그 외 Fast3R·Spann3R·SLAM3R·FLARE·MV-DUSt3R.
- **주의 기록**: 공동1저자 Hao Li(NTU)는 [[IGGT]] 1저자 Hao Li(NWPU)와 동명이인. 단 Ziwei Liu·Yushi Lan이 양쪽 공저(source-meta에 기록).
- index: DUSt3R 계보줄 + 항목 1줄 + _sources_ 등재. 압축: 3453줄 → 노트 약 65줄(≤200 · 직접인용 0줄 · cross-link 타영역 4개 [[Transformer]]·[[ViT]]·[[DINO]]·[[위치인코딩-positional-encoding]]·[[SfM-COLMAP]]).

## [2026-08-22] ingest 배치 완료 | 미처리 raw 10건 일괄 소진
- 대상: LRM · Any4D · Easi3R · Geo4D · CUT3R · StreamVGGT · InfiniteVGGT · IGGT · DGGT · OmniVGGT (합계 **21,058줄 / 155p** 전체 통독).
- 결과: **research 노트 10개 + source-meta 10개 신규**, index 10항목·계보줄 갱신, [[VGGT-백본-생태계]] MOC에 분기 2개 신설. **미처리 raw 0**.
- 판정: 10건 **전부 [통과]**. 반려·참조·모호 0건.
- **구조적 갭 해소**: index가 "LRM 계보"라 부르면서도 정작 없던 [[LRM]] 노트 신설. [[CUT3R]]이 LRM의 카메라 adaLN을 차용한 사실(부록 B 명시)이 확인돼 계보가 실제로 이어짐.
- **신규 클러스터 축**: VGGT 후속이 **모델 크기 / 입력 모달리티 / 시퀀스 길이 / 출력 의미** 네 방향으로 갈린다는 구조가 드러남.
- **횡단 관찰(미인용 관계)**: ① "감독 없이 학습된 attention을 재활용" — [[Easi3R]]·[[C3G]]·[[C4G]]·[[VGGT-Ω]]가 서로 인용 없이 같은 현상을 다룸 ② 시간 감쇠 불투명도 — [[DGGT]] lifespan·[[4DGT]] life-span·[[4D-Scaffold-GS]] 일반화 가우시안이 같은 함수족 ③ "한정 용량을 어디에 줄 것인가" — 배분([[C3G]]·[[ATSplat]]·[[4D-Scaffold-GS]]) vs 회수([[InfiniteVGGT]]).
- **신규 데이터 갭(노트 부재, 다수 노트가 비교군으로 인용)**: MapAnything · STORM · Pow3R · TTT3R · Spann3R · Point3R · Stream3R · Fast3R · WinT3R · VGGT-Long · FastVGGT · GeometryCrafter · DAS3R.
- **raw 품질 이슈 2건**: `Geo4D.md` 수식 LaTeX 파편화 · `InfiniteVGGT.md` 표 행·열 혼재(카메라 포즈 표 복원 불가로 노트 제외).

## [2026-09-07] ingest | LatentRFM (VGGT 잠재공간 위의 리만 flow matching 3D 생성)
- `raw/LatentRFM.md` 2484줄(25p) 전체 통독 → [[LatentRFM]] 신규 + 출처 메타 [[2026-09-07-LatentRFM-논문]]. **미처리 raw 0건**(2026-08-22 배치 이후 유입된 유일한 신규 raw).
- 핵심: ① **LayerNorm이 다양체를 만든다** — VGGT DPT 헤드 앞 층별 LayerNorm = 평균 제거(zero-mean 초평면 투영) + 노름 $\sqrt C$ 고정 = 초구 투영. 잠재는 네 zero-mean 초구의 **곱다양체**이고 이는 가설이 아니라 아키텍처가 강제한 명시적 구조 ② 그래서 유클리드 flow matching은 초구 **내부 저밀도 영역**을 관통해 mode collapse(ablation: LPIPS +44%·RGB FID +29%) ③ 조건부 **리만 FM**으로 해결 — unposed 컨텍스트 임의 개수·순서 무관, 목표 포즈 1개, 인코더·DPT **동결**, RGB 헤드만 별도 학습 ④ **하류 표현에 커밋하지 않음**(가우시안·메시·비디오 VAE 잠재로 내리지 않음) ⑤ 리만화하면 x-예측/v-예측 격차가 0.045→0.003으로 사라짐 — "기하가 파라미터화를 지배".
- **§E 우선권 표기**: 저자가 "최초"를 주장하지 않고 *"실행 가능한 패러다임 확립"* 이라 표현 → 우선권 충돌 없음. 다만 **비교군이 DepthSplat·Gen3R 둘뿐**이고 평가가 ScanNet++·RE10K 각 50장면·ETH3D 13장면 한정임을 명시. **열세 병기**: RE10K two-sided RGB는 DepthSplat에 크게 뒤짐(PSNR 17.53 vs 24.61) — 중첩이 높은 전방 이동 구간에선 명시적 GS가 강하다는 점을 노트·source-meta 양쪽에 기록. 가장 강한 수치는 OOD(ETH3D Chamfer 46.37 vs Gen3R 177.7).
- **VGGT 생태계 MOC 갱신**: [[VGGT-백본-생태계]]에 **⑥ 잠재공간 생성** 분기 신설. 이로써 VGGT 후속의 확장 축이 **모델 크기([[VGGT-Ω]]) · 입력 모달리티([[OmniVGGT]]) · 시퀀스 길이([[StreamVGGT]]·[[InfiniteVGGT]]) · 출력 의미([[IGGT]]) · 출력 표현(③ Gaussianize) · 잠재공간 자체(⑥)** 여섯으로 정리됨.
- **개념 노트 확장**: [[flow-matching-생성prior]]에 **§리만 확장(RFM)** 절 신설(측지선 보간·리만 Euler·평행이동 구현·예측 타깃 무차별화). 원래 단백질·분자·포즈 생성 도구이던 RFM이 3D Vision에 들어온 첫 경로로 기록. [[VGGT]] 노트에도 "잠재공간의 성질" 역링크 1줄.
- **데이터 갭 추가**: **Gen3R**(arXiv 2601.04090, 가장 가까운 동시기작·VGGT 토큰을 유클리드로 취급) · **DepthSplat**(주 비교군) · **VGGT-World**(VGGT 토큰 world model — 같은 공간에서 속도예측 FM 불안정을 **독립 보고**) · **GLD**(Depth Anything 3·VGGT 특징 → 다중뷰 확산 잠재) · **RAE**(Representation Autoencoders) · latentSplat · ReconFusion · CAT3D.
- **횡단 관찰**: "동결 파운데이션 특징을 어떻게 건드리나"의 네 번째 답 — [[OmniVGGT]] zero-conv 점진 주입 · [[C3G]] value projection만 학습 · [[DGGT]] 원본 DINO 특징 융합 · 본 논문 **특징 공간의 기하를 존중한 생성**. 또한 초구 구조는 post-LayerNorm 트랜스포머 특징 일반의 성질이라 [[VGGT-Ω]]·[[StreamVGGT]] 잠재에도 성립하는지가 열린 질문(source-meta 기록).
- **평가 프로토콜 자체를 기여로 기록**: 방법별 FOV·해상도를 **어느 방법도 업샘플되지 않는** 공통 격자로 통일 + GT 기하로만 정의돼 방법 간 동일한 VISIBLE/GENERATED 마스크 + **생성영역 한정 FID**. 다른 NVS 노트 비교 시 재사용 가능한 기준.
- **raw 품질 이슈**: 수식이 LaTeX 소스 파편(`\ label {eq:...}` 공백 삽입)으로 추출돼 본문과 뒤섞임 — 식 번호·문맥으로 복원, 신뢰도 높은 식만 노트에 실음. 부록 A.9~A.15 **최적 커플링 RFM**은 채택 근거가 본문에 없어 노트에서 제외(source-meta에 후속 질문으로 기록).
- index: DUSt3R 계보줄에 "잠재공간 생성" 추가 + 항목 1줄 + _sources_ 등재. 압축: 2484줄 → 노트 56줄(≤200 · 직접인용 1줄 · cross-link 타영역 5개 [[flow-matching-생성prior]]·[[Drifting-Model-원스텝생성]]·[[Transformer]]·[[ViT]]·[[위치인코딩-positional-encoding]]).

## [2026-09-07] lint | 전체(152노트 — research 59·sources 59·concepts 20·courses 10·system 2·index/log 2)
- **정상**: 미처리 raw **0** · frontmatter 누락 **0** · ≥200줄 본문 노트 **0** · 본문 노트 cross-link <3 **0** · 신규 모순 **0**(2026-08-15 N3DV 건 조치 후 재발 없음).
- **index 미등재 1건(상)**: [[Script]] (`wiki/courses/블록체인/Script.md`, created 2026-06-13) — 3개월간 index 카탈로그에서 누락. 2026-08-11 lint가 "index 미등재 0"으로 보고했으므로 **당시 점검이 courses 하위 디렉터리를 놓쳤을 가능성**. 점검 스크립트가 `wiki/**/*.md` 전체를 도는지 재확인 필요.
- **갭 해소 미완 1건(상)**: 2026-08-15에 만든 [[HexPlane-KPlanes]]를 **정작 필요로 하던 노트 8개가 평문 "HexPlane"으로만 언급**하고 링크하지 않음([[4DGS]]·[[Deformable3DGS]]·[[E-D3DGS]]·[[native4DGS]]·[[SC-GS]]·[[Ex4DGS]]·[[3D-4DGS]]·[[LRM]]). 현재 이 개념 노트의 실질 백링크는 index + [[LRM]] 2개뿐 — **앵커를 만들었으나 연결하지 않아 고립 노트가 됨**. 개념 노트 신설 시 "역링크 심기"를 같은 작업 단위로 묶어야 한다는 교훈.
- **§E 우선권 표기 위반 2건(중)**: ① [[C4G]] "최초의 feed-forward feature-lifting" — `저자 주장` 표기·기준연월 없음 ② [[CroCo]] "MIM을 3D vision용으로 재설계한 최초 시도" — 동일. 경미: [[Hamba]] "attention 기반 SOTA"(=[[HaMeR]] 지칭)가 벤치마크·연도 없이 단독 사용.
- **고립 노트 2건(중)**: [[Hermes-Agent-활용-가이드북]] 1(index만) · [[HexPlane-KPlanes]] 2(위 항목). 지난 lint의 [[VGGT-백본-생태계]]·[[raw-wiki-규칙]]·[[블록체인]]은 이후 유입된 링크로 해소. `sources/` 노트 백링크 1은 설계상 정상이라 집계 제외.
- **데이터 갭(중, wiki 내 언급 노트 수 기준)**: SpatialTracker 10 · HyperNeRF 9 · MegaSaM 7 · CoTracker 7 · L4GM 6 · ARAP 6 · Spann3R 5 · Dynamic3DG(Luiten) 5. **신규 유입(LatentRFM ingest발)**: DepthSplat 4 · Gen3R 3 · VGGT-World 3 · latentSplat 2 · ReconFusion 1 · CAT3D 1. 상위 4건은 3회 연속 lint에서 미해소.
- **영역 불균형(중, 신규 관찰)**: created 분포가 2026-06 87 · 07 30 · 08 32 · **09 2**. courses는 **2026-06-13 이후 신규 0**(10노트 고정), 도메인 확장으로 편입한 LLM/RL도 [[BeyondEntropy-ICT]] 1건에서 정체. 사실상 research(3D Vision) 단일 영역 vault로 수렴 중 — CLAUDE.md §1이 선언한 "학업·연구 통합"과 실태의 괴리.
- **압축 룰 경계**: `log.md` 501줄. 노트 상한(≤200줄) 대상은 아니나 grep 파싱 비용이 늘어 연도·분기 분할을 검토할 시점.
- **모호 로그**: 누적 2건(GMD·BeyondEntropy)으로 증가 없음. 최근 26건 ingest가 전부 [통과] — 진입 트리의 [모호]/[반려] 분기가 실질적으로 미사용 상태.
- **운영 리스크(기존 유지)**: `raw/` 다수가 `file`상 비텍스트로 판정돼 옵션 없는 grep이 조용한 false negative를 낼 수 있음 → raw 대상 grep은 항상 `grep -a`.
- 진단만, 자동수정 X. 조치는 사용자 승인 후 별도.

## [2026-09-07] fix | lint 권고 조치 (상·중 5건)
- **① [[HexPlane-KPlanes]] 역링크 심기(상)**: 평문 "HexPlane/K-Planes"만 쓰던 7개 노트에 별칭 링크 삽입 — [[4DGS]](선행/대조) · [[Deformable3DGS]](§왜 grid/plane을 안 쓰나) · [[E-D3DGS]](변형장 3파 대조) · [[native4DGS]](① 암시적 6D plenoptic) · [[Ex4DGS]](기반) · [[3D-4DGS]](기반) · [[SC-GS]](계보). 백링크 **2 → 9**로 고립 해소. 원문 서술은 건드리지 않고 링크만 부착(별칭 사용).
- **② [[Script]] index 등재(상)**: courses/블록체인 항목에 1줄 추가(스택 기반·비튜링완전, scriptPubKey/scriptSig, P2PKH·P2SH·멀티시그). **index 미등재 0** 회복. 재발 방지: 점검 스크립트는 `os.walk('wiki')`로 **하위 디렉터리까지** 도는 형태여야 한다(과거 lint가 courses 하위를 놓친 것으로 추정).
- **③ §E 우선권 표기(중)**: [[C4G]] "최초의 feed-forward feature-lifting" → `저자 주장` + 범위(per-scene 최적화 없이 임의 2D VFM feature를 4D field로) + **2026.05 기준** 한정 / [[CroCo]] "MIM 3D vision 재설계 최초 시도" → `저자 주장` + 범위(cross-view completion 사전학습) + **2022.10 기준** 한정.
- **④ SOTA 단독 사용(경미)**: [[Hamba]]의 "[[HaMeR]](attention 기반 SOTA)" → 벤치마크·연도 명시로 교체(FreiHAND PA-MPVPE 5.7 · HO3Dv2/v3 리더보드 2024 기준, Hamba가 5.5/7.5/6.9로 갱신) — §E "SOTA 단독 사용 금지" 준수.
- **미조치(사용자 판단 필요)**: ⓐ **영역 불균형** — courses 2026-06-13 이후 신규 0, LLM/RL 1건 정체. vault 정체성(CLAUDE.md §1) 조정 여부는 사용자 결정 사항이라 손대지 않음 ⓑ **데이터 갭** — SpatialTracker·HyperNeRF·MegaSaM·CoTracker 등은 raw 수집이 선행돼야 하며 `raw/` 밖 자료를 끌어오는 건 §A Q0 위반 ⓒ **log.md 분할** — 현재 `## [날짜] 종류` grep 파싱에 의존하는 커맨드가 있어 분할은 파싱 규약 변경을 동반, 별도 결정 사항으로 보류.
- 검증: index 미등재 0 · 깨진 위키링크 0(log 내 과거 오타 인용 문자열 제외) · frontmatter 누락 0 · ≥200줄 본문 노트 0.
