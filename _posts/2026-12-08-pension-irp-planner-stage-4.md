---
title: "2026-12-08 연금플랜(PRJ-0068) 웹앱 4단계 — 결과 화면·홈 대시보드"
layout: post
date: 2026-12-08 07:02:03 +0900
---

**한 줄 요약:** 계산 결과 화면과 홈 대시보드에 실제 숫자를 연결해, 입력부터 결과까지 처음으로 끝까지 써 볼 수 있게 됐습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [pension-irp-contribution-planner](https://github.com/jeong-jihyun/pension-irp-contribution-planner/tree/main/web/app/result) | 결과 화면(필요 월 적립액·준비율·4칸 요약·세액공제·경고·가정 바꾸기), 홈 대시보드 실제 숫자·준비도 | 23dbc3b |

- 확인: https://pension-irp-planner.vercel.app (설계 → 예시값 채우기 → 계산 → 1,615,309원 · 준비율 25%)
- 확인한 것: 빈 상태 → 계산 → 결과 → 가정 바꾸기 → 재계산 → 홈 반영, 파이썬과 같은 결과, 320~1280px 가로 스크롤 없음
- 미확인: 실제 폰·폴드에서의 화면 전환
