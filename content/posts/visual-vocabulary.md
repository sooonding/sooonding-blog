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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ea795379-628e-43e5-b189-9210289b6f7e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QDJ5LFKG%2F20261109%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261109T045402Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFUaCXVzLXdlc3QtMiJHMEUCIBEKpiNQcUchn%2Bo3cfpObcKWxcp35Sdtxbd%2Fd%2FwdSB%2FUAiEAyfduDdDP60y0jR1UL1hkMLiSvMsCIEPNMm05DWDBgTcq%2FwMIHRAAGgw2Mzc0MjMxODM4MDUiDOk%2BQepmyMeWeXGaUCrcAylZaxtqKK10TmWan2pC1BBL%2Fdja9cao4dR7FGsR6le7eZYIbqa0QMmFW8nhMqS%2B4OeHHFxYaZp2yIML8sOoRWorcZKamffnoozQ06VUpLh1FsX4alvO9%2FijnP7BB16NC2He82ICmDNv4uhKnuaCfCtnY%2FPpYDemg16%2FLwZH6nNJSZiwQSekFV3Qg1bWEr54gMMwIc2jk8bEXuC%2BvndCvLX8EDgacEz8bot1xYJBQV1YHLFSc753SxyEymGGPJLw3ghdxT85OEGs3Wv75aaM%2FpRkDK4qYHQS54lHKDA06bh%2BeTDTKaTKYE413RLgWstn8ek17Sec9e%2BAGceJvXIOTJsSK86JBCfacbX4MY19mKQzNKcCj%2BykgzeskVR8tMWUvPXViP%2FBM0H47pLlJEg%2FDK5rDsXsBaP1uGpCGUdHRUXHXNAx7qVPq82KLS3wkiZkApgtqK50YJsMGKPqF7VLWRjAVpQurmL0LZOCU4rESDDGYziUF3MmjrzSTG6NvT3dG6umkyZTErwOO6nqJWQG5sE3nuBnMKMogGzam72P9pdBubiMJf%2Fej3tKWJTcXSN6mlX53650gNOYU%2FLY6zWZTpsbWfsoMi1GSWuTPIPzNmrJAGtlzlnD%2FnB%2B6JhUMIOUxdcGOqUBTVQsZR0l40BeA3x%2FRmEUXcWcnH7X1wYZWzLLwTPsxbpR%2Ff8CC9gH01N87edgNCWkgl5Got7LV2EJeTGqpWfhqel2TPf%2FskNxiogY5bBfiQA%2FYoPmYJF1juHHhra5ZD2dKDT5pFQUDRU9w9GLkM6yD%2BtlK%2BaS7r68QlvfaBFlUflH4TTiZERB%2FPrNXyUD6Q6PH0segODvkQ6SjI57ZTLqjihhLInp&X-Amz-Signature=59c05e906685886453147ecdb0483fcf6a618175ee8f279444e97d9e3c4cfd3d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


### 선정 이유


단순한 시각화 예시가 아닌, **실제 업무에서 매일 사용되는 실용적 도구라고 생각되었다.** 300만 회 이상의 조회수와 댓글에서 실무에서 적용을 많이 했다는 글이 많다.


학습에 있어서도 모든 레벨(초보~실무자)까지 모든 레벨에서 활용가능한 포괄성을 지니고 있다. 


### 주요 추가 분석

- **Sankey Diagram**: `MAKELINE()` 함수를 이용한 flow 시각화
- **Dashboard Actions**: Filter, Highlight, URL, Parameter Actions
- **Violin Plot**: `MAKEPOINT()` 함수와 밀도 계산을 통한 커스텀 폴리곤 사용
