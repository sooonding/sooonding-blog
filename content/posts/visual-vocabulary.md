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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ea795379-628e-43e5-b189-9210289b6f7e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VP3AYZJH%2F20261119%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261119T060933Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEUaCXVzLXdlc3QtMiJGMEQCIHAfChqpCrL8eDuAdSTzYkeq4Crmem%2FIi0zsTalKvs92AiAPj8kjpbkmK%2BLxp7h1KXhGSJHci%2BFmBFqb%2FwU048wcwCr%2FAwgOEAAaDDYzNzQyMzE4MzgwNSIMUG69xhFZ8K441OljKtwDBOpqEaxzZvG0Dexz2RE9YZr2Cjfl9Tim%2BqwWYhFWYisKEbYHjN9gK6jnKGRRN6fk2WKish7sWzaIFQrGjfZmiPKLjgcSUCW4OszJiLLwzh3LirDhX%2B4Rof7F9H4h1LKQwV2yx2PrvLhTklMddQVo9LpHsV0wF0EtNznzndXhKY0BkgpfU01jG5Bwt4gRG52pl9yX1%2F2MnZlwN%2ByLTjUjn5yxJ6pZuxvpnSep%2BFbRu%2BMhClBek7UZgs0cpH6C9eWHfrKbbv0LG4Lr5Gf3XH64beHvJWQWmQJ2zQo5FzzxDnvJG6kYk9NjaBgLM%2B4TPRjBr39GGGeLnD5vcrThsOQVpQ9ZSOMLRoeQgC28jbvDvlAGULvt7oAhdkMi4yHAqsd0pD2nEK8yAaEmrLPUIwroC1r3ibvP2sTP3PQealX8KlImjvnHzUdcECThmEOeQi2im3EN4CGT1KdcfsBpJeYHQ%2Bkf8jrOb1MQAYp8y7OED7TzbncDzoerrOVNarx6hmR1gBWYqVln%2Bdgb760IB7etwHW11P05wxHW6hP94ZkBVozDfjiSSgFN9SQbrsxImojrc%2FENDp2AanDeyWQko1n0MBJRYOz9%2FQiomdYgCB1IBRIX2i62xz2gyn00hREwvoz61wY6pgGBM18x2DpkZjfunT25eqpSdCSETHtzcbQf0Lj520FBAEmzu4TN3UTLvt%2FPuBm5LPjVFdSEf5ClGnP%2FsMP76XA20Gf%2Bu9zywiRx%2FFUxgvJu%2Bwe11dxTiTe4r8rVEHwtC%2FgHK4PTOcY%2BujkgtxBMtAKr0qYzIzryd8k3DEJKTLOTjNVS4GCyzxkwevg3xXReSDese7u5y87EF9mIZ8AitS7Ve9I3GL9F&X-Amz-Signature=bc072c32e1349e0322882cd8b40a87d5c15bd6c02dc20f9b13ac4e8b3cf4238d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


### 선정 이유


단순한 시각화 예시가 아닌, **실제 업무에서 매일 사용되는 실용적 도구라고 생각되었다.** 300만 회 이상의 조회수와 댓글에서 실무에서 적용을 많이 했다는 글이 많다.


학습에 있어서도 모든 레벨(초보~실무자)까지 모든 레벨에서 활용가능한 포괄성을 지니고 있다. 


### 주요 추가 분석

- **Sankey Diagram**: `MAKELINE()` 함수를 이용한 flow 시각화
- **Dashboard Actions**: Filter, Highlight, URL, Parameter Actions
- **Violin Plot**: `MAKEPOINT()` 함수와 밀도 계산을 통한 커스텀 폴리곤 사용
