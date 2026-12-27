---
title: "2026-12-27 먼저 먹자: 바코드로 제품 정보 보기"
layout: post
date: 2026-12-27 14:22:28 +0900
---

바코드를 찍으면 이름과 함께 만든 곳, 종류, 보관 기간, 원재료가 나옵니다. 이름이 잘못 나오던 문제 두 가지도 고쳤습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [eat-first-expiry-tracker](https://github.com/jeong-jihyun/eat-first-expiry-tracker) | 이어서 찍으면 앞 제품 이름이 남던 문제 고침 | e5d5a4e |
| [eat-first-expiry-tracker](https://github.com/jeong-jihyun/eat-first-expiry-tracker) | 한국 바코드에는 한글 이름만 쓰기 | 215b6a3 |
| [eat-first-expiry-tracker](https://github.com/jeong-jihyun/eat-first-expiry-tracker) | 만든 곳, 종류, 보관 기간, 원재료 보여 주기 | eccbe54, d6efd95 |

- 앱: [eat-first-app.vercel.app](https://eat-first-app.vercel.app)
- 확인한 것: 운영 주소에서 카레와 라면 바코드로 실제 제품 정보가 나옴
- 한계: 예전 공공자료라 지금 포장과 다를 수 있음. 알레르기와 소비기한은 포장에서 확인해야 함
- 미확인: 고친 뒤 실제 폰 카메라로 이어서 찍는 것
