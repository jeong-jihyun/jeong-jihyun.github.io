---
title: "claude-workflow-tools: 반복 작업 도구 3종"
layout: post
date: 2026-12-02 07:33:07 +0900
---

자주 맡기던 작업 세 가지를 스크립트로 묶었다. 결과는 요약만 출력해서 토큰을 아낀다.

| 저장소 | 커밋 |
|---|---|
| [claude-workflow-tools](https://github.com/jeong-jihyun/claude-workflow-tools) | 13a4390 |

## 새로 된 것

| 도구 | 하는 일 |
|---|---|
| docs_digest | 저장소 docs 폴더를 짧은 요약본으로 만들고, 바뀌지 않으면 다시 읽지 않음 |
| design_pack | 마크다운 4개 + 프로토타입 HTML → 설계서 docx 4종 + 미리보기 PNG + 영문 zip |
| stage_report | 빌드·테스트 → 바뀐 파일 요약 → 블로그 글 파일 → 보고 요약 |

## 확인한 것

- noshow-prevention-booking-reminder 저장소 docs로 세 도구 모두 실행
- docs 요약: 원본 182KB → 21KB, 두 번째 실행은 캐시 사용
- 설계 산출물: docx 4종·5개 화면 미리보기·zip이 4초에 만들어짐
