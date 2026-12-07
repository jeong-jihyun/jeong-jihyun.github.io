---
title: "2026-12-08 집문서(PRJ-0043) 웹앱 2단계 — 파이썬 분석 서버"
layout: post
date: 2026-12-08 08:46:03 +0900
---

**한 줄 요약:** 기존 파이썬 등기부 분석 코드를 그대로 감싼 분석 서버를 Render 무료에 올리고, 화면에 서버 깨우기 진행 표시를 넣었습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [ai-realestate-contract-explainer](https://github.com/jeong-jihyun/ai-realestate-contract-explainer/tree/main/server) | server/ FastAPI 분석 서버(확인 질문·한계·자문 아님 문구 포함, 요청 제한, 원문 미저장), 서버 시험 5개, 화면 서버 상태 표시·예시 서류 분석 | 116783f |

- 확인: https://ai-realestate-contract-explainer.vercel.app/analyze
- 서버: https://jipmunseo-api.onrender.com/docs
- 확인한 것: 시험 15개 통과, 예시 분석(근저당 8,400만 원·비율 92%), 서버 지연 시 깨우는 중 표시, 320~1280px 가로 스크롤 없음
- 미확인: 서버가 처음 깰 때 실제 걸리는 시간
