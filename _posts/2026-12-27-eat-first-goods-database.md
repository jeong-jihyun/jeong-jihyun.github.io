---
title: "2026-12-27 먼저 먹자: 제품 데이터베이스 만들기"
layout: post
date: 2026-12-27 20:48:43 +0900
---

바코드 제품 자료를 우리 데이터베이스에 모으기 시작했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [eat-first-expiry-tracker](https://github.com/jeong-jihyun/eat-first-expiry-tracker) | 식품안전나라 공공자료 약 26만 줄 받아 두기, 없는 제품은 앱에서 넣을 때 저장 | 4fc8dd2, 3cd6212 |

- 앱: [eat-first-app.vercel.app](https://eat-first-app.vercel.app)
- 저장하는 것: 바코드, 이름, 만든 곳, 종류, 보관 기간, 원재료
- 저장하지 않는 것: 소비기한, 메모, 사진, 누가 넣었는지
- 조회 횟수 제한이 있어 밤사이 나눠서 받습니다.
