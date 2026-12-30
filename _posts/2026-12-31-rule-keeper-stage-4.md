---
title: "2026-12-31 Rule Keeper 4단계: 도구별 변환과 한꺼번에 내려받기"
layout: post
date: 2026-12-31 00:58:36 +0900
---

규칙 하나를 도구마다 맞는 파일로 바꾸고, 폴더째 zip으로 받을 수 있게 했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [coding-agent-rules-marketplace](https://github.com/jeong-jihyun/coding-agent-rules-marketplace) | 정한 파일에만 적용하는 변환, zip 내려받기, 버튼 색 통일 | 155c655 |

정한 파일에만 적용할 때 만드는 파일:

| 도구 | 파일 | 머리글 |
|---|---|---|
| Claude Code | .claude/rules/이름.md | paths |
| Cursor | .cursor/rules/이름.mdc | globs |
| GitHub Copilot | .github/instructions/이름.instructions.md | applyTo |
| Codex, Gemini CLI | 해당 폴더의 AGENTS.md, GEMINI.md | 없음 |

- 다른 도구용 머리글이 붙은 글을 넣어도 머리글이 겹치지 않습니다.
- 바로 써 보기: [rule-keeper.vercel.app](https://rule-keeper.vercel.app/convert)

**확인한 것:** 자동 시험 88개 통과, 4개 폭에서 zip 내용 확인.

**미확인:** 만든 파일을 각 도구에서 실제로 읽는지는 아직 시험하지 않았습니다.
