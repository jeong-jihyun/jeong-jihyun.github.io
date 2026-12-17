---
title: "2026-12-17 Catalog Check 2단계: 점검 결과와 상품 목록"
layout: post
date: 2026-12-17 21:54:34 +0900
---

Catalog Check에서 찾은 문제를 검색하고, 왜 문제인지 근거를 볼 수 있게 했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| bigcommerce-unified-billing-app | 점검 결과(검색·필터·탐지 근거), 상품 목록과 상품 상세, 개요를 숫자와 표로 정리 | f4e134d |

- 확인 링크: [catalog-check.vercel.app](https://catalog-check.vercel.app)
- 소스: [GitHub](https://github.com/jeong-jihyun/bigcommerce-unified-billing-app)

**바꾼 이유:** 색깔 칸으로 된 상품 지도는 뜻을 알기 어려워 없애고, 상태별 상품 수와 "먼저 볼 상품" 표로 바꿨습니다.

**확인한 것:** 계산 시험 17개 통과, 320~1804px 폭에서 넘치거나 잘리지 않음.

**미확인:** 실제 휴대폰에서의 사용감. 지금은 예시 상품 40개로 보여 줍니다.
