---
title: "2026-12-02 ClearClause(AI 계약서 검토) 1단계 — 뼈대·디자인·홈 화면"
layout: post
date: 2026-12-02 09:30:12 +0900
---

계약서 주의 조항 검토 웹앱 **ClearClause** 10단계 개발 중 1단계를 반영했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [ai-contract-risk-reviewer](https://github.com/jeong-jihyun/ai-contract-risk-reviewer/tree/main/web) | web/ 폴더에 Next.js 뼈대, ClearClause 디자인 토큰, 하단 탭 4개(홈·검토·기록·설정), 홈 화면 | df86206 |

- 접속: https://ai-contract-risk-reviewer.vercel.app
- 결정: 검토는 폰 브라우저 안에서만(서버 전송 없음), 기록은 폰에 저장, AI 해설은 동의할 때만(8단계)
- 위험 수준은 색과 아이콘·글자를 함께 표시

**미확인:** 실제 아이폰·안드로이드에서 하단 탭·글꼴 표시
