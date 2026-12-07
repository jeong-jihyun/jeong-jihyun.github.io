---
title: "2026-12-08 연금플랜(PRJ-0068) 웹앱 1단계 — 골격·디자인·5탭"
layout: post
date: 2026-12-08 06:26:41 +0900
---

**한 줄 요약:** 연금저축·IRP 적립 설계 도구를 반응형 웹앱으로 만드는 8단계 작업 중 1단계(화면 골격)를 반영했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [pension-irp-contribution-planner](https://github.com/jeong-jihyun/pension-irp-contribution-planner/tree/main/web) | `web/` Next.js 골격, 디자인 시스템 v1.0 색·간격 토큰 | 5f07463 |
| 〃 | 상단 녹색→남색 그라데이션·웨이브, 불규칙한 원 장식 | 130eef0 |
| 〃 | 폴드·태블릿(600~899px) 배치, 헤더 화면 끝까지 채움 | ba6a96f |

- 확인 링크: https://pension-irp-planner.vercel.app
- 화면: 폰은 하단 5탭, PC는 왼쪽 메뉴 (홈·설계·시뮬레이션·세액공제·내 정보)
- 확인: 320·600·890·1280px 폭에서 가로 스크롤 없음
- 미확인: 실제 폰의 하단 홈바 겹침, 폴드 접기·펴기 전환

다음 단계: 파이썬 계산 엔진을 웹으로 옮기고 결과 일치 시험.
