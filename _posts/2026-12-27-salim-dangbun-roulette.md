---
title: "2026-12-27 살림당번 4단계: 누가 할지 룰렛으로 뽑기"
layout: post
date: 2026-12-27 13:26:09 +0900
---

장보기·집안일 앱 **살림당번**에 룰렛을 넣었습니다. 일 하나를 누가 할지 뽑고, 뽑힌 사람의 오늘 할 일로 바로 넣습니다.

바로 써 보기: [salim-dangbun.vercel.app/chores/spin](https://salim-dangbun.vercel.app/chores/spin)

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [family-shopping-chores-planner](https://github.com/jeong-jihyun/family-shopping-chores-planner) | 파스텔 룰렛 | bf920c6 |
| 같은 저장소 | 초대 이름 칸을 하나로, 같은 이름 허용 (main 반영) | 353ed54 |
| [personal-project-portfolio](https://github.com/jeong-jihyun/personal-project-portfolio) | 룰렛 소개와 화면 사진 갱신 | 1cae223 |

## 이렇게 씁니다

- 뽑을 일을 새로 적거나 집안일 목록에서 고르고, 함께 뽑을 사람을 고릅니다.
- 할 일에 넣기 전까지는 다시 돌릴 수 있습니다.
- 초대할 때는 내 이름만 적습니다. 받은 사람이 들어올 때 자기 이름을 적습니다.
- 같은 이름은 '엄마 2'처럼 번호를 붙여 받습니다.

## 만들면서 배운 것

룰렛은 멈춘 자리를 읽어 사람을 정하지 않습니다. 사람을 먼저 고르게 뽑고, 바늘이 그 칸에서 멈추도록 각도를 계산합니다. 그래서 보이는 결과와 저장되는 결과가 어긋나지 않습니다. 3명으로 3만 번 뽑아 각각 1만 번 안팎인 것도 확인했습니다.

## 남은 것

- 미확인: 폰마다 다른 공유 창과 문자 창, 네이버 로그인
- 4단계 나머지: 다음 주 나누기, 바꾸기 부탁, 장보기 부탁 링크
