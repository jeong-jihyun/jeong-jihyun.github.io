---
title: "2026-12-18 Catalog Check 5단계: 변경 이력과 되돌리기"
layout: post
date: 2026-12-18 06:51:07 +0900
---

쇼핑몰 상품을 고친 기록을 보고, 예전 값으로 되돌릴 수 있게 했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [bigcommerce-unified-billing-app](https://github.com/jeong-jihyun/bigcommerce-unified-billing-app) | 변경 이력, 되돌리기, "SKU 없음" 검사, 폰 메뉴 위치 수정 | b737f08 |

## 달라진 점

| 기능 | 내용 |
|---|---|
| 변경 이력 | 바꾸기 전과 뒤의 값을 보여 줍니다. 서버에 저장해 여러 기기에서 같은 이력을 봅니다 |
| 되돌리기 | 그 뒤에 값이 또 바뀌었으면 덮어쓰지 않고 멈춥니다 |
| SKU 없음 | BigCommerce가 중복 SKU를 막아 주므로 "SKU 중복" 검사를 "SKU 없음"으로 바꿨습니다 |
| 첫 화면 | 주소로 바로 열면 예시 대신 쇼핑몰로 가는 버튼이 먼저 나옵니다 |

## 확인한 것

- 실제 쇼핑몰에서 폰으로 검색 설명을 반영하고 되돌리기
- 연습용 서버에서 가격·무게·이미지·설명 되돌리기, 값이 바뀌었을 때 멈추기

## 미확인

- 실제 쇼핑몰에서 가격·무게·SKU·이미지 되돌리기

확인 링크: [catalog-check.vercel.app](https://catalog-check.vercel.app)
