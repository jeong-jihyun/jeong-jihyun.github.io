---
title: "2026-12-09 초록이웃(PRJ-0075) 4단계 — 찜·조회수·내 글 관리"
layout: post
date: 2026-12-09 10:52:18 +0900
---

**한 줄 요약:** 찜과 조회수를 서버에 저장하고, 내 글을 진행중·예약중·나눔완료로 바꾸거나 고치고 지울 수 있게 했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [local-sharing-exchange-platform](https://github.com/jeong-jihyun/local-sharing-exchange-platform/tree/main/web) | nanum_favorites·찜 수 트리거, 조회수 RPC(세션당 1번), 작성자 숫자 조작 차단, 상세 내 글 관리(상태·고치기·지우기) | becd415 |

**확인 링크:** <https://local-sharing-exchange-platform.vercel.app>

**확인한 것:** 서버에서 찜 +1·조회 +1·숫자 조작 차단 시험, 기기 글 지우기, 시험 14개.

**미확인:** 실제 서버 글로 하는 상태 변경·고치기·다른 기기 찜.
