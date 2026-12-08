---
title: "2026-12-09 초록이웃(PRJ-0075) 지역 나눔·교환 웹앱 1단계 — 화면 틀·디자인"
layout: post
date: 2026-12-09 06:08:20 +0900
---

**한 줄 요약:** 동네 나눔·교환 웹앱의 화면 7개(홈·탐색·상세·글쓰기·채팅·마이·매칭 후보)와 디자인 시스템을 반응형으로 만들었습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [local-sharing-exchange-platform](https://github.com/jeong-jihyun/local-sharing-exchange-platform/tree/main/web) | Next.js 웹앱(web/), 파이썬 엔진 규칙 TS 이식(금지 품목 의심·2km·14일 만료·매칭), 지도(OpenStreetMap 동 단위), 사진 넘기기, 로고·아바타·일러스트, 인수인계 문서 | dc128f4 |

**확인 링크:** <https://local-sharing-exchange-platform.vercel.app>

**확인한 것:** 빌드, 시험 19개(웹 8·파이썬 11), 320·390·890·1280px 가로 넘침 없음, 찜·검수 대기·필터·사진 넘기기 동작.

**미확인:** 지도 배경 타일은 배포 화면에서만 확인 가능, 글·찜은 아직 기기 저장(2단계부터 서버).
