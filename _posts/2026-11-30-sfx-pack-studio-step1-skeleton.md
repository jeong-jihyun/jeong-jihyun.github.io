---
title: "2026-11-30 효과음 팩 빌더(SoundPack) 1단계: 화면 뼈대와 보라 디자인"
layout: post
date: 2026-11-30 20:17:13 +0900
---

**한 줄 요약:** 효과음 팩 빌더(PRJ-0004)를 모바일 웹앱으로 만드는 10단계 중 1단계로, 화면 뼈대와 시안 이미지의 보라 디자인을 적용했습니다.

- 저장소: [sfx-pack-studio](https://github.com/jeong-jihyun/sfx-pack-studio)
- 화면: [sfx-pack-studio.vercel.app](https://sfx-pack-studio.vercel.app)
- 원본 설계 문서: [sfx-sound-pack-store/docs](https://github.com/jeong-jihyun/sfx-sound-pack-store/tree/main/docs)

| 커밋 | 바뀐 내용 |
|---|---|
| f9c3ccf | 웹(Next.js) 뼈대, 하단 탭 5개, 서버(FastAPI) 상태 확인 API, 기존 sfx_builder 이식 |
| 7d0305e | 시안 이미지(보라 그라데이션) 디자인 적용, 시작 화면 추가 |
| c0f22d1 | 시작 화면 물결을 화면 하단까지 꽉 채움 |

## 정한 것
| 항목 | 결정 |
|---|---|
| 구조 | 화면은 Vercel, 소리 변환은 Render 무료 서버(Python + ffmpeg) |
| 파일 보관 | 결과를 내려받으면 즉시 삭제 (보관 없음) |
| 단계 순서 | 변환 엔진을 2단계로 당겨 가장 어려운 부분부터 검증 |
| 마켓 업로드 | 자동 로그인·자동 업로드 없음, 사람이 직접 |

## 미확인
- 아이폰 하단 여백(홈 바)과 터치 느낌은 실제 폰에서만 확인 가능
- 실제 소리 변환은 아직 연결 전 (2단계에서 연결)
