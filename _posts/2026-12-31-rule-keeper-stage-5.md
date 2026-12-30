---
title: "2026-12-31 Rule Keeper 5단계: 저장 기록 비교와 백업"
layout: post
date: 2026-12-31 05:20:27 +0900
---

저장한 규칙이 언제 어떻게 바뀌었는지 보고, 그때 글로 되돌리거나 파일로 백업할 수 있게 했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [coding-agent-rules-marketplace](https://github.com/jeong-jihyun/coding-agent-rules-marketplace) | 저장 기록 비교와 되돌리기, 백업, 이름 바꾸기와 복제, 규칙 찾기, 쓰던 글 이어 쓰기 | cec57b1 |

- 옛 글로 되돌려도 지금 글은 기록에 남습니다.
- 백업을 불러오면 있던 규칙은 지우지 않고 합칩니다.
- 저장하지 않고 닫은 글은 점검 화면에서 이어 쓸 수 있습니다.
- 바로 써 보기: [rule-keeper.vercel.app](https://rule-keeper.vercel.app/)

**확인한 것:** 자동 시험 95개 통과, 4개 폭에서 저장, 되돌리기, 백업 불러오기까지 확인.

**한계:** 저장 기록은 규칙마다 최근 20개까지 남습니다.
