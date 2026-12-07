---
title: "2026-12-08 집문서(PRJ-0043) 웹앱 3단계 — 서류 추가·거래 조건 입력"
layout: post
date: 2026-12-08 08:56:40 +0900
---

**한 줄 요약:** 등기부·특약 글을 넣고 거래 조건을 입력해 서버 분석까지 이어지는 단계별 입력 화면을 만들었습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [ai-realestate-contract-explainer](https://github.com/jeong-jihyun/ai-realestate-contract-explainer/tree/main/web/app/analyze) | 단계별 입력(서류 추가 → 거래 조건), 이 기기 임시 저장, 붙여넣기·예시 넣기, 주민번호·휴대폰 자동 가리기, 갑구·을구 미리 보기, 금액 입력 검사, 결과 요약 | 1ffb21a |

- 확인: https://ai-realestate-contract-explainer.vercel.app/analyze
- 확인한 것: 화면 시험 4개·서버 시험 15개 통과, 예시 분석(8,400만 원·92%·4건), 새로고침 후 유지, 320~1280px 가로 스크롤 없음
- 미확인: 아이폰 사파리 붙여넣기 버튼 동작, 숫자 키패드
