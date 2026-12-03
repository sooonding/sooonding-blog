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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ea795379-628e-43e5-b189-9210289b6f7e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665TF4H34Y%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T235822Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCG433zLr%2FJQuhpuawzJ6mzXVB6LVmpQu4N%2BWDRjFCM0QIgaxrDVYXh1N3Acja4MJBmTY6XwqisukR1LdiYLGsu%2Bisq%2FwMIbxAAGgw2Mzc0MjMxODM4MDUiDBqDh0BEy5aK43%2FZpyrcA9dPtSw5IP9IvenyYGrEd%2FRqIaiGmHYBK0xMaRrtUPm6n73YmGC2nx9Wv50pWeL6rApIKtjX3umcbeKQdqBMPwva3MQCSQUuyi7OBPsOZSgJFrztibynC2E4IlJiAFakp%2B5%2BPbD9UjV969lxoEIcE%2FeWHSFU7r08I%2BjzP1mW6I0A7THouvBqzUo%2F7peZPn8nhrlVHpXq4WWyr5grrrpOI3xFQC5tLVT2boE6KYgm%2BqrSr0po9GixHLj4u22GDxZi1wG%2BzOijdJMz6tD%2FbLuyDTwNvVko0udBlJu1FgA4UDjcnQu%2BQxRFP%2FdYpY%2F9oZXFAafo5pcAeRVyosMnC9yOL%2BMhJJRsihPEQ3v49hY0JvhuCHO6mG0PqXn9AHFbSWEQqUoTJwLSFcW4gCZK3lKVSKzbMzmn4yyIYUJ%2Ba3bh2XHq1Px8aegP%2FTYXctKkx%2F29LC3yW7mWcdNQDhSRB%2BtF%2BsJ%2BuCbFlecAqXYnqAuvUXaGDvE2xpYfZ1P5FEB3jyeYeGFgPtO8UmB3gH%2BQZvY3jNYXoIWAOC%2BoGzYUJVoOVsqTSCi9gPKiggDwa%2BnwfdvcjRB26KvyO%2Fq7P8lpWJJwYeGGpIlSXLW867sg3mPCheOahXWs6l2Y%2F2vKBBpuMKzmx9gGOqUB6ranVg0wZqR1wkitFgE%2Fx33UQQKlZ0BabuWMNp5Ab5%2FYKZAFFa%2Bh8lIngzjarA32vkDFYoBwhu9DxxmwV3GSBl3tqwPXi6%2FPgi%2Fv0lhU5CJngoDQH9XaFNlHW%2FemjdYNrF0tF%2BQc%2BEWGfVONnr6NXrIwImokhG0hTtdhWU0D3xtmpTG2OXfatvXDTfjYrU%2B1AxrVUGOFGSGkmC43SEJnVAgHvN06&X-Amz-Signature=085ec5ece775100abc80ea9665eea054ccb62af543e77dbff74cd7e43ebf853c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


### 선정 이유


단순한 시각화 예시가 아닌, **실제 업무에서 매일 사용되는 실용적 도구라고 생각되었다.** 300만 회 이상의 조회수와 댓글에서 실무에서 적용을 많이 했다는 글이 많다.


학습에 있어서도 모든 레벨(초보~실무자)까지 모든 레벨에서 활용가능한 포괄성을 지니고 있다. 


### 주요 추가 분석

- **Sankey Diagram**: `MAKELINE()` 함수를 이용한 flow 시각화
- **Dashboard Actions**: Filter, Highlight, URL, Parameter Actions
- **Violin Plot**: `MAKEPOINT()` 함수와 밀도 계산을 통한 커스텀 폴리곤 사용
