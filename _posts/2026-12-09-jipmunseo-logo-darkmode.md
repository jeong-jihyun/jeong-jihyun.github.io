---
title: "집문서: 새 로고, 알림 버튼 제거, 다크 모드 색 고정"
date: 2026-12-09 00:48:29 +0900
categories: [집문서]
---

한 줄 요약: 로고를 서류+집 아이콘으로 바꾸고, 기능 없던 종(알림) 버튼을 뺐습니다. 폰이 다크 모드여도 화면이 밝은 색으로 나오게 고정했습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| ai-realestate-contract-explainer | 다크 모드에서 색이 어둡게 바뀌던 문제 고정 | 2795123 |
| ai-realestate-contract-explainer | 서류+집 로고, 탭 아이콘, 종 버튼 제거 | 61024be |

확인 링크: https://ai-realestate-contract-explainer.vercel.app

- 확인한 것: 폰(412px)·PC(1280px) 위쪽 화면, 다크 모드 흉내에서 밝은 색 유지
- 미확인: 실제 폰에서 탭 아이콘 표시, 삼성 인터넷 강제 다크 모드

| ai-realestate-contract-explainer | 아래 탭 선택 표시를 은은한 노란색으로, 글자까지 감싸게 | 2b9e3ba |
| ai-realestate-contract-explainer | 꼭 읽어 주세요 상자를 탭과 같은 노란색으로 | 41589ed |
| ai-realestate-contract-explainer | 캡처 이미지 붙여넣기(버튼·입력칸) 지원 | 1e0c872 |
| ai-realestate-contract-explainer | 작은 캡처 OCR 개선(확대·빨간 표시 제거), 갑구·을구 제목 인식 강화 | 33fa58a |
