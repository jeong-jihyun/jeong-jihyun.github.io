---
title: "2026-12-29 물한잔 3~5단계: 설치, 알림, 백업까지 완성"
layout: post
date: 2026-12-29 22:05:27 +0900
---

물 마시기 기록·알림 앱 '물한잔'의 남은 단계를 모두 마쳤습니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [water-intake-tracker](https://github.com/jeong-jihyun/water-intake-tracker) | 3단계: 홈 화면 설치, 인터넷 없이 쓰기, 아이콘 길게 눌러 기록 | c82d48f |
| [water-intake-tracker](https://github.com/jeong-jihyun/water-intake-tracker) | 4·5단계: 앱을 닫아도 오는 알림, 알림에서 바로 기록, 백업과 불러오기 | 9f8a889 |
| [water-intake-tracker](https://github.com/jeong-jihyun/water-intake-tracker) | 알림을 켤 준비가 안 된 기기에서 이유를 알려 주기 | c90799a |

## 직접 써 보기

- 홈: <https://mul-hanjan.vercel.app>
- 알림: <https://mul-hanjan.vercel.app/settings#remind>
- 백업: <https://mul-hanjan.vercel.app/settings#backup>

## 확인한 것

- 마시면 그때부터 다시 세기, 정한 시간대 밖에는 보내지 않기, 목표를 채운 날은 쉬기
- 서버에는 알림 주소와 보낼 시각만 저장
- 백업을 두 번 불러와도 기록이 늘지 않음
- 폭 320·390·884·1440px에서 화면이 옆으로 넘치지 않음

## 미확인

- 실제 폰에서 앱을 닫고 알림 받기, 알림 버튼으로 기록하기, 홈 화면 설치
