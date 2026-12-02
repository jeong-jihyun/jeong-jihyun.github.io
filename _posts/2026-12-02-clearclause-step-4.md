---
title: "2026-12-02 ClearClause 4단계 — 계약서 PDF·사진을 글자로"
layout: post
date: 2026-12-02 10:25:24 +0900
---

계약서 PDF·사진·DOCX를 폰 안에서 글자로 바꿔 검토할 수 있게 했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [ai-contract-risk-reviewer](https://github.com/jeong-jihyun/ai-contract-risk-reviewer/tree/main/web) | 사진 찍기·파일 고르기, 글자 PDF 읽기, 스캔 PDF·사진 글자 인식(한글 OCR, 앱 주소에 올린 파일만 사용), DOCX·TXT(EUC-KR), 진행 막대, 단어 중간 줄바꿈 잇기, 동의 후 Gemini 다시 읽기 | a9c8b22 |

| 시험 파일 | 글자 일치 | 검토 결과 |
|---|---|---|
| TXT·DOCX·글자 PDF | 100% | 원문과 같음 |
| 스캔 PDF·기울고 흐린 사진 | 97.5% | 원문과 같음 |

**미확인:** 실제 종이 사진 인식률, 아이폰 HEIC, Gemini 다시 읽기(키 등록 전)
