---
title: "2026-12-27 먼저 먹자: 포장을 찍으면 이름과 정보가 저절로"
layout: post
date: 2026-12-27 14:56:27 +0900
---

공공자료에 없는 제품도 포장 뒷면을 한 번 찍으면 이름과 정보가 채워집니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [eat-first-expiry-tracker](https://github.com/jeong-jihyun/eat-first-expiry-tracker) | 포장 글씨 읽어 채우기, 설계서 v2.12 | d8e065c |

- 앱: [eat-first-app.vercel.app](https://eat-first-app.vercel.app)
- 채우는 것: 이름, 만든 곳, 종류, 원재료, 영양정보. 같은 제품은 다음부터 바코드만 찍어도 나옴
- 방법: 무료 공개 글자 인식(PaddleOCR PP-OCRv5 한글판)을 폰 안에서 돌림. 사진은 서버로 보내지 않음
- 확인한 것: 실제 사탕 포장 사진 한 장으로 다섯 가지가 모두 채워짐
- 한계: '제품명'이 안 찍힌 사진은 이름을 채우지 못함. 틀린 글자가 있을 수 있음
- 미확인: 실제 폰에서 걸리는 시간
