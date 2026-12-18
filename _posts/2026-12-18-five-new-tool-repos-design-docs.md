---
title: "2026-12-18 새 도구 5개 저장소 생성·설계 문서 반영"
layout: post
date: 2026-12-18 15:03:55 +0900
---

**한 줄 요약:** 시트에 없던 도구 5개(PRJ-0468~0472)를 추가하고, 저장소를 만들어 설계·분석 문서를 넣었습니다. 저장소를 만드는 배치도 고쳤습니다.

| 번호 | 저장소 | 내용 | 커밋 |
|---|---|---|---|
| PRJ-0468 | [list-reconcile-tool](https://github.com/jeong-jihyun/list-reconcile-tool) | 두 목록 비교(대사) 도구 | 1435da8 |
| PRJ-0469 | [si-effort-wbs-estimator](https://github.com/jeong-jihyun/si-effort-wbs-estimator) | SI 공수(M/M)·WBS 일정 산정기 | 9f26f37 |
| PRJ-0470 | [stock-average-price-calculator](https://github.com/jeong-jihyun/stock-average-price-calculator) | 주식 평단가·추가 매수 계산기 | 00daa05 |
| PRJ-0471 | [cron-regex-explainer](https://github.com/jeong-jihyun/cron-regex-explainer) | 크론·정규식 한글 해설기 | 98620e6 |
| PRJ-0472 | [weekly-report-organizer](https://github.com/jeong-jihyun/weekly-report-organizer) | 주간보고 정리 도구 | c22a4dd |

각 저장소 `docs/`: 요구사항 분석서 · 기능정의서 · UI 설계서 · API·모듈 설계서 · 디자인 시스템(docx 5개), 모바일 프로토타입(html), design.md. 이미지는 넣지 않았습니다.

### 배치 수정 (sheet-repo-sync-batch, d7c5c85)
| 문제 | 고친 것 |
|---|---|
| 12월 4일부터 매일 실패, 시트 열 구성이 바뀌어 열 번호가 어긋남 | 열 번호를 현재 시트(A~P)에 맞춤 |
| 그대로 돌리면 기존 저장소 설명이 바뀔 위험 | 옛 기록은 저장소를 건드리지 않고 기준만 새로 잡음 |
| 실패 이유가 안 보임 | 실패 이유를 Actions 화면 주석으로 남김 |
| 특정 행만 실행 불가 | run-now 파일에 ONLY_PRJ= 로 행 지정 |
