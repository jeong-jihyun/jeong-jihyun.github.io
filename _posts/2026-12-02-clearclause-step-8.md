---
title: "2026-12-02 ClearClause 8단계 — Gemini AI 해설과 메일 보내기"
layout: post
date: 2026-12-02 13:28:48 +0900
---

조항마다 AI 해설을 받고, 상대방에게 보낼 메시지를 바로 메일로 보낼 수 있게 했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [ai-contract-risk-reviewer](https://github.com/jeong-jihyun/ai-contract-risk-reviewer/tree/main/web) | 내 입장(갑/을) 선택, 동의 1회 후 조항 1개만 Gemini로 전송, 쉬운 풀이·생길 수 있는 일·맞춤 문구·메시지 초안, 해설 저장(재호출 안 함) | 8d235e2 |
| 같은 저장소 | Gemini 일시 과부하 때 다음 모델로 전환 | cc72e00 |
| 같은 저장소 | Brevo 무료로 메일 바로 보내기(하루 20통 제한), 본인 시험 발송, 스팸함 안내 | dd48d35, 66dda23 |

- 실제 확인: 배포 주소에서 Gemini 해설 생성 성공, 시험 메일 도착(무료 메일 주소라 정크함으로 분류됨)

**미확인:** 상대방 메일 서비스(Gmail·네이버 등)별 도착 위치
