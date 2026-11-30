---
title: "2026-12-01 Stock Compass AI — 원래 React 앱 기반 Next.js 전면 재변환"
layout: post
date: 2026-12-01 01:12:27 +0900
---

Stock Compass AI를 원래 React 앱의 기능·로직·데이터를 100% 살려 Next.js 모바일웹으로 전면 재변환했다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [stock-compass-ai](https://github.com/jeong-jihyun/stock-compass-ai) | 원래 React 앱 기반 Next.js 전면 재변환 | `047e8c1` |

## 주요 변경사항

### 🧭 나침반 탭 (`app/page.jsx`)

| 항목 | 내용 |
|---|---|
| 종목 | 삼성전자·SK하이닉스·카카오·현대차·NVIDIA·APPLE·TESLA·QQQ·KODEX200·비트코인 (10종목) |
| 시장 필터 | 전체 / 한국 / 미국 / ETF / 암호화폐 |
| AI 분석 | Claude API `claude-sonnet-4-20250514` 직접 호출 |
| 뉴스 감성 | SentiMeter 게이지 (-100~+100), 호재/악재/중립 |
| API 설정 | Claude·네이버 모드 선택, 연결 테스트 |
| 가격 변동 | 4초마다 ±0.7% 자동 변동 |
| 가상투자 | 1,000만원 시작, 매수/매도 + AI 코치 반응 |

### 💹 모의투자 탭 (`app/simulator/page.jsx`)

| 항목 | 내용 |
|---|---|
| 종목 | 10종목 (PER/PBR/ROE 지표 포함) |
| 미니차트 | Sparkline SVG (polyline + linearGradient, 최근 30개 추적) |
| 자산 배분 | AllocationBar (현금+종목별 비율 바 + 색상 범례) |
| 세그먼트 탭 | 🌐시장 / 💼보유 / 📋거래내역 |
| 종목 상세 | 스파크라인(120×48), PER/PBR/ROE 카드, 주문 패널 |
| AI 코치 | 플로팅 버튼 → 풀스크린 채팅, 퀵질문 버튼 4개 |
| 가격 변동 | 5초마다 ±0.7% 자동 변동 |

## 배포

- **Vercel**: [stock-compass-ai-jeong-jihyuns-projects.vercel.app](https://stock-compass-ai-jeong-jihyuns-projects.vercel.app)
