---
title: "산지한입 2단계: Supabase 데이터·이메일/카카오 로그인·배송지"
date: 2026-12-11 01:14:53 +0900
categories: [산지한입]
---

한 줄 요약: 상품 데이터를 Supabase로 옮기고, 이메일 인증번호·카카오 로그인과 마이 배송지 관리를 붙였습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| regional-specialty-subscription-store | Supabase 카탈로그, 이메일·카카오 로그인, 마이(내 정보·배송지) | 3dd8074 |
| regional-specialty-subscription-store | 카카오 설정 기록 (비즈 앱 전환으로 KOE205 해결) | 4008225 |
| regional-specialty-subscription-store | 새 배송지·로그인 화면 PC 반응형 | baf9443 |

확인 링크: <https://regional-specialty-subscription-sto.vercel.app/my>

**확인한 것**: 실제 카카오 로그인 성공, DB 보안 규칙(남의 배송지 차단), 320·390·890·1280px 로그인→배송지 등록 흐름

**미확인**: 실제 인증번호 메일 수신, 다음 주소 검색 실제 창, 폰 카카오톡 간편 로그인
