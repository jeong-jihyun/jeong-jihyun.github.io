---
title: "2026-12-28 레이어공작실 1단계: 모델 버전 관리와 3D 보기"
layout: post
date: 2026-12-28 21:09:04 +0900
---

3D 프린팅 모델 관리 앱 **레이어공작실**의 1단계를 공개했습니다. STL·3MF·OBJ 파일을 넣으면 3D로 돌려 보고 크기와 예상 무게를 바로 알 수 있습니다.

바로 써 보기: [layer-works-xi.vercel.app](https://layer-works-xi.vercel.app) (로그인 없음)

| 저장소 | 바뀐 내용 | 커밋 |
|---|---|---|
| [3d-printing-model-subscription](https://github.com/jeong-jihyun/3d-printing-model-subscription) | 화면 틀, 모델·버전 관리, 3D 보기 | ea8c670 |
| 같은 저장소 | 3D를 못 그리는 기기에서는 사진으로 표시 | 2bd566f |
| [personal-project-portfolio](https://github.com/jeong-jihyun/personal-project-portfolio) | 레이어공작실 프로젝트와 화면 사진 등록 | 81b6a96 |

## 이렇게 씁니다

- 파일을 넣으면 크기, 부피, 예상 무게가 나옵니다. STEP 파일은 이름만 기록합니다.
- 새 버전을 만들면 예전 버전과 겹쳐서 달라진 곳을 봅니다.
- 내 프린터 베드에 들어가는지, 막히지 않은 모서리가 있는지 알려 줍니다.

## 만들면서 배운 것

3D를 못 그리는 브라우저로 열어 보니 홈 그림 자리가 비어 있었습니다. 지금은 그런 기기에서 모델 사진이 대신 나옵니다.

## 아직 안 되는 것

- 시험 출력 기록은 2단계에서 만듭니다.
- 자료는 쓰는 기기에만 저장됩니다. 로그인 저장은 3단계에서 붙입니다.
- 미확인: 폰 기종별 3D 부드러움과 발열
