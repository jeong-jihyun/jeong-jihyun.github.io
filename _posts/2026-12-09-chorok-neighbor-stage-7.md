---
title: "2026-12-09 초록이웃(PRJ-0075) 7단계 — 신고·차단과 운영 검수"
layout: post
date: 2026-12-09 15:52:50 +0900
---

**한 줄 요약:** 글·메시지·이웃을 신고하고 차단할 수 있게 했고, 관리자가 신고를 보고 직접 숨기기·문제없음·검수 통과를 결정하는 운영 검수 화면을 만들었습니다(자동 숨김 없음).

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [local-sharing-exchange-platform](https://github.com/jeong-jihyun/local-sharing-exchange-platform/tree/main/web) | nanum_reports·nanum_blocks·nanum_admins, 관리자 처리 함수, 글 숨김(hidden)·메시지 가림, 방장 차단 시 쓰기 거부, 신고·차단 시트, 차단·신고 내역, /admin | 7333881 |

**확인 링크:** <https://local-sharing-exchange-platform.vercel.app>

**확인한 것:** 서버 시험(일반 계정의 관리자 처리 거부, 신고 내용 서버 기록, 차단된 이웃 쓰기 거부, 숨긴 글을 글쓴이가 못 풀음), 화면 폭 4종.

**미확인:** 실제 관리자 계정(mujuk73@gmail.com) 로그인 후 처리.
