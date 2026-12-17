---
title: "2026-12-17 판짜기공방 LAYOUT BENCH 무료 플러그인 60개"
layout: post
date: 2026-12-17 12:48:08 +0900
---

Framer 홈페이지에 놓아 쓰는 무료 부품 60개를 검사하고 `main`에 합쳤습니다. 상점 등록은 아직 하지 않았습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [framer-template-plugin-sales](https://github.com/jeong-jihyun/framer-template-plugin-sales) | 무료 부품 60개, 등록 자료, 시험 574개 | `4420bad` |

- 부품 보기: <https://github.com/jeong-jihyun/framer-template-plugin-sales/tree/main/framer/free>

## 검사하며 고친 것

| 무엇 | 어떻게 |
|---|---|
| Framer 형식 오류 6개 | 공식 타입으로 검사하게 바꾸고 모두 고침 |
| 알레르기로 거르기 | 재료를 안 적은 메뉴는 따로 묶고, "계란"처럼 다르게 적어도 "달걀"로 걸러지게 함 |
| 크기표, 일정, 행사 달력 | 지어낸 예시가 손님에게 보이지 않게 처음 값을 비움 |

## 확인한 것

- 시험 574개 통과, 공식 Framer 타입 오류 0
- 폭 320, 390, 700, 1280px에서 넘침 0
- 정보를 밖으로 보내는 코드 없음

## 미확인

- Framer 편집 화면에는 30개만 넣어 봄
- 게시한 홈페이지와 실제 휴대폰에서의 동작
