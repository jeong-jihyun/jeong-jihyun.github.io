---
title: "2026-12-08 집문서(PRJ-0043) 웹앱 5단계 — 결과 화면·AI 해설·폴더블/PC 화면"
layout: post
date: 2026-12-08 23:40:26 +0900
---

**한 줄 요약:** 분석 결과 화면(요약·권리 상세·특약 점검)과 Gemini AI 쉬운 해설(동의 건만)을 넣고, 폴더블·PC·데스크톱 보기 화면과 서류 준비·결과 PDF 저장을 다듬었습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [ai-realestate-contract-explainer](https://github.com/jeong-jihyun/ai-realestate-contract-explainer/tree/main/web/app/result) | 분석 진행 표시, 결과 4탭(요약·권리 상세·특약 점검·AI 해설), Gemini 해설(분석 건마다 동의·하루 횟수 제한·서류 속 지시 무시), 결과 PDF 저장·글 공유, 서류 준비하기(시험용 가짜 서류·인터넷등기소·법무부 표준계약서), 폴더블 2열·PC 상단 메뉴·데스크톱 사이트 보기 대응, 표 칸 줄바꿈 이어 읽기, 임대인 빈칸·소유자 미확인 알림 | e989178 |

- 확인: https://ai-realestate-contract-explainer.vercel.app/
- 확인한 것: 서버 시험 21개·화면 시험 6개 통과, 시험용 표 모양 등기부(PDF·사진)로 근저당 1억 6,800만 원·비율 계산 일치, 320~1920px 가로 스크롤 없음, 결과 PDF 1쪽
- 미확인: 실제 Gemini 답변, 실제 폰에서 데스크톱 사이트 보기 동작
