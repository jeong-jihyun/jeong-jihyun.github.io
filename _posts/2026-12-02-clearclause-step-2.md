---
title: "2026-12-02 ClearClause 2단계 — 규칙 엔진을 브라우저로 옮기고 Python과 일치 확인"
layout: post
date: 2026-12-02 09:40:06 +0900
---

계약서 주의 조항 규칙 엔진을 Python에서 JS로 옮겨, 폰 브라우저 안에서만 검사하도록 했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [ai-contract-risk-reviewer](https://github.com/jeong-jihyun/ai-contract-risk-reviewer/tree/main/web) | 규칙 12개·누락 점검 4개 JS 이식, 일치 시험(사례 25개 모두 Python과 같음), 엔진 점검 화면 | c6d28a9 |
| 같은 저장소 (Python) | '지급 … 90일' 순서 문장에서 도구가 오류로 멈추던 결함 수정, 시험 7개 → 8개 | c6d28a9 |

- 점검 화면: https://ai-contract-risk-reviewer.vercel.app/review/engine-check
- 일치 시험: `cd web && npm run parity`

**미확인:** 실제 폰에서 점검 화면 열림, 기준 수치(30%, 60일)는 예시이며 법률 검토 안 함
