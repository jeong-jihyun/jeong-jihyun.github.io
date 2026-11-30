---
title: "2026-12-01 LINGOBOOK STUDIO 3단계 (문장표·CSV·AI 대화문)"
layout: post
date: 2026-12-01 06:20:00 +0900
---
회화 오디오북 제작 앱 10단계 중 3단계를 반영했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| language-conversation-audiobook | 문장표(CSV 가져오기·내보내기, 직접 입력·수정·삭제), 화자(speaker) 열, AI 대화문 만들기(Vercel 함수 + Gemini 2.5 Flash 무료) | 689902f |

- 웹 주소: https://lingobook-studio.vercel.app
- 확인한 것: 샘플 CSV의 `\,` 줄도 정상 해석, CSV 왕복 동일, 진짜 Gemini로 2개 상황×8문장 생성(4.6초), 사용량 초과·60초 시간 초과 안내
- 미확인: AI 문장의 번역·발음 정확도(사람이 확인 필요)
- 발견한 기존 버그: 엔진(sheet.py)이 샘플 3번 줄을 잘못 읽음 → 5단계에서 수정 예정
