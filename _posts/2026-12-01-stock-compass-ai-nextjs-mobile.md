---
title: "2026-12-01 Stock Compass AI — Next.js 모바일웹 구조 개편"
layout: post
date: 2026-12-01 00:49:11 +0900
---

Stock Compass AI 프로젝트를 Next.js 16 App Router 기반 모바일웹으로 전면 개편하고 Vercel에 배포했다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [stock-compass-ai](https://github.com/jeong-jihyun/stock-compass-ai) | Next.js 16 모바일웹 구조 개편 | `964dd69` |

## 주요 변경사항

| 항목 | 내용 |
|---|---|
| 프레임워크 | Next.js 16 App Router (JSX, `"use client"`) |
| 레이아웃 | 모바일 최적화 (`max-width: 430px`, `100dvh`, 하단 탭 네비게이션) |
| 테마 | 다크 사이버펑크 (`#06090f` 배경, `#00c8f0` 액센트) |
| API 키 보안 | `sessionStorage` 보관, 외부 미전송 |
| 모델 | Claude API `claude-sonnet-4-20250514` 직접 호출 |

## 탭 구성

| 탭 | 기능 |
|---|---|
| 🧭 나침반 | 종목별 AI 분석 (10개 종목, 시장 필터) |
| 💹 모의투자 | SVG 스파크라인 미니차트, 1,000만원 가상 투자 |
| 📰 뉴스분석 | 감성 점수 바 (-100~+100), Claude·네이버 API 선택 |
| 📚 학습 | 7단계 커리큘럼 + 단계별 퀴즈 |

## 배포

- **Vercel**: [stock-compass-ai-jeong-jihyuns-projects.vercel.app](https://stock-compass-ai-jeong-jihyuns-projects.vercel.app)
- **브랜치**: `nextjs-mobile` → `main` 머지
