---
title: "데이터 ERD 작성해보기"
slug: "code-erd1"
description: "ERD"
tags: ["sql", "DA"]
author: "seongjin jeon"
date: "2025-09-05"
modifiedDate: "2025-09-05T08:51:00.000Z"
notionId: "2659b006-ca58-801d-91cf-f361fc11f123"
---
Fandom-k(가제) 서비스의 디자인 화면을 분석하여 필요한 엔티티를 정의하고, 이들 간의 관계를 ERD로 작성해보았다.


### [과정]

1. 메모 ( ERD를 어떻게 그릴지 내 나름대로 툴을 정하여 이용 )
2. 데이터 명세서 정리 (개념적 모델링)
3. 최종 ERD 작성

### 메모


앱 디자인 화면을 보면서 핵심 기능들을 파악:

- 유저 : 유저 기본 정보(이름, 유저 이미지등)
- 아티스트 정보: 아티스트 프로필, 팀 정보
- 투표 시스템 : 크레딧을 이용한 투표 기능
- 조공 시스템 : 지하철 광고 및 다양한 프로젝트 지원
- 팔로우 기능 : 좋아하는 아티스트 팔로우

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/cf58a057-1d0c-4c87-9646-4c2a419ae386/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TCSCZOHJ%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T063216Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCTiamrbKUKy4gbGdJ40CXIKwu8lMUfq5u9C4j9cMirxAIgT5N0DCQklqETjwdKzadXR%2BU87Qe%2BVeHFvyIQ5EXlWysqiAQIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDOmFMZp6CIhLVrtD9SrcA5YTx1iVAC%2FPg4t6CIEGQy8FOhv1ONkwwMXDadyQc3dbchkckZDyyUvVq6L5ilbsFdnU9oQe4w7JYb%2FYciCDWFF9onIgITPV6G0UwzlF0FnfUGnSSrrmp%2BGgpWCqrgEeZUTep1mWNSWkb5Ty84yrhASN7ULnsQJ0DmNBDTlgFSHOTkB4PiWBBKEabLmZloMmSxdcOoPvDdFKQQi5QlpUI93CElVpwsmSLJS9ljXNHXxJnVYY8NplO9Y7SaIxCNnO98b7qE8%2F5ET%2B3gMI4I8rGP1dwC1KEtvgt%2FaIROdiewfun0fjb63CtymfVCU2mhWajw4R8NlQZcIyl8lEJ%2BZKFsdVnVeO2hwUp18NWawblbTkGDRfFLwWZGgSPcyDcTX58T729594CmD23XFTxE1I6C8APZ9dOeu7Dz%2FnYa9yz95WbpgaosO%2BmEsaFalXrU8jeoiksbTVeePI%2FaT955at%2FNB6OiUSt7xB8mpAz9MYkyfV0rDEAweF%2BnQYzu4nWA4N4syWGciNmQfJBZ4n9%2Bl9yVyW84y2BdRgxd7v8RrzmWmWvngGbnWHOrIfoM%2FcPKXNfpBLPeiGwP3e5GIrCjsy%2BLt4fKRyCBsEEMLDqP7OfBpsJm8JvxxciXZT49bKMNCb2dgGOqUB16p%2FYykjvNupNI7gfhAlauFEK%2BziG5DRSNjbT1Nb58HFurBtIhzfWMcKVu8pmxnMM4daI88GRyV9QoA4uJZDOco5%2BQ3jkjYimgEKzSKP30BpCf4GwqZJXEZ63fCQeAm7HwYqFOHkLJ%2F90DkJR%2F9JnS03fjCmxHqisFMMOgnZKYVJb38gCIifW9dwIFlrYK2ie0Jg2YtNqId8xuyGoWaAwxvVLFVd&X-Amz-Signature=3f54412dac092abce2d33fc08218b4dd5e3eae40b036786fda21550a3ddcdc8c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


### 데이터 명세서


    ![유저(사용자) 테이블 : 사용자 정보를 관리하는 테이블 username에 UNIQUE 제약조건을 추가하여 중복 가입 방지 프로필 이미지는 선택적 기입 가능하게 설계](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ac91cfb1-8136-4129-bfaf-c75363d81147/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZE73V3FC%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T063216Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC0cpMlBZfVQX%2FE%2BsuE0o29LYn3UGtOVzmT51c%2BIp3W6gIhAOEt8J17scIZi7Wz1%2FV8YIhDI49ZnkwmI5OBCtjRDllFKogECL7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwS9Z%2Fer6ZK28rNagMq3AP4eR3oV0bQIvB0lQr58lHIJUsNJDHQFIz6s96zA%2Fjt0k%2FdqRjeoQOW%2BTnprTOR27LnaNanMwncrVpG284JmGD4RSyXo%2BdDefix1R3pb7mYW3wfjXUk2DA9MxIYIIv8dxkIHirWkLjIgIg%2FzmMZoFy7MkKC%2Fb5QkhIJxhbJR12fgeQmiFmux3NDvPHcDUAcBU0rpITSwaAKR9DDyJly595BPThInORIGXozidV8Y0FHaO3tfRkrRe3AV6cXPusGipfitmzTIcm0uwkUvWt0Ql%2FsskUtot%2B69QQ%2F9vEJ8THUeHYYkzxlwxOnbLEgm%2FSE0jE2mBTgr1mRAq68JfrtUT1sw8RP1vDSBd1EiZEXCfv24u%2BvSbZRiM0AzXXx9jaMzjMtKFaPTamQU%2BhyxGXsrBJQuubf3kwJe6%2F3Y7af1FlADIK0KR88scT2sQxj6v8LunbRh5m31WJ62157%2BcorhaQPSJ0VzNU%2Fr0wmN3b4GyGAaBNE%2BJOwRX1rSq5NoYT9hodCKl8FPpBKJEIu1X1JeBSotF99a1wSd8eN5WbV5a7GFn9EfYOH8Achs1OMmJjkP0N%2B5kFBKzoG8Tx%2FgSwJudSqSbs19EY0cJBKR2KdLeMmb4C71Q3JJcGk%2FKsQTjDjldnYBjqkAXcFimas%2BV6xuxw4xxto6rhw5IbGsTZuPxXt%2Bql%2FzJihNMqntaqceViIFi5JJFG8BGUZDKj4F1VJzanyv%2Fy2HXVnhgsIOOuHVhPU7Q5%2BdwCwoXkB3Fr%2BjMIV42AKw6YHxjr%2FRqPN5H8TrFFx%2FmTrUcLwSP1Aunjg6chDy0a3wFdfK%2BrMrVrpxIpym53QtKA6X7CrUbborueUIyAF0m%2BHK9eVLo4u&X-Amz-Signature=6411fcc5d5bc01ac5ffb15dfd55adcd6c2c09cd53484f87119c4cab519029253&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![아티스트 테이블 artist_company는 NULL 허용 (독립 아티스트 고려), 데뷔일을 별도로 관리하여 연차별 분류 가능](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/9bdcd9f5-6777-4650-9389-febdfaae1a9c/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZE73V3FC%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T063216Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC0cpMlBZfVQX%2FE%2BsuE0o29LYn3UGtOVzmT51c%2BIp3W6gIhAOEt8J17scIZi7Wz1%2FV8YIhDI49ZnkwmI5OBCtjRDllFKogECL7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwS9Z%2Fer6ZK28rNagMq3AP4eR3oV0bQIvB0lQr58lHIJUsNJDHQFIz6s96zA%2Fjt0k%2FdqRjeoQOW%2BTnprTOR27LnaNanMwncrVpG284JmGD4RSyXo%2BdDefix1R3pb7mYW3wfjXUk2DA9MxIYIIv8dxkIHirWkLjIgIg%2FzmMZoFy7MkKC%2Fb5QkhIJxhbJR12fgeQmiFmux3NDvPHcDUAcBU0rpITSwaAKR9DDyJly595BPThInORIGXozidV8Y0FHaO3tfRkrRe3AV6cXPusGipfitmzTIcm0uwkUvWt0Ql%2FsskUtot%2B69QQ%2F9vEJ8THUeHYYkzxlwxOnbLEgm%2FSE0jE2mBTgr1mRAq68JfrtUT1sw8RP1vDSBd1EiZEXCfv24u%2BvSbZRiM0AzXXx9jaMzjMtKFaPTamQU%2BhyxGXsrBJQuubf3kwJe6%2F3Y7af1FlADIK0KR88scT2sQxj6v8LunbRh5m31WJ62157%2BcorhaQPSJ0VzNU%2Fr0wmN3b4GyGAaBNE%2BJOwRX1rSq5NoYT9hodCKl8FPpBKJEIu1X1JeBSotF99a1wSd8eN5WbV5a7GFn9EfYOH8Achs1OMmJjkP0N%2B5kFBKzoG8Tx%2FgSwJudSqSbs19EY0cJBKR2KdLeMmb4C71Q3JJcGk%2FKsQTjDjldnYBjqkAXcFimas%2BV6xuxw4xxto6rhw5IbGsTZuPxXt%2Bql%2FzJihNMqntaqceViIFi5JJFG8BGUZDKj4F1VJzanyv%2Fy2HXVnhgsIOOuHVhPU7Q5%2BdwCwoXkB3Fr%2BjMIV42AKw6YHxjr%2FRqPN5H8TrFFx%2FmTrUcLwSP1Aunjg6chDy0a3wFdfK%2BrMrVrpxIpym53QtKA6X7CrUbborueUIyAF0m%2BHK9eVLo4u&X-Amz-Signature=071b5fc4d8ac5baea937f241cb673b4114855b0c4ba7a2551a9c6a5b3633139e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![팔로우, 투표 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/3afd5fac-9dc9-4207-94aa-f93e592c1fc7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZE73V3FC%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T063216Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC0cpMlBZfVQX%2FE%2BsuE0o29LYn3UGtOVzmT51c%2BIp3W6gIhAOEt8J17scIZi7Wz1%2FV8YIhDI49ZnkwmI5OBCtjRDllFKogECL7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwS9Z%2Fer6ZK28rNagMq3AP4eR3oV0bQIvB0lQr58lHIJUsNJDHQFIz6s96zA%2Fjt0k%2FdqRjeoQOW%2BTnprTOR27LnaNanMwncrVpG284JmGD4RSyXo%2BdDefix1R3pb7mYW3wfjXUk2DA9MxIYIIv8dxkIHirWkLjIgIg%2FzmMZoFy7MkKC%2Fb5QkhIJxhbJR12fgeQmiFmux3NDvPHcDUAcBU0rpITSwaAKR9DDyJly595BPThInORIGXozidV8Y0FHaO3tfRkrRe3AV6cXPusGipfitmzTIcm0uwkUvWt0Ql%2FsskUtot%2B69QQ%2F9vEJ8THUeHYYkzxlwxOnbLEgm%2FSE0jE2mBTgr1mRAq68JfrtUT1sw8RP1vDSBd1EiZEXCfv24u%2BvSbZRiM0AzXXx9jaMzjMtKFaPTamQU%2BhyxGXsrBJQuubf3kwJe6%2F3Y7af1FlADIK0KR88scT2sQxj6v8LunbRh5m31WJ62157%2BcorhaQPSJ0VzNU%2Fr0wmN3b4GyGAaBNE%2BJOwRX1rSq5NoYT9hodCKl8FPpBKJEIu1X1JeBSotF99a1wSd8eN5WbV5a7GFn9EfYOH8Achs1OMmJjkP0N%2B5kFBKzoG8Tx%2FgSwJudSqSbs19EY0cJBKR2KdLeMmb4C71Q3JJcGk%2FKsQTjDjldnYBjqkAXcFimas%2BV6xuxw4xxto6rhw5IbGsTZuPxXt%2Bql%2FzJihNMqntaqceViIFi5JJFG8BGUZDKj4F1VJzanyv%2Fy2HXVnhgsIOOuHVhPU7Q5%2BdwCwoXkB3Fr%2BjMIV42AKw6YHxjr%2FRqPN5H8TrFFx%2FmTrUcLwSP1Aunjg6chDy0a3wFdfK%2BrMrVrpxIpym53QtKA6X7CrUbborueUIyAF0m%2BHK9eVLo4u&X-Amz-Signature=997dcb75bac1656a841a11d5d04484ba888a8287d6d86fecf6038e236571ff60&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![크레딧, 조공 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/14fcc257-93f2-41a4-beea-289258d1487f/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZE73V3FC%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T063216Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC0cpMlBZfVQX%2FE%2BsuE0o29LYn3UGtOVzmT51c%2BIp3W6gIhAOEt8J17scIZi7Wz1%2FV8YIhDI49ZnkwmI5OBCtjRDllFKogECL7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwS9Z%2Fer6ZK28rNagMq3AP4eR3oV0bQIvB0lQr58lHIJUsNJDHQFIz6s96zA%2Fjt0k%2FdqRjeoQOW%2BTnprTOR27LnaNanMwncrVpG284JmGD4RSyXo%2BdDefix1R3pb7mYW3wfjXUk2DA9MxIYIIv8dxkIHirWkLjIgIg%2FzmMZoFy7MkKC%2Fb5QkhIJxhbJR12fgeQmiFmux3NDvPHcDUAcBU0rpITSwaAKR9DDyJly595BPThInORIGXozidV8Y0FHaO3tfRkrRe3AV6cXPusGipfitmzTIcm0uwkUvWt0Ql%2FsskUtot%2B69QQ%2F9vEJ8THUeHYYkzxlwxOnbLEgm%2FSE0jE2mBTgr1mRAq68JfrtUT1sw8RP1vDSBd1EiZEXCfv24u%2BvSbZRiM0AzXXx9jaMzjMtKFaPTamQU%2BhyxGXsrBJQuubf3kwJe6%2F3Y7af1FlADIK0KR88scT2sQxj6v8LunbRh5m31WJ62157%2BcorhaQPSJ0VzNU%2Fr0wmN3b4GyGAaBNE%2BJOwRX1rSq5NoYT9hodCKl8FPpBKJEIu1X1JeBSotF99a1wSd8eN5WbV5a7GFn9EfYOH8Achs1OMmJjkP0N%2B5kFBKzoG8Tx%2FgSwJudSqSbs19EY0cJBKR2KdLeMmb4C71Q3JJcGk%2FKsQTjDjldnYBjqkAXcFimas%2BV6xuxw4xxto6rhw5IbGsTZuPxXt%2Bql%2FzJihNMqntaqceViIFi5JJFG8BGUZDKj4F1VJzanyv%2Fy2HXVnhgsIOOuHVhPU7Q5%2BdwCwoXkB3Fr%2BjMIV42AKw6YHxjr%2FRqPN5H8TrFFx%2FmTrUcLwSP1Aunjg6chDy0a3wFdfK%2BrMrVrpxIpym53QtKA6X7CrUbborueUIyAF0m%2BHK9eVLo4u&X-Amz-Signature=1f0268b02cb433a35bbf86a833a6b0320de7dd93141d3b3603573e2dba1f2d3f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![후원 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/90bf2e8c-87ca-4829-aff1-27be82131f4a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZE73V3FC%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T063216Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC0cpMlBZfVQX%2FE%2BsuE0o29LYn3UGtOVzmT51c%2BIp3W6gIhAOEt8J17scIZi7Wz1%2FV8YIhDI49ZnkwmI5OBCtjRDllFKogECL7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwS9Z%2Fer6ZK28rNagMq3AP4eR3oV0bQIvB0lQr58lHIJUsNJDHQFIz6s96zA%2Fjt0k%2FdqRjeoQOW%2BTnprTOR27LnaNanMwncrVpG284JmGD4RSyXo%2BdDefix1R3pb7mYW3wfjXUk2DA9MxIYIIv8dxkIHirWkLjIgIg%2FzmMZoFy7MkKC%2Fb5QkhIJxhbJR12fgeQmiFmux3NDvPHcDUAcBU0rpITSwaAKR9DDyJly595BPThInORIGXozidV8Y0FHaO3tfRkrRe3AV6cXPusGipfitmzTIcm0uwkUvWt0Ql%2FsskUtot%2B69QQ%2F9vEJ8THUeHYYkzxlwxOnbLEgm%2FSE0jE2mBTgr1mRAq68JfrtUT1sw8RP1vDSBd1EiZEXCfv24u%2BvSbZRiM0AzXXx9jaMzjMtKFaPTamQU%2BhyxGXsrBJQuubf3kwJe6%2F3Y7af1FlADIK0KR88scT2sQxj6v8LunbRh5m31WJ62157%2BcorhaQPSJ0VzNU%2Fr0wmN3b4GyGAaBNE%2BJOwRX1rSq5NoYT9hodCKl8FPpBKJEIu1X1JeBSotF99a1wSd8eN5WbV5a7GFn9EfYOH8Achs1OMmJjkP0N%2B5kFBKzoG8Tx%2FgSwJudSqSbs19EY0cJBKR2KdLeMmb4C71Q3JJcGk%2FKsQTjDjldnYBjqkAXcFimas%2BV6xuxw4xxto6rhw5IbGsTZuPxXt%2Bql%2FzJihNMqntaqceViIFi5JJFG8BGUZDKj4F1VJzanyv%2Fy2HXVnhgsIOOuHVhPU7Q5%2BdwCwoXkB3Fr%2BjMIV42AKw6YHxjr%2FRqPN5H8TrFFx%2FmTrUcLwSP1Aunjg6chDy0a3wFdfK%2BrMrVrpxIpym53QtKA6X7CrUbborueUIyAF0m%2BHK9eVLo4u&X-Amz-Signature=80d603f90f00ca9d16dab30b8d0cf96a8e3cb0e4a534a6157ab8efb8c97054b9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


### DDL


    ```sql
    -- user_id : int (pk)
    -- user_name : VARCHAR(20) NOT NULL, | 이름
    -- user_profile :  | 유저 이미지
    -- email : VARCHAR(20) NOT NULL, | 이메일
    -- nick_name : VARCHAR(20) NOT NULL, | 닉네임
    -- password : VARCHAR(20) NOT NULL, | 패스워드
    -- created_at : DATETOME NOT NULL  | 생성 일시
    -- is_active :  BOOL, | 유저 활성화 여부
     
    CREATE TABLE users (
      user_id INT PRIMARY KEY AUTO_INCREMENT,
      user_name VARCHAR(20) NOT NULL,
      user_profile VARCHAR(255),
      email VARCHAR(20) NOT NULL,
      nick_name VARCHAR(20) NOT NULL UNIQUE,
      password VARCHAR(20) NOT NULL,
      created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
      is_active BOOLEAN NOT NULL DEFAULT TRUE
    );
    
    
    -- artists(아티스트)
    
    -- artist_id : int (PK)
    -- artist_name : VARCHAR(20) NOT NULL, | 아티스트 이름
    -- artist_company : VARCHAR(20), | 소속사
    -- artist_profile : VARCHAR(255), | 프로필 이미지
    -- artist_debut_date : DATETIME, | 데뷔일
    -- created_at : DATETIME | 등록 일시
    
    
    CREATE TABLE artists (
      artist_id INT PRIMARY KEY AUTO_INCREMENT,
      artist_name VARCHAR(20) NOT NULL,
      artist_company VARCHAR(20),
      artist_profile VARCHAR(255),
      artist_debut_date DATETIME NOT NULL,
      created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
    );
    
    -- follow_id : int (PK)
    -- user_id : int NOT NULL | 유저 아이디 (FK)
    -- artist_id :  아티스트 아이디(FK)
    -- followed_at DATETIME | 팔로우 생성 일시 
    
    
    CREATE TABLE follows (
      follow_id INT PRIMARY KEY AUTO_INCREMENT,
      user_id INT NOT NULL,
      artist_id INT NOT NULL,
      followed_at DATETIME NOT NULL,
      -- 외래 키
      FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE, -- 유저 탈퇴시 유저의 팔로우 기록 삭제
      FOREIGN KEY (artist_id) REFERENCES artists(artist_id) ON DELETE CASCADE -- 아티스트 삭제 시 아티스트를 팔로우한 모든 기록 삭제
    );
    
    
    
    
    -- 투표 테이블
    -- vote_id : int (PK)
    -- artist_id : int (FK)
    -- user_id : int (FK)
    -- vote_count : INT | 투표 수
    -- support_credit : int | 후원 크레딧
    -- vote_at : DATETIME | 투표 일시
    
    CREATE TABLE votes (
      vote_id INT PRIMARY KEY AUTO_INCREMENT,
      artist_id INT NOT NULL,
      user_id INT NOT NULL,
      vote_count INT NOT NULL,
      vote_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
      -- 외래 키
      FOREIGN KEY (artist_id) REFERENCES artists(artist_id) ON DELETE CASCADE,
      FOREIGN KEY (user_id) REFERENCES users(user_id)
    );
    
    -- credit_id : int (PK)
    -- user_id : int NOT NULL | 유저 아이디 (FK)
    -- credit_current :  INT | credit 갯수
    -- credit_type : VARCHAR |  거래타입(사용/충전/환불)
    -- credit_at : datetime |  크레딧 거래 일시
     
    CREATE TABLE credits (
      credit_id INT PRIMARY KEY AUTO_INCREMENT,
      user_id INT NOT NULL,
      credit_current INT NOT NULL,
      credit_type ENUM('charge', 'use', 'refund') NOT NULL,
      credit_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
      FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE
    );
    
    
    -- project_id : int (PK)
    -- artist_id : int | 아티스트 ID (FK)
    -- artist_type : boolean | 
    -- project_title : VARCHAR | 조공 타이틀
    -- project_location_name : VARCHAR | 조공 위치
    -- start_date : DATETIME  | 시작일
    -- end_date : DATETIME | 종료일
    -- created_at : DATETIME | 생성 일시 
    -- target_credit : int | 목표 크레딧 
    -- current_credit : int | 현재 크레딧
    -- project_type :  VARCHAR | 조공 타입(광고,생일,)
    
    
    CREATE TABLE projects (
      project_id INT PRIMARY KEY AUTO_INCREMENT,
      artist_id INT NOT NULL,
      artist_type BOOLEAN NOT NULL,
      project_title VARCHAR(20) NOT NULL,
      project_location_name VARCHAR(20) NOT NULL,
      start_date DATETIME NOT NULL,
      end_date DATETIME NOT NULL,
      created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
      target_credit INT NOT NULL,
      current_credit INT NOT NULL,
      project_type VARCHAR(20) NOT NULL,
    
      FOREIGN KEY (artist_id) REFERENCES artists(artist_id)
    );
    
    
    -- support_id : int (PK)
    -- project_id : int (FK)
    -- user_id : int (FK)
    -- created_at : DATETIME | 생성 일시 
    -- support_credit : int | 후원 크레딧
    
    
    CREATE TABLE supports (
      support_id INT PRIMARY KEY AUTO_INCREMENT,
      project_id INT NOT NULL,
      user_id INT NOT NULL,
      created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
      support_credit INT NOT NULL,
    
      FOREIGN KEY (project_id) REFERENCES projects(project_id),
      FOREIGN KEY (user_id) REFERENCES users(user_id)
    );
    ```


### ERD


ERD를 통해 전체적인 데이터 흐름을 시각화 각 엔티티 간의 관계가 명확하게 표현되어 있으며, 외래키 참조가 올바르게 설정되어 있음을 확인할 수 있다.


![Diagram_from_dbdiagram.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/c8ff27b9-8871-4002-ab2d-75445cadf6c6/Diagram_from_dbdiagram.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TCSCZOHJ%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T063216Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCTiamrbKUKy4gbGdJ40CXIKwu8lMUfq5u9C4j9cMirxAIgT5N0DCQklqETjwdKzadXR%2BU87Qe%2BVeHFvyIQ5EXlWysqiAQIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDOmFMZp6CIhLVrtD9SrcA5YTx1iVAC%2FPg4t6CIEGQy8FOhv1ONkwwMXDadyQc3dbchkckZDyyUvVq6L5ilbsFdnU9oQe4w7JYb%2FYciCDWFF9onIgITPV6G0UwzlF0FnfUGnSSrrmp%2BGgpWCqrgEeZUTep1mWNSWkb5Ty84yrhASN7ULnsQJ0DmNBDTlgFSHOTkB4PiWBBKEabLmZloMmSxdcOoPvDdFKQQi5QlpUI93CElVpwsmSLJS9ljXNHXxJnVYY8NplO9Y7SaIxCNnO98b7qE8%2F5ET%2B3gMI4I8rGP1dwC1KEtvgt%2FaIROdiewfun0fjb63CtymfVCU2mhWajw4R8NlQZcIyl8lEJ%2BZKFsdVnVeO2hwUp18NWawblbTkGDRfFLwWZGgSPcyDcTX58T729594CmD23XFTxE1I6C8APZ9dOeu7Dz%2FnYa9yz95WbpgaosO%2BmEsaFalXrU8jeoiksbTVeePI%2FaT955at%2FNB6OiUSt7xB8mpAz9MYkyfV0rDEAweF%2BnQYzu4nWA4N4syWGciNmQfJBZ4n9%2Bl9yVyW84y2BdRgxd7v8RrzmWmWvngGbnWHOrIfoM%2FcPKXNfpBLPeiGwP3e5GIrCjsy%2BLt4fKRyCBsEEMLDqP7OfBpsJm8JvxxciXZT49bKMNCb2dgGOqUB16p%2FYykjvNupNI7gfhAlauFEK%2BziG5DRSNjbT1Nb58HFurBtIhzfWMcKVu8pmxnMM4daI88GRyV9QoA4uJZDOco5%2BQ3jkjYimgEKzSKP30BpCf4GwqZJXEZ63fCQeAm7HwYqFOHkLJ%2F90DkJR%2F9JnS03fjCmxHqisFMMOgnZKYVJb38gCIifW9dwIFlrYK2ie0Jg2YtNqId8xuyGoWaAwxvVLFVd&X-Amz-Signature=53cc5f89f656243f81f27e004f3734441bacd2d15c654adc0fd49f18cf3368a2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

