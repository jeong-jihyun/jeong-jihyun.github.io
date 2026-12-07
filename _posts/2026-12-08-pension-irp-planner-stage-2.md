---
title: "2026-12-08 연금플랜(PRJ-0068) 웹앱 2단계 — 계산 엔진 웹 이식"
layout: post
date: 2026-12-08 06:34:21 +0900
---

**한 줄 요약:** 파이썬 계산 엔진을 웹(브라우저)으로 옮기고, 파이썬 결과와 한 원도 다르지 않은지 시험했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [pension-irp-contribution-planner](https://github.com/jeong-jihyun/pension-irp-contribution-planner/tree/main/web/lib) | 계산 엔진 `web/lib/engine.ts`, 파이썬 정답표 220건 일치 시험(총 229개 통과), 엔진 점검 화면 | 4615b0f |

- 점검 화면: https://pension-irp-planner.vercel.app/me/engine
- 계산은 브라우저 안에서만 실행(입력 금액이 서버로 가지 않음)
- 미확인: 실제 세법과의 일치(한도·공제율은 예시 설정값), 사용자 폰에서의 점검 화면 확인

다음 단계: 설계 입력 화면(기본정보 → 연금 현황 → 은퇴 목표).
