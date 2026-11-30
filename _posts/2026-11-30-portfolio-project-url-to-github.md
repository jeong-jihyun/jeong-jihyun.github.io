---
title: "2026-11-30 포트폴리오 플랫폼: 프로젝트 URL 입력 → GitHub Website 반영"
layout: post
date: 2026-11-30 23:06:32 +0900
---

**한 줄 요약**: GitHub와 연결된 프로젝트도 웹사이트 주소를 입력할 수 있고, 저장하면 GitHub 저장소의 Website에도 같이 저장됩니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [personal-project-portfolio](https://github.com/jeong-jihyun/personal-project-portfolio) | 프로젝트 URL 칸 잠금 해제 (요약·시작일은 계속 GitHub 값) | d9e2599 |
| | 저장 시 GitHub 저장소 Website에 먼저 저장, 성공해야 사이트에 저장 → 동기화로 되돌아가지 않음 | d9e2599 |
| | 토큰 권한이 없으면 무엇을 추가해야 하는지 알려 주는 오류 문구 | d9e2599 |

- 필요 설정: GitHub 토큰에 저장소 Administration(쓰기) 권한
