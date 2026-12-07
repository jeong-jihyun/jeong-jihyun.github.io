---
title: "2026-12-08 연금플랜(PRJ-0068) 웹앱 6단계 — 세액공제 상세"
layout: post
date: 2026-12-08 07:35:07 +0900
---

**한 줄 요약:** 지금 넣는 금액 기준의 예상 세액공제, 한도 사용 막대, 한도 초과·남은 한도 안내를 추가했습니다(한도·공제율은 예시 설정값).

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [pension-irp-contribution-planner](https://github.com/jeong-jihyun/pension-irp-contribution-planner/tree/main/web/app/tax) | 세액공제 화면, 연금저축 600만·합산 900만 한도 적용, DC 개인 추가납입 입력, 설정 버전 표시 | f98ccbd |

- 확인: https://pension-irp-planner.vercel.app/tax
- 확인한 것: 한도 초과 사례(공제 대상 840만, 1,108,800원) 계산, 시험 233개 통과, 320~1280px 가로 스크롤 없음
- 미확인: 현행 세법과의 일치(설정값은 예시), 개인별 결정세액 반영
