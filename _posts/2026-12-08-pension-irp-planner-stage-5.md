---
title: "2026-12-08 연금플랜(PRJ-0068) 웹앱 5단계 — 시뮬레이션"
layout: post
date: 2026-12-08 07:15:24 +0900
---

**한 줄 요약:** 수익률 가정별(보수/기준/낙관) 필요 월 적립액 비교, 가정 조절 막대, 나이별 예상 잔액 그래프를 추가했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [pension-irp-contribution-planner](https://github.com/jeong-jihyun/pension-irp-contribution-planner/tree/main/web/app/simulation) | 시나리오 카드 3개, 수익률·물가·은퇴 나이·월 납입 막대 즉시 재계산, SVG 그래프+표, 이 가정으로 저장 | f7dd669 |

- 확인: https://pension-irp-planner.vercel.app/simulation
- 확인한 것: 65세 은퇴 시나리오 값이 파이썬과 같음, 그래프 끝점 = 예상 자금(시험 230개 통과), 320~1280px 가로 스크롤 없음
- 미확인: 실제 폰에서 막대 조작감
