---
title: "2026-12-02 ClearClause 3단계 — 계약서 검토 입력 화면"
layout: post
date: 2026-12-02 09:59:34 +0900
---

계약서를 넣는 화면을 만들었습니다. 글은 폰 안에서만 검사합니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [ai-contract-risk-reviewer](https://github.com/jeong-jihyun/ai-contract-risk-reviewer/tree/main/web) | 문서 이름·계약서 입력, 붙여넣기·샘플·지우기 버튼, 조항 미리 보기, 개인정보(주민번호·전화·계좌 등) 감지와 ●로 가리기, 폰 임시 저장, 동의·오류 안내 | eaeb2e6 |

- 화면: https://ai-contract-risk-reviewer.vercel.app/review
- 계획 변경: 4단계에서 PDF·사진·DOCX를 글자로 바꾸는 기능을 먼저 만듭니다(폰 안 OCR + 필요할 때 동의 후 Gemini).

**미확인:** 실제 폰의 붙여넣기 권한 창, 키보드가 올라올 때 화면 가림
