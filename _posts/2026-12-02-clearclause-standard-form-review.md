---
title: "2026-12-02 ClearClause 표준계약서 바로 검토"
layout: post
date: 2026-12-02 14:46:09 +0900
---

한 줄 요약: 양식 탭에서 찾은 표준계약서를 내려받지 않고 [이 서식 검토하기] 한 번으로 바로 검토합니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| ai-contract-risk-reviewer | 법제처 파일 중계, 한글(HWP·HWPX) 글자 꺼내기, PDF는 폰에서 추출, 카드에 검토 버튼 | 729bb0f |
| ai-contract-risk-reviewer | README에 양식 탭 설명 | f0e3d5b |

- 서버에서 확인: 용역표준계약서(한글 986자), 대중문화예술인 출연표준계약서(한글 7,573자, 제1조~제12조) 글자 꺼내기 성공. PDF 중계도 정상.
- 앱: https://ai-contract-risk-reviewer.vercel.app/forms

미확인: 폰에서 버튼을 눌러 결과 화면까지 가는 실제 흐름(가짜 응답으로는 확인함).
