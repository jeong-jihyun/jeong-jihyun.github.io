---
title: "2026-12-08 집문서(PRJ-0043) 웹앱 4단계 — PDF·사진을 폰 안에서 글로"
layout: post
date: 2026-12-08 09:10:46 +0900
---

**한 줄 요약:** 카메라 없이 PDF·사진 파일을 골라 폰 안에서 글자로 바꾸고(OCR), 원본과 비교 확인한 뒤 분석하도록 했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [ai-realestate-contract-explainer](https://github.com/jeong-jihyun/ai-realestate-contract-explainer/tree/main/web/lib) | PDF 글자 레이어 추출 + 스캔본 OCR(tesseract.js 한국어), 원본 미리보기·확인 체크, 신뢰도 경고, 외부 CDN 없이 자체 제공, 괄호 빠진 갑구·을구 제목 인식 | 330f713 |

- 확인: https://ai-realestate-contract-explainer.vercel.app/analyze
- 확인한 것: 가짜 글자PDF·사진·스캔PDF 모두 갑구 3·을구 4 인식(신뢰도 91~92%), OCR 글로 분석 8,400만 원·92%, 외부 요청 0건, 카메라 속성 없음
- 미확인: 폰에서 읽는 시간, 실제 인터넷등기소 PDF 모양
