---
title: "2026-12-09 초록이웃(PRJ-0075) 3단계 — 글·사진 서버 저장"
layout: post
date: 2026-12-09 10:40:34 +0900
---

**한 줄 요약:** 올린 글과 사진이 Supabase에 저장되어 다른 기기에서도 보이고, 금지 품목 의심 글은 서버가 자동으로 검수중으로 돌립니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [local-sharing-exchange-platform](https://github.com/jeong-jihyun/local-sharing-exchange-platform/tree/main/web) | nanum_posts(RLS)·서버 검수 트리거, 사진 버킷(본인 폴더만), 내 동네 주변 글 불러오기, 글쓰기 로그인 안내·진행 상태·실패 시 입력 유지 | 8138151 |

**확인 링크:** <https://local-sharing-exchange-platform.vercel.app>

**확인한 것:** 서버 검수 트리거(처방약 → 검수중), 보안 점검 경고 없음, 시험 14개.

**미확인:** 실제 폰에서 사진 업로드→다른 기기 표시 전체 흐름.
