---
title: "2026-12-01 위키독스 PDF 변환기 웹 버전(Next.js) 추가"
layout: post
date: 2026-12-01 00:47:59 +0900
---
폰 브라우저에서도 쓸 수 있는 웹 버전을 만들어 Vercel에 올렸습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| wikidocs-book-to-pdf | web/ (Next.js) 추가, 서버 CORS 허용, Expo 웹 지원 | 21513b8 |

- 웹 주소: https://wikidocs-pdf-web.vercel.app
- 확인한 것: 가짜 위키독스 서버로 설정 → 변환 → 완성 → PDF 받기(7쪽) 폰 크기 화면 시험
- 미확인: 구글 로그인 팝업, Render 서버와의 실제 연결(CORS 반영하려면 Render 재배포 필요)
