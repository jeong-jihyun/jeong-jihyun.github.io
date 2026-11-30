---
title: "2026-12-01 Stock Compass AI — 가격 점프 방지 (부드러운 전환)"
layout: post
date: 2026-12-01 01:34:05 +0900
---

Stock Compass AI에서 실제 API 가격이 반영될 때 갑자기 튀는 문제를 수정했다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [stock-compass-ai](https://github.com/jeong-jihyun/stock-compass-ai) | 가격 점프 방지 — smoothTransition 로직 추가 | `e709058` |

## 문제

Yahoo Finance는 USD, 업비트는 KRW를 반환하는데 앱 초기값과 단위가 달라 API 연동 순간 가격이 크게 튀는 현상이 있었다.

## 해결

`smoothTransition` 함수로 목표가에 10단계에 걸쳐 서서히 근접하도록 수정했다.

| 조건 | 이동 속도 |
|---|---|
| 현재가와 목표가 차이 > 5% | 매 초 30%씩 근접 |
| 차이 ≤ 5% | 매 초 10%씩 근접 |

초기 로딩과 30초 주기 갱신 모두 이 함수를 경유한다. 나침반 탭·모의투자 탭 모두 적용.

## 배포

- **Vercel**: [stock-compass-ai-jeong-jihyuns-projects.vercel.app](https://stock-compass-ai-jeong-jihyuns-projects.vercel.app)
