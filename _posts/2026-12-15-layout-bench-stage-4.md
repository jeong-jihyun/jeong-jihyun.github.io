---
title: "2026-12-15 판짜기공방(LAYOUT BENCH) 4단계 — 출시 점검"
layout: post
date: 2026-12-15 20:45:48 +0900
---

Framer에 게시한 구경용 페이지(데모)를 읽어 깨진 링크, 빈 버튼, 개인정보를 찾아 주는 출시 점검을 붙였습니다. 전체 7단계 중 4단계입니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [framer-template-plugin-sales](https://github.com/jeong-jihyun/framer-template-plugin-sales) | 데모 자동 검사, 세 화면 확인, 글자 대비, 데모 내용 확인 | 7282f57 |
| 〃 | 실제 Framer 데모로 시험한 결과 반영 | 2f85949 |
| 〃 | 라이선스 종류를 선택 상자로, 데모 없는 플러그인은 데모 점검 건너뛰기 | 690b243 |

확인 링크: [framer-template-plugin-sales.vercel.app/items](https://framer-template-plugin-sales.vercel.app/items)

**정한 규칙**: 템플릿에 개인정보가 있으면 예외 없이 출시를 막습니다. 찾은 값은 가려서만 저장합니다.

**확인한 것**

- 공개된 실제 템플릿 데모 5개 검사
- 문제 있는 데모가 막히고, 고친 뒤 통과하는 흐름 (시험용 서버)

**미확인**

- 배포된 화면에서 로그인한 상태로 검사하기
