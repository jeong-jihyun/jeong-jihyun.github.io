---
title: "2026-12-02 ClearClause 10단계 + 표준계약서 찾기(법제처 연결)"
layout: post
date: 2026-12-02 14:37:21 +0900
---

한 줄 요약: 계약서 검토 앱 ClearClause에 '양식' 탭을 추가해, 법제처 별표·서식에서 표준계약서를 찾아 한글(HWP)·PDF로 받을 수 있게 했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| ai-contract-risk-reviewer | 10단계 마무리(오프라인 PWA, 글자 대비, 점검 화면 삭제) | 이전 반영 |
| ai-contract-risk-reviewer | 표준계약서 찾기 화면, 하단 '양식' 탭, 자주 찾는 목록 10개 | abd3210 |
| ai-contract-risk-reviewer | 법제처 OPEN API 연결(등록 도메인 확인 방식), 서식 이름 정리 | 4c42900 |
| ai-contract-risk-reviewer | '법제처에서 보기' 링크 열림 처리 | d05467f |

- 앱: https://ai-contract-risk-reviewer.vercel.app/forms
- 서버에서 '주택임대차', '표준계약서' 검색이 실제로 결과를 돌려주는 것까지 확인했습니다.

미확인: 폰에서 HWP·PDF 내려받기와 '법제처에서 보기' 열림은 폰에서만 확인할 수 있습니다.
