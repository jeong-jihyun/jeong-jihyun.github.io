---
title: "2026-12-17 Catalog Check 3·4단계: 승인 후 수정과 BigCommerce 실제 연동"
layout: post
date: 2026-12-17 23:38:59 +0900
---

Catalog Check가 시험용 BigCommerce 쇼핑몰과 연결되어, 실제 상품을 읽고 승인한 값만 저장합니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| bigcommerce-unified-billing-app | 3단계: 고칠 값 입력, 전후 비교, 승인 후 반영, 먼저 바뀐 값은 덮어쓰지 않고 멈춤 | 6e03d59 |
| bigcommerce-unified-billing-app | 4단계: 앱 설치, 상품 자동 읽기, 승인한 값을 쇼핑몰에 저장 | fbe40ad |

- 예시 화면: [catalog-check.vercel.app](https://catalog-check.vercel.app)
- 소스: [GitHub](https://github.com/jeong-jihyun/bigcommerce-unified-billing-app)

**바꾼 순서:** 6단계에서 하려던 실제 연동을 4단계로 당겼습니다. 예시 상품만으로는 무엇을 하는 프로그램인지 알기 어려웠기 때문입니다.

**실제 쇼핑몰에서 확인한 것:** 앱 설치, 상품 13개 읽기, 검색 설명 1건 승인 후 저장.

**미확인:** 가격·무게·SKU·이미지 저장과 충돌 검사는 가짜 서버로만 시험했습니다.

**다음:** 변경 이력과 되돌리기, "SKU 중복" 검사를 "SKU 없음" 검사로 교체.
