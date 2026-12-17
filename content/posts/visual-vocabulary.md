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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ea795379-628e-43e5-b189-9210289b6f7e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YZQIZZCL%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T045022Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDmyGUduaaLwx0ZR7KzY240rJfNXPSTeTCO3sRFNmn05gIgGOdTeNdXphE7NNYQ640hVvBIP6%2BO5Y7DLZ0x46JElbIqiAQIrP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKyuCSltAbHZ7BTYwCrcA5K7dyWy8a4ukGHKfL8zDmv0qeLp4251posbJEfrt4AFGI3JgwczCbvLLq%2BxweZfZNp9X%2BQ6zgZvXc3lPRXjCe0BexD2GIk8Ti7kfdC%2F%2FgNes6ocIdIU1l%2F6yc7lf2gf6jqzEjVeomfp4qYwIiaWVpqqUdzUX7n%2Bwl35yxhDhORtB%2F1iER4n604FcFGOCFR8eN0gxhHQD8WoEUryX1%2FQoZ7Ev4yI1akKphGyCy6EyXVVSgdaYFv44XrWKBKgmUfaIkqIFw4pUzM45ddJqJCDOS0UsF3IK1PeIYZnF6WK3fznEMrzQThGvBjGzgMYtvmTiKac1ZWG%2BU81zfFiNGuraxxy4qrpQ4KU2yWHljNZqicXbs%2F4v%2FUyZkkRXEj6K7MKEoCIHGEn5BH91OQJTIVA3C%2BxQ%2BVheY9r000NPaPwpSgWw3fFRv9jmXG0TrtJs3s9Oe0hLE43pqZCdWr9IjWH1kil9heHAC59h064OohKb4Aqml0OzG7ok3znvh1Y99S5INucnWoCGykBHnQlSrqvCBWWFMk40ataQ9KOmlsF%2F6OCC37vhbnrthM5tbdh033rf3BWr0YoMAXYc3HNwqfJIafArzdjX1pUywFP15%2Biso3LXapDqQ4rkmWi2cPQMJ24jdkGOqUBAkccmsFM2uLCYeD%2FzbDELqyiMR%2Bcw88F19SLVBBpdoHIy7c3cbrrvVfOOPdeBX6aLv1g8C1npKwCP%2FkGMGPxucEEgcfo6%2FT9FPKzb%2B8JfgFxntwdIfdoAIARa0e1zRLvxFL1eb363LniHblH2Y7oe6oB5nCkh1i9IRvWIjcA9lwo49D3NVJ1zpXD1t1BRkW1J5khwhE%2FHLAv6caXFZYIIEcBRcKF&X-Amz-Signature=6a93a767ba97a304fa6cbea952eb4e4699d4c671ff03cf7434ee720e78101f47&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4893a7fd2da5f6ec&x-notion-source=api)


### 선정 이유


단순한 시각화 예시가 아닌, **실제 업무에서 매일 사용되는 실용적 도구라고 생각되었다.** 300만 회 이상의 조회수와 댓글에서 실무에서 적용을 많이 했다는 글이 많다.


학습에 있어서도 모든 레벨(초보~실무자)까지 모든 레벨에서 활용가능한 포괄성을 지니고 있다. 


### 주요 추가 분석

- **Sankey Diagram**: `MAKELINE()` 함수를 이용한 flow 시각화
- **Dashboard Actions**: Filter, Highlight, URL, Parameter Actions
- **Violin Plot**: `MAKEPOINT()` 함수와 밀도 계산을 통한 커스텀 폴리곤 사용
