---
title: "2026-12-09 초록이웃(PRJ-0075) 2단계 — 이메일 로그인·전국 동네·사진 편집"
layout: post
date: 2026-12-09 10:31:35 +0900
---

**한 줄 요약:** 이메일 인증번호 로그인, 전국 행정동 검색·현재 위치 후보로 내 동네 정하기, 사진 선택·붙여넣기·촬영·자르기·워터마크를 넣었습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [local-sharing-exchange-platform](https://github.com/jeong-jihyun/local-sharing-exchange-platform/tree/main/web) | Supabase 이메일 OTP(6자리, Gmail SMTP)·프로필, 전국 행정동 3,559개 검색·GPS 후보 3개 직접 선택(좌표 저장 안 함), 사진 선택/붙여넣기/촬영/Ctrl+V/끌어다 놓기·자르기(4:3·1:1·3:4)·워터마크, 내 글 IndexedDB 저장 | 27aab2e |

**확인 링크:** <https://local-sharing-exchange-platform.vercel.app>

**확인한 것:** 시험 14개, 320~1280px 넘침 없음, 실제 메일 인증 통과(사용자 확인), 사진 5장 글 6개(13MB) 새로고침 후 유지.

**미확인:** 실제 폰 카메라·클립보드 권한 창, 다른 기기 간 글 공유(3단계 서버 저장에서).
