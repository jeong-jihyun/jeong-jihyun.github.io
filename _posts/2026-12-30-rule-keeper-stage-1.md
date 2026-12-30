---
title: "2026-12-30 Rule Keeper 1단계: AI 코딩 규칙 점검과 마크다운 편집기"
layout: post
date: 2026-12-30 23:26:14 +0900
---

AI 코딩 도구가 읽는 규칙 파일(CLAUDE.md, AGENTS.md)과 스킬 파일(SKILL.md)을 점검하고 고치는 웹앱의 1단계를 마쳤습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [coding-agent-rules-marketplace](https://github.com/jeong-jihyun/coding-agent-rules-marketplace) | 화면 시안 3번 수정, 이름을 Rule Keeper로 정함 | d0df2fd, 3b810f9, 5c3cc84 |
| 같은 저장소 | 실제 앱(Next.js): 점검, 고치기, 되돌리기, 도구별 변환, 기기 저장 | b4412ce |
| 같은 저장소 | 규칙과 스킬 마크다운 편집기, 스킬 이름과 설명 점검, 모양 정리, 맞춤법 | 9a411cf, c9cb2c7, 4b1656e |

- 바로 써 보기: [rule-keeper.vercel.app](https://rule-keeper.vercel.app)
- 점검은 AI 없이 정해진 기준으로만 하고, 글을 밖으로 보내지 않습니다.
- 스킬 점검은 [Agent Skills 공식 기준](https://agentskills.io/specification)을 따릅니다.

**확인한 것:** 폰, 펼친 폴더블, PC 크기에서 점검부터 저장, 내려받기까지 오류 없이 동작했습니다.

**미확인:** 실제 폰에서의 한글 입력, 브라우저의 한국어 맞춤법 표시.

다음은 2단계, 점검 정확도 보강입니다.
