---
title: "2026-12-01 Stock Compass AI — 실제 주식 가격 API 연동"
layout: post
date: 2026-12-01 01:27:15 +0900
---

Stock Compass AI에 실제 주식 가격 API를 연동했다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [stock-compass-ai](https://github.com/jeong-jihyun/stock-compass-ai) | 실제 주식 가격 API 연동 | `07360da` |

## 연동 방식

| 종목 | API | 비고 |
|---|---|---|
| 미국 주식 (NVDA, AAPL, TSLA, QQQ) | Yahoo Finance (비공식) + allorigins CORS 프록시 | 무료·인증 불필요 |
| 암호화폐 (BTC) | 업비트 Public API | 무료·인증 불필요 |
| 한국 주식 (KR) + KODEX200 | 시뮬레이션 유지 | 무료 무인증 API 없음 |

## 갱신 주기

- 앱 로딩 시 실제 가격 즉시 반영
- 30초마다 실제 API 호출로 갱신
- 4~5초마다 소폭 랜덤 변동 (실제 갱신 사이 보간)

## 배포

- **Vercel**: [stock-compass-ai-jeong-jihyuns-projects.vercel.app](https://stock-compass-ai-jeong-jihyuns-projects.vercel.app)
