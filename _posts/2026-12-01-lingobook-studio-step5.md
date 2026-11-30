---
title: "2026-12-01 LINGOBOOK STUDIO 5단계 (Render 엔진 서버)"
layout: post
date: 2026-12-01 06:40:00 +0900
---
회화 오디오북 제작 앱 10단계 중 5단계를 반영했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| language-conversation-audiobook | server/ 엔진 API(FastAPI·Docker·ffmpeg, Render 무료), 제작 탭(서버 깨우기·시험 제작·진행 막대·결과 파일), 샘플 CSV 버그 수정 | 8ec8c24, 64964b8 |

- 웹: https://lingobook-studio.vercel.app · 서버: https://lingobook-studio-api.onrender.com
- 확인한 것: 엔진 시험 9건 + 서버 시험 4건 통과, 앱→서버 시험 제작으로 MP3 2개·PDF·목차·상품 설명 생성
- 보완: 결과 MP3 미리듣기(▶ 재생), 문서는 눌러서 바로 보기, 내려받기는 '받기' 버튼
- 주의: 지금은 시험용 무음(silent)만, 판매용 아님. 결과는 받아 가면 서버에서 바로 삭제
