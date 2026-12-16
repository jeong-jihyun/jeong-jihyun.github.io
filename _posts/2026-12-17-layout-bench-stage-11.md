---
title: "2026-12-17 판짜기공방 LAYOUT BENCH 11단계, 플러그인 8개"
layout: post
date: 2026-12-17 07:36:56 +0900
---

홈페이지에 달아 쓰는 플러그인 8개와, 가게가 직접 설정해 켜는 화면을 만들어 `main`에 합쳤습니다.

| 플러그인 | 예정가 |
|---|---|
| 카드 결제 | 300,000원 |
| 알림톡·문자 보내기 | 200,000원 |
| 발주서 팩스 보내기 | 150,000원 |
| 배송 조회 | 100,000원 |
| 지도·길 찾기, 네이버 예약, 카카오톡 문의, 소개 영상 | 무료 |

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [framer-template-plugin-sales](https://github.com/jeong-jihyun/framer-template-plugin-sales) | 플러그인 설명·등록 화면, 업종별 추천 묶음, 가게 설정과 주문 관리, Framer 부품, 등록 방법 문서, 무료 플러그인 작업지시서 60개 | `b90480c` |

## 보기

- 플러그인: <https://framer-template-plugin-sales.vercel.app/plugins>
- 추천 묶음이 보이는 템플릿: <https://framer-template-plugin-sales.vercel.app/t/cafe>
- 손님 주문서 견본: <https://framer-template-plugin-sales.vercel.app/s/demo>

## 확인한 것

- 단위 시험 203개 통과
- 설정하고 켜기부터 주문, 결제, 취소, 배송 조회까지의 흐름 (업체는 가짜로 대신함)
- 폭 320~1280px에서 가로로 넘치지 않음

## 미확인

- 실제 결제·문자·팩스·택배 업체 연결과 카카오 지도 그림
- 게시한 Framer 홈페이지에서 부품이 움직이는 모습
- 실제 휴대폰에서의 동작
- 가게 설정 화면은 서버 열쇠를 넣은 뒤에 열립니다
