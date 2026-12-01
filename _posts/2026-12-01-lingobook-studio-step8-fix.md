---
title: "2026-12-01 LINGOBOOK STUDIO 8단계 보완 (받아쓰기 멈춤 → AI 채점)"
layout: post
date: 2026-12-01 14:10:00 +0900
---
일부 폰(삼성 인터넷 등)에서 발음 점수가 "말하기 끝"에서 멈추는 문제를 고쳤습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| language-conversation-audiobook | 폰 받아쓰기가 멈추면 감지 → 녹음(WAV)을 AI(Gemini)가 받아써 같은 방식으로 채점, 이 폰은 다음부터 AI 모드로 기억, "폰 받아쓰기로 다시 시도" 링크 | e6ecf25 |

- 웹: https://lingobook-studio.vercel.app → 학습 탭 → 🎯 발음 점수
- 새 서버 기능: `/api/transcribe` (Gemini 무료 등급)
- 받아쓰기·발음 품질은 AI 결과에 따라 달라질 수 있습니다.
