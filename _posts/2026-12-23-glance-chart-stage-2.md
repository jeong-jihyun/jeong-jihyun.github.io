---
title: "2026-12-23 '한눈' 2단계: 차트 13종, 오해를 부르는 차트 경고, 엑셀·JSON·XML 읽기"
layout: post
date: 2026-12-23 20:55:51 +0900
---

표를 붙이면 차트가 되는 웹앱 '한눈'의 2단계를 마쳤습니다. 이제 차트를 고치고 이미지로 내려받을 수 있습니다.

써 보기: <https://glance-chart.vercel.app>

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [ai-chart-embed-widget](https://github.com/jeong-jihyun/ai-chart-embed-widget) | 제목·설명·색·세로축 편집, 제목 초안, 오해 경고와 고치기, PNG | f79d49f |
| 〃 | JSON과 XML 읽기 | 2e99ffb |
| 〃 | 누적 막대, 산점도, 히트맵 등 차트 9종 추가, 엑셀 파일 읽기 | 3b50cab |
| [personal-project-portfolio](https://github.com/jeong-jihyun/personal-project-portfolio) | 개요를 고정하면 동기화가 덮어쓰지 않게 함 | c1640cf |

**오해를 부르는 차트란?** 막대를 0이 아닌 값에서 시작하면 5배 차이가 56배처럼 보일 수 있습니다. 이런 경우 실제 배율을 알려 주고 한 번에 고칠 수 있게 했습니다.

**확인한 것**

- 계산 시험 28개 통과, 테스트 파일 19개를 폰·폴드·PC 폭에서 열어 봄

**미확인**

- AI 제목 초안(무료 AI 키 연결 전), 병합된 셀이 많은 실제 업무용 엑셀

다음 단계는 로그인과 서버 저장입니다.
