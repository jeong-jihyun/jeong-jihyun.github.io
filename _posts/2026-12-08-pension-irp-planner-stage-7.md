---
title: "2026-12-08 연금플랜(PRJ-0068) 웹앱 7단계 — 저장·내보내기"
layout: post
date: 2026-12-08 07:46:43 +0900
---

**한 줄 요약:** 계산안을 이 기기에 저장·불러오기하고 CSV·PDF·백업 파일로 내보낼 수 있게 했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [pension-irp-contribution-planner](https://github.com/jeong-jihyun/pension-irp-contribution-planner/tree/main/web/app/me) | 계산안 저장·불러오기·이름 변경·삭제(최대 30개), CSV·PDF(인쇄)·백업 JSON, 데이터 전체 삭제, 개인정보·면책 | eb39204 |

- 확인: https://pension-irp-planner.vercel.app/me
- 확인한 것: 저장→불러오기 결과 복원, CSV 내용, 전체 삭제 후 백업 복원, 인쇄 창 호출, 320·890px 가로 스크롤 없음
- 미확인: 폰 기종별 파일 저장 위치·PDF 저장
