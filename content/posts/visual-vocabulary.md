---
title: "Tableau Public에서 인상적인 비즈니스 시각화 대시보드"
slug: "visual-vocabulary"
description: "Visual Vocabulary"
tags: ["데이터시각화"]
author: "seongjin jeon"
date: "2025-08-03"
modifiedDate: "2025-08-04T00:24:00.000Z"
notionId: "2459b006-ca58-80f3-ab41-ce3760c8c692"
---
[bookmark](https://public.tableau.com/app/profile/andy.kriebel/viz/VisualVocabulary/VisualVocabulary)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ea795379-628e-43e5-b189-9210289b6f7e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Z2Z4AITD%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T124259Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDq9%2BU2kXcSFk0CKbTODv51vELDjUn6BK48v62SbHXEmwIhAIx56n05MXULLAXMAlFJ0KABqulCg41wo3hqfcnXBDQdKv8DCGwQABoMNjM3NDIzMTgzODA1IgxaCOVD6gNJgX1rSzwq3ANMbxPGnjsLaV2E%2Bq9L6YooVMLvc9JrPmKTqU9dEYmX5s4kHMAGlcqRDnp8J8fVfbD5YzZcnw%2BYsGoU%2B%2B4xCtGjU5i56OkGY7kfGgF627uQyW8F2jhcXW0hngKJB5CcFIqfPqBtlQ%2FOHrfznYnDTw3iJXOLUqBan0PzBFMG6vrntYsypCTpBWaSiS8%2FpmKdl0bCdwmMn%2BeLfAq2AHHYqdEGR4iIwelSNuj2jddez1bBNVPUgEllFF6UwSJ7Q2jotvBPbDDR5qTOoyg5ooYfHBDm5gaRNsgTOpM1f9yyNV430FxNTWwiVTgaXANZGX5qK3sFnQ2yyV%2Fl%2FupUKwH96k%2FecfOB1mYjWs%2FlF54N0ZUOTpKV0dJFzCwmokoCMQfrr7kc7gwLyVzZJDOIyjL8F5KYQB5045IzqtKvyFs%2FDDp%2B%2BmXNoBYGmeg0humwcH3f0%2BFztfjzMEMS4r0KQHytJjq6C1pYauL9nRMKdn0lehs0kWytEq3SqQ3rKJ8kguaxTuK4qwvLAAKHlZmmYR54PXcTH%2FgFcfuqxqP%2FVyw9mT7vwxKJWy7bQlBAtR1Vy9F%2BqQ5GbiBX%2BezZc45q0ZaxCKu596Rd4O1igBkqvdkHuJl6uyFv09Z8UOZ%2FNaX0OjC9l%2F%2FYBjqkAZiLIeW8orjHK%2Fj76ERAX%2Fye3leDS%2FG47GfJFP63ANVPjFH5DMJ1Rde4RY08dsCIWDUL7vZWxSb%2FD0d2z%2B3OejJBZjYuZHexIR%2BzV7hW%2BtekqSmENj%2FeNylpfzwuIHpX8iK1wRCdMOLCI%2B3YCFRvUpy6F9%2F%2Fp81KLHFDRWFgs%2FsjYoMtQw1fjzxs0Hmrwd1SEZro9zv96iWaB1m2k%2FiUNo%2F2Nrjw&X-Amz-Signature=d176ffd1dae356b42045f768360ea6c34623ccad392743620c96606214b722c2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=085f43d99e5ca476&x-notion-source=api)


### 선정 이유


단순한 시각화 예시가 아닌, **실제 업무에서 매일 사용되는 실용적 도구라고 생각되었다.** 300만 회 이상의 조회수와 댓글에서 실무에서 적용을 많이 했다는 글이 많다.


학습에 있어서도 모든 레벨(초보~실무자)까지 모든 레벨에서 활용가능한 포괄성을 지니고 있다. 


### 주요 추가 분석

- **Sankey Diagram**: `MAKELINE()` 함수를 이용한 flow 시각화
- **Dashboard Actions**: Filter, Highlight, URL, Parameter Actions
- **Violin Plot**: `MAKEPOINT()` 함수와 밀도 계산을 통한 커스텀 폴리곤 사용
