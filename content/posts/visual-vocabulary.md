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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ea795379-628e-43e5-b189-9210289b6f7e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46646BMZARK%2F20261126%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261126T070324Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIE5AaeIuy0azNRyxiYveZD%2Bq9Yfj1TV8kh0YuNjrk1fnAiA27WY%2B9EI7PLL6VICEVhIYR7JqjKRASsDl%2FAPV5fBQFyqIBAi1%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNiYkL%2Fwe9xIy2OSwKtwDeBxgcja3HrUmvHa%2FVN9BXGRy9LipHbp1IeutoKPW4e4uDW%2FE%2Fge5sTczm1DNj3d6FZ%2FkgFe2auHEkB9YGegTcB7X5oZG4ba0wRgFuUpqFzRarL%2FT0AsyWEzCwwi9N5dNz2wZteeUzewfgl6r25fr3HNyJr%2BFpGgRDT8QKAWPDMTDT8yEylvrL17vQ%2FOCWIbRY0onbObWZExv9%2FakrNzh4lAldOfZZl7SRq8SXSX2VU%2FyAzO4YRQk2%2FhmmwufoS885mkOtag3XFtNolcXNm%2BdlcQPMBIWU2dYyY3gtSwsaqw0pk62GaqjiKRtNj%2BPcTOAq5g71rH2s46IRCXdVanO56LAYqhEtOLMfTiBzG3PIeB92nW36aezdTIp4dcMWyYwKM%2Fe1UQV7BInzR5RKP7rz5gEcynrZUVISgBbqT32ULzYxsODoPJ9bs23xcW7mWjHmp582WRNrfNJMtRzGw5c6lP98qwOJgTgtHJv%2BwMLv2osf9q8wu%2B%2BW3SNzs47lSBvWb7SNyODZZIpN%2F9Y0c8lVs2Zc4dS6DBAhxJjfthZYY5xSk%2FwUyUeDXdDaYl4jHP0wWeKCNfv24aShMxLayDBMffFGmRsjmv%2FdfXF7oYEBRWdeI1XdE1JpKsiJ8QwxvCe2AY6pgFo%2BWUtA0BdKHAsjd0kGPZ4u%2Fm3jcYBFtEXob5L35g%2BIMoPKjVcH%2FXaAPP0bplQLtCh9qBhv0lkJXwk4hyyNdeUretKdhsSP9WzWMd7HimyGoJ0MtLWII5X5rD7yN4k3B2d%2FQwCEMUMi44c0QXsMgll38k0Zv%2F9gDq%2FQM4bhVlSxv%2FWlHlecwySdwK4eFbeyJybhF2k8rJPFwpSadU0X2Z5o0rSrIAd&X-Amz-Signature=39f9084502e2edb2ae7440ce9bd079e527d724aebb9b4641edca1c87262665a4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


### 선정 이유


단순한 시각화 예시가 아닌, **실제 업무에서 매일 사용되는 실용적 도구라고 생각되었다.** 300만 회 이상의 조회수와 댓글에서 실무에서 적용을 많이 했다는 글이 많다.


학습에 있어서도 모든 레벨(초보~실무자)까지 모든 레벨에서 활용가능한 포괄성을 지니고 있다. 


### 주요 추가 분석

- **Sankey Diagram**: `MAKELINE()` 함수를 이용한 flow 시각화
- **Dashboard Actions**: Filter, Highlight, URL, Parameter Actions
- **Violin Plot**: `MAKEPOINT()` 함수와 밀도 계산을 통한 커스텀 폴리곤 사용
