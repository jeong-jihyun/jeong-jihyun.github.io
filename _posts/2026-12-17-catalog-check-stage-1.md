---
title: "2026-12-17 Catalog Check 1단계: 화면 틀과 상품 점검 개요"
layout: post
date: 2026-12-17 21:39:12 +0900
---

BigCommerce 쇼핑몰의 상품 정보에서 빠지거나 어긋난 곳을 찾아 주는 앱, Catalog Check의 1단계를 반영했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| bigcommerce-unified-billing-app | 화면 틀(PC 왼쪽 메뉴, 모바일 하단 탭), 개요 화면, 점검 규칙 6종, 한국어·영어 전환 | db2c5f9 |
| bigcommerce-unified-billing-app | PC 왼쪽 메뉴 확대, 넓은 모니터에서 본문 폭 확대 | 8513f0e |

- 확인 링크: [catalog-check.vercel.app](https://catalog-check.vercel.app)
- 소스: [GitHub](https://github.com/jeong-jihyun/bigcommerce-unified-billing-app)

**점검하는 것:** 대표 이미지, 상품 설명, SKU 중복, 0원 가격, 배송 무게, 검색 설명. 지금은 예시 상품 40개로 계산합니다.

**확인한 것:** 점검 규칙 시험 9개 통과, 390~2560px 폭에서 가로로 넘치지 않음.

**미확인:** 실제 휴대폰에서의 사용감. 실제 BigCommerce 스토어 연결은 6단계에서 진행합니다.
