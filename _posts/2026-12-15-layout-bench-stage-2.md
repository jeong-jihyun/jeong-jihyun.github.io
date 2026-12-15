---
title: "2026-12-15 판짜기공방(LAYOUT BENCH) 2단계 — 로그인과 저장"
layout: post
date: 2026-12-15 18:48:24 +0900
---

이메일 6자리 인증번호로 로그인하고, 내 상품을 저장해 여러 기기에서 볼 수 있게 했습니다. 전체 7단계 중 2단계입니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [framer-template-plugin-sales](https://github.com/jeong-jihyun/framer-template-plugin-sales) | 인증번호 로그인, 내 데이터 저장, 상품 간단 등록·지우기, 한 달 판매 목표 | a2fb25d |

확인 링크: [framer-template-plugin-sales.vercel.app](https://framer-template-plugin-sales.vercel.app)

**확인한 것**

- 남의 상품 보기·수정·삭제와 비로그인 조회가 막힘
- 틀린 번호, 인터넷 끊김, DB 장애 때의 안내 (시험용 서버로 확인)
- 실제 메일 로그인은 검수에서 승인됨

**다음**

- 3단계: 상품 상세와 글꼴·이미지 권리 기록
