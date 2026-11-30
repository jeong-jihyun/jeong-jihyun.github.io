---
title: "2026-12-01 LINGOBOOK STUDIO 4단계 (검수)"
layout: post
date: 2026-12-01 06:35:00 +0900
---
회화 오디오북 제작 앱 10단계 중 4단계를 반영했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| language-conversation-audiobook | 검수 탭(엔진과 같은 규칙), 고칠 곳 누르면 바로 수정, 오류 있으면 제작 막힘, 예시 문장 넣어 보기 버튼 | 0c1581c, 6bda3ee |

- 웹 주소: https://lingobook-studio.vercel.app
- 확인한 것: 엔진(Python)과 앱의 검수 결과 8건이 같은 행에서 일치, 오류 → 수정 → 통과 흐름, 320px 화면
- 미확인: 실제 폰에서 수정창이 열릴 때 키보드 동작
- 배포 방식 변경: GitHub dev 브랜치 미리보기 → 확인 후 main 반영
