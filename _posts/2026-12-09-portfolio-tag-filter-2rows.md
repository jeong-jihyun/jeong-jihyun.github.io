---
title: "2026-12-09 포트폴리오 태그 필터 2줄 제한 + 더보기 토글"
layout: post
date: 2026-12-09 21:23:28 +0900
---

포트폴리오 프로젝트 관리 앱(personal-project-portfolio)의 태그 필터 화면에서 PC 기준 입력 횟수(count) 많은 순으로 2줄만 표시하고, 나머지는 "더보기" 버튼으로 펼칠 수 있도록 수정했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|--------|-----------|------|
| personal-project-portfolio | 태그 필터 2줄 제한 + 더보기/접기 토글 | `91775ae` |

**변경 내용:**
- `ProjectGallery.tsx`: count 내림차순 정렬 → 2줄 초과분 숨김, `filterExpanded` 토글로 펼치기/접기
- `useEffect` + `offsetTop` 측정으로 실제 렌더링 기준 2줄 계산
- 현재 선택된 태그는 2줄 초과여도 항상 표시
- 모바일은 기존 가로 스크롤 방식 유지
- `styles.css`: `.kw-toggle` 버튼 스타일 추가
