---
title: "2026-12-09 초록이웃(PRJ-0075) 6단계 — 상품 방 실시간 채팅·푸시 알림"
layout: post
date: 2026-12-09 15:31:24 +0900
---

**한 줄 요약:** 글을 올리면 상품 방이 생기고, 이웃이 상세 화면에서 들어와 방장과 실시간으로 이야기합니다(일반글·비밀글, 내 메시지 수정·삭제, 새 메시지 웹 푸시).

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [local-sharing-exchange-platform](https://github.com/jeong-jihyun/local-sharing-exchange-platform/tree/main/web) | nanum_channel_messages(Realtime)·비밀글 규칙, 방장 비밀 답장·나눔 상대 선택(예약중), 보낸 사람만 수정·삭제, 웹 푸시(VAPID·service worker)와 마이 설정 스위치, 방 맨 아래 고정 | 114bd4c |

**확인 링크:** <https://local-sharing-exchange-platform.vercel.app>

**확인한 것:** 가짜 계정으로 비밀글 가림·닉네임 위조 차단·수정삭제 권한 서버 시험, 화면 폭 4종에서 방 맨 아래 고정, 시험 14개.

**미확인:** 실제 두 폰 사이의 푸시 알림 수신.
