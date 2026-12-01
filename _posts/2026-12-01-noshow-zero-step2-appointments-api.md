---
title: "2026-12-01 노쇼제로(PRJ-0025) 2단계: 예약 API와 Supabase 연결"
layout: post
date: 2026-12-01 18:33:30 +0900
---

예약을 서버에 저장하는 API 4개를 만들고 무료 Supabase(서울) DB에 연결했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| noshow-prevention-booking-reminder | 예약 등록·목록(날짜·상태 필터, 검색)·상세·수정 API | e3dc73a |
| 〃 | 기존 core.py와 같은 규칙: 입력 검증, 같은 시간 활성 예약 1건만 | e3dc73a |
| 〃 | Supabase 표 4개(예약·알림기록·대기자·설정), 목록 번호 가리기 | e3dc73a |

- 시험: 15개 통과 (로컬 PostgreSQL 16)
- 배포 후 화면에서 "DB 연결됨" 확인 (사용자 폰)
- API 문서: https://noshow-zero-api.onrender.com/api/docs
- DB 비밀번호는 서버 환경변수에만 두고 저장소에는 넣지 않았습니다.

다음 단계: 3단계 예약 화면(목록·필터·등록 폼·상세).
