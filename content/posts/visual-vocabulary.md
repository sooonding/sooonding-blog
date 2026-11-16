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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ea795379-628e-43e5-b189-9210289b6f7e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664EY4AHOI%2F20261116%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261116T050046Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDsRBlayujGc6lKlyKwBqo338wTEcBvyVCIGUqP%2FAsKvgIgFq0jIhIMGx%2FHrelid7VbSKO5Rjx7%2FaZiXFih%2Bk2bHzoqiAQIxP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDHfjJ9z2ISvcstsc4yrcA8FKNbugXzO0E%2FK1YNlywI9EyBPnFxS7pcq0jsq2XhFbwkwBRrFpWy9w%2FhZ3ytw35Lf2I0FeA5amKuUb9nE3Lg8jj4swVcMdoFntkgtfCxlDPOvsDzp8qJvjRPE3EyHlgMNZle3st2PhFjB3wV2uy3JGXAgFMsEIw1tSzY5XhjROlM7LDSIMjW3WVnlMSS1EQ3o8N4hd1ELvs%2FYQGQPiZHTHY4e0Q%2FPynekWtZ1DGYug1kqhzfU5hVnDSeN%2B3SZT%2BITd2l7DcJ8rbZ7u9IefE658AxFTJZbbODhTLXW9nHi3cgk4vRv6oN7CZe%2BVo0yM%2FIWbOJk2lVIcB0j55o%2FS1mf1qkOFH5%2FUwPldDv6q%2F%2BuJdnvYCxS%2BRp9hJ3YLWl5po4JPbPtgqEFytWBFtfL69mbZsHfdY6dZM%2FnKSNJK9tmpSNvTDmv2KyMhyub%2Fd%2BcgkVY6oCR%2F5eXd3pFad802p8yZ8dmb%2F3JBe1xyAG2F%2BL3vrs4rHl5usirIXfdaKGj%2BxchQIOsfQMjD4eUlA4B%2FmWhn5rE8mOMkHu20DiDut92onH5ziLdVFJGllD3NgubVlL14RyQGPgXz4XCoqBl5Xz7koFFoX5cQgatMF2cxPuWy3ivBI4WdVSKRGeBRMNno6dcGOqUBehBdDhJJR4YtPnvhZYDD1QKzew7FzpC516YprTbwv49fOz2WVFnJci6uYqEp%2B2kLiOJIgrzVdLjSc8UwaLqAbGz%2FGEBBGzO8EnDkDFE2y87Bk9HxlfVVwYZNfPTfW95PeEqF2%2Bfj5sH9XjXP%2FvfQ3xBhzq2eD63gqOIrNyIs0nQXGE%2BrGhD2EjNj0weq5m6B97mgpbRnuUc2UvLnfAh8DNjNcs5i&X-Amz-Signature=f3b8ad9c584be76502409a63a35e4573ab0d3a8856b9f3a937060fa45f2d520b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


### 선정 이유


단순한 시각화 예시가 아닌, **실제 업무에서 매일 사용되는 실용적 도구라고 생각되었다.** 300만 회 이상의 조회수와 댓글에서 실무에서 적용을 많이 했다는 글이 많다.


학습에 있어서도 모든 레벨(초보~실무자)까지 모든 레벨에서 활용가능한 포괄성을 지니고 있다. 


### 주요 추가 분석

- **Sankey Diagram**: `MAKELINE()` 함수를 이용한 flow 시각화
- **Dashboard Actions**: Filter, Highlight, URL, Parameter Actions
- **Violin Plot**: `MAKEPOINT()` 함수와 밀도 계산을 통한 커스텀 폴리곤 사용
