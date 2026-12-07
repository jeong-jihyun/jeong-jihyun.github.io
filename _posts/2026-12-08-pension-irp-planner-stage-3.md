---
title: "2026-12-08 연금플랜(PRJ-0068) 웹앱 3단계 — 설계 입력 화면"
layout: post
date: 2026-12-08 06:54:37 +0900
---

**한 줄 요약:** 기본정보 → 연금 현황 → 은퇴 목표 3단계 입력 화면을 만들었습니다. 연금 계좌는 가진 것만 추가·삭제합니다.

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [pension-irp-contribution-planner](https://github.com/jeong-jihyun/pension-irp-contribution-planner/tree/main/web/app/plan) | 3스텝 입력, 필드별 오류 안내, 높은 수익률 확인, 이 기기 자동 임시저장, 계산 미리보기 | 25e87b4 |
| 〃 | 계좌 추가·삭제(연금저축·IRP·퇴직연금 DC/DB·기타), 예전 입력값 자동 변환 | 8361d51 |

- 확인: https://pension-irp-planner.vercel.app/plan (예시값 채우기 → 계산 시 1,615,309원)
- 확인한 것: 빈칸·나이 순서 오류, 계좌 합계, 파이썬과 같은 결과, 320·890px 가로 스크롤 없음
- 미확인: 실제 폰 키보드(숫자 키패드), DC 개인 추가납입 세액공제(6단계 예정)
