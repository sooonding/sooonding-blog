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

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/cf58a057-1d0c-4c87-9646-4c2a419ae386/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664H6VCTRZ%2F20261126%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261126T070314Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCOTmzNaAFbXh8ToAPJawYOuDgjG2VUeNjM2VraiC3EQQIgQ%2F5aLs%2FcDpNXSdjnm5ghSKL0UcxV%2B4zuUlW4M5VZeZYqiAQItv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDG4ON9r7tR3A7pp4kircAw8YpbzIfJuTRXGOMkErQsUgAJCWDT7fN5jLAibAztwjYTwzZ67db9k%2BuDle0p7eXPxzxroiINKK4Z%2BC4VG%2BLi2Qas0inzchJXbV%2FKRJ25SRTCjRPyMu3d19B9QnIMTBUX20PVgFwkqKbcokfj98BmhNQrP0mn11E4YnUM3MKYhyjyfzjUuSYC2GHx65SoXAbfW6TsTIGXHsiIGgnVv0anFD5Vr%2FhZbAwd9bHzmpnfUvyetnQ0Y3sQTeXQuOuhsBG5CTWff0akWLz1M8xhXtcgwQOOgJW8sm%2B2rCmVHNwX689hv0B0wblglYPwjJY%2F0wdJ5h6hMV8%2F6yAxdj7YBSfxv75J%2FKACxQDnVdZQhy9aOiwlhHeMILr6Ml1oWvOcQigkc3845Hwbc5x9bQ0xcZ5i%2FZ%2FeMKhftRoRMClfgVf1CdGDj%2FuPpti6BxlnnIq5xYDfJiuWosCHJUTZT%2Bpl%2FQuOzTZlY25elqmRfx7jPKERJ1saOPAiuxBcvq7iRI5tPd1qp4gN7t%2BrWkblHb4%2BzIpszMN9p8ncPNiVqfh3Gzt41Ql2PrbUUTrf7Jc%2FalSv5vyuN26zPjFrU6OkIS78hXgX8DrUtTU%2FvWNqCI9BCxxky5v34NU540TOz7nPg7MNTyntgGOqUBBOlww94c3JuWHJeZguPbbdy%2BBwoF6XyoPIaDYGV1jLDXVYjXgLHQ5SVyStnwR0s1ZCUVg%2BXp4exUE0OVO6CfFIdWc4dZ0e8lOPvXQ9%2FCYujLVl23cLMGzFNidZ6rqAzYeaKawvB4J1ZcAjL4E18IMcuroDnas4lpEAJJPX5LKwyGLG88wMu2VthfuAkR6AQoqJOugo9pqIH4aZXpOq5rt8qO134R&X-Amz-Signature=6d47b0e6e0bc0ea358bb1a25b2ae5d03ff2c81d7caf0cd8924677736804dfc3e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


### 데이터 명세서


    ![유저(사용자) 테이블 : 사용자 정보를 관리하는 테이블 username에 UNIQUE 제약조건을 추가하여 중복 가입 방지 프로필 이미지는 선택적 기입 가능하게 설계](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ac91cfb1-8136-4129-bfaf-c75363d81147/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667RMWY4EF%2F20261126%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261126T070314Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBvDMogrsdqdz6lr%2F%2FchSC3LZi8ABMSU%2FmUnjnfXMtYPAiAe9Flz88vya5uaoZoQNOWTjl35qgDi3%2BFQM57UofeABCqIBAi1%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMg3lzqLh5Wtx0h%2BWRKtwD2dzmjlMht%2BQPD2ecUjbm6nX8WqWlc4j4adcQI9pqyav3IFldbs6HptKTSpC6MG7RuiOLuXyaL5a33644xdphviX12Kmzt0i1T5qSkHqdDJGr5FIUF25hpWeaq%2Foe%2FwysU8POVHnffqeQJK1ghI%2FOCRrHxu2zJNzV%2B4lrjK%2F92iAnFeZnCVCatT2Mws31TtbE4BJJtEP8ChHo4XuBbX%2B6nWtqVtuj9RNc%2B31IYCwyS%2FvWRvOIY8P6XiDp0eYVF1qUTM6BMOQrAXx8VUkFjX3iTEvNvXU3Yh1jN2P2U%2Fb6Frlpf6ah%2BRyqDMRgQGAT9SrAeQHuiiFQnAKCgiu2NhfC5w4qgEJxL84IFutP%2FDiKTnyHiTjQg8GdmI4mI0%2BPxU7wBvAvOOfQt6bx2%2BN8ARh9Hkpop7Y3nvayNe6o%2FbfObC%2F9UVEdPXm1c98LRI91xXPaOnqeXL5OXhz4X4nrw5tad1JN3xFN0y7ve6mELpM6DkcioSMWACNdHJQGcFe0Iq2Id7tAo9QVrh5O0vrYwDHlbDRZtAouiv9bF3BDu7bTWdNd4CBzPVQKl44h5VoH%2BNNr8DlFzhieE%2BV8qvWeecMYu2KJEhHEZ%2BjuNJ4wTY3mcPrMvYwVBN0%2BMAt9hwUw2fCe2AY6pgFnN5DUA7KJZaftdieP1QmAgFNqzRFt26V4HUBVzlA49LRtlxmArptCxpBFUMYt4Z8T351Tu1zhw3aEBfzR7YZxQYPwpawveWwvsyHWaVRyI%2BTOQZ8SQrrqhsmg46iMo7r%2FXOeVzcpAPuGxFZ8QEu7hjv1%2FAQEhsmvdz3mnyfHD0zY3DDpMkBfuqA9j8dbo%2BgHb78xQEnwAY5TDd8q5l2DBxzHcjIvZ&X-Amz-Signature=ece58dcb50c8f1e7904e2f6312c7c702d9f42cee86c69dad0af7f776070c1ce7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![아티스트 테이블 artist_company는 NULL 허용 (독립 아티스트 고려), 데뷔일을 별도로 관리하여 연차별 분류 가능](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/9bdcd9f5-6777-4650-9389-febdfaae1a9c/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667RMWY4EF%2F20261126%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261126T070314Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBvDMogrsdqdz6lr%2F%2FchSC3LZi8ABMSU%2FmUnjnfXMtYPAiAe9Flz88vya5uaoZoQNOWTjl35qgDi3%2BFQM57UofeABCqIBAi1%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMg3lzqLh5Wtx0h%2BWRKtwD2dzmjlMht%2BQPD2ecUjbm6nX8WqWlc4j4adcQI9pqyav3IFldbs6HptKTSpC6MG7RuiOLuXyaL5a33644xdphviX12Kmzt0i1T5qSkHqdDJGr5FIUF25hpWeaq%2Foe%2FwysU8POVHnffqeQJK1ghI%2FOCRrHxu2zJNzV%2B4lrjK%2F92iAnFeZnCVCatT2Mws31TtbE4BJJtEP8ChHo4XuBbX%2B6nWtqVtuj9RNc%2B31IYCwyS%2FvWRvOIY8P6XiDp0eYVF1qUTM6BMOQrAXx8VUkFjX3iTEvNvXU3Yh1jN2P2U%2Fb6Frlpf6ah%2BRyqDMRgQGAT9SrAeQHuiiFQnAKCgiu2NhfC5w4qgEJxL84IFutP%2FDiKTnyHiTjQg8GdmI4mI0%2BPxU7wBvAvOOfQt6bx2%2BN8ARh9Hkpop7Y3nvayNe6o%2FbfObC%2F9UVEdPXm1c98LRI91xXPaOnqeXL5OXhz4X4nrw5tad1JN3xFN0y7ve6mELpM6DkcioSMWACNdHJQGcFe0Iq2Id7tAo9QVrh5O0vrYwDHlbDRZtAouiv9bF3BDu7bTWdNd4CBzPVQKl44h5VoH%2BNNr8DlFzhieE%2BV8qvWeecMYu2KJEhHEZ%2BjuNJ4wTY3mcPrMvYwVBN0%2BMAt9hwUw2fCe2AY6pgFnN5DUA7KJZaftdieP1QmAgFNqzRFt26V4HUBVzlA49LRtlxmArptCxpBFUMYt4Z8T351Tu1zhw3aEBfzR7YZxQYPwpawveWwvsyHWaVRyI%2BTOQZ8SQrrqhsmg46iMo7r%2FXOeVzcpAPuGxFZ8QEu7hjv1%2FAQEhsmvdz3mnyfHD0zY3DDpMkBfuqA9j8dbo%2BgHb78xQEnwAY5TDd8q5l2DBxzHcjIvZ&X-Amz-Signature=22370875b63e604b9f013453f7a736195dfafa3314b6b4155bfde7a66e343de2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![팔로우, 투표 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/3afd5fac-9dc9-4207-94aa-f93e592c1fc7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667RMWY4EF%2F20261126%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261126T070314Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBvDMogrsdqdz6lr%2F%2FchSC3LZi8ABMSU%2FmUnjnfXMtYPAiAe9Flz88vya5uaoZoQNOWTjl35qgDi3%2BFQM57UofeABCqIBAi1%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMg3lzqLh5Wtx0h%2BWRKtwD2dzmjlMht%2BQPD2ecUjbm6nX8WqWlc4j4adcQI9pqyav3IFldbs6HptKTSpC6MG7RuiOLuXyaL5a33644xdphviX12Kmzt0i1T5qSkHqdDJGr5FIUF25hpWeaq%2Foe%2FwysU8POVHnffqeQJK1ghI%2FOCRrHxu2zJNzV%2B4lrjK%2F92iAnFeZnCVCatT2Mws31TtbE4BJJtEP8ChHo4XuBbX%2B6nWtqVtuj9RNc%2B31IYCwyS%2FvWRvOIY8P6XiDp0eYVF1qUTM6BMOQrAXx8VUkFjX3iTEvNvXU3Yh1jN2P2U%2Fb6Frlpf6ah%2BRyqDMRgQGAT9SrAeQHuiiFQnAKCgiu2NhfC5w4qgEJxL84IFutP%2FDiKTnyHiTjQg8GdmI4mI0%2BPxU7wBvAvOOfQt6bx2%2BN8ARh9Hkpop7Y3nvayNe6o%2FbfObC%2F9UVEdPXm1c98LRI91xXPaOnqeXL5OXhz4X4nrw5tad1JN3xFN0y7ve6mELpM6DkcioSMWACNdHJQGcFe0Iq2Id7tAo9QVrh5O0vrYwDHlbDRZtAouiv9bF3BDu7bTWdNd4CBzPVQKl44h5VoH%2BNNr8DlFzhieE%2BV8qvWeecMYu2KJEhHEZ%2BjuNJ4wTY3mcPrMvYwVBN0%2BMAt9hwUw2fCe2AY6pgFnN5DUA7KJZaftdieP1QmAgFNqzRFt26V4HUBVzlA49LRtlxmArptCxpBFUMYt4Z8T351Tu1zhw3aEBfzR7YZxQYPwpawveWwvsyHWaVRyI%2BTOQZ8SQrrqhsmg46iMo7r%2FXOeVzcpAPuGxFZ8QEu7hjv1%2FAQEhsmvdz3mnyfHD0zY3DDpMkBfuqA9j8dbo%2BgHb78xQEnwAY5TDd8q5l2DBxzHcjIvZ&X-Amz-Signature=dabbbaa676847930db5569c5f82fd6eea0682b53165e35057c35aab1e1942930&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![크레딧, 조공 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/14fcc257-93f2-41a4-beea-289258d1487f/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667RMWY4EF%2F20261126%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261126T070314Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBvDMogrsdqdz6lr%2F%2FchSC3LZi8ABMSU%2FmUnjnfXMtYPAiAe9Flz88vya5uaoZoQNOWTjl35qgDi3%2BFQM57UofeABCqIBAi1%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMg3lzqLh5Wtx0h%2BWRKtwD2dzmjlMht%2BQPD2ecUjbm6nX8WqWlc4j4adcQI9pqyav3IFldbs6HptKTSpC6MG7RuiOLuXyaL5a33644xdphviX12Kmzt0i1T5qSkHqdDJGr5FIUF25hpWeaq%2Foe%2FwysU8POVHnffqeQJK1ghI%2FOCRrHxu2zJNzV%2B4lrjK%2F92iAnFeZnCVCatT2Mws31TtbE4BJJtEP8ChHo4XuBbX%2B6nWtqVtuj9RNc%2B31IYCwyS%2FvWRvOIY8P6XiDp0eYVF1qUTM6BMOQrAXx8VUkFjX3iTEvNvXU3Yh1jN2P2U%2Fb6Frlpf6ah%2BRyqDMRgQGAT9SrAeQHuiiFQnAKCgiu2NhfC5w4qgEJxL84IFutP%2FDiKTnyHiTjQg8GdmI4mI0%2BPxU7wBvAvOOfQt6bx2%2BN8ARh9Hkpop7Y3nvayNe6o%2FbfObC%2F9UVEdPXm1c98LRI91xXPaOnqeXL5OXhz4X4nrw5tad1JN3xFN0y7ve6mELpM6DkcioSMWACNdHJQGcFe0Iq2Id7tAo9QVrh5O0vrYwDHlbDRZtAouiv9bF3BDu7bTWdNd4CBzPVQKl44h5VoH%2BNNr8DlFzhieE%2BV8qvWeecMYu2KJEhHEZ%2BjuNJ4wTY3mcPrMvYwVBN0%2BMAt9hwUw2fCe2AY6pgFnN5DUA7KJZaftdieP1QmAgFNqzRFt26V4HUBVzlA49LRtlxmArptCxpBFUMYt4Z8T351Tu1zhw3aEBfzR7YZxQYPwpawveWwvsyHWaVRyI%2BTOQZ8SQrrqhsmg46iMo7r%2FXOeVzcpAPuGxFZ8QEu7hjv1%2FAQEhsmvdz3mnyfHD0zY3DDpMkBfuqA9j8dbo%2BgHb78xQEnwAY5TDd8q5l2DBxzHcjIvZ&X-Amz-Signature=c8ec78cace47cad9cae14eac874d6da34d5d8e59891e920aa0d632881e913c9f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![후원 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/90bf2e8c-87ca-4829-aff1-27be82131f4a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667RMWY4EF%2F20261126%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261126T070314Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBvDMogrsdqdz6lr%2F%2FchSC3LZi8ABMSU%2FmUnjnfXMtYPAiAe9Flz88vya5uaoZoQNOWTjl35qgDi3%2BFQM57UofeABCqIBAi1%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMg3lzqLh5Wtx0h%2BWRKtwD2dzmjlMht%2BQPD2ecUjbm6nX8WqWlc4j4adcQI9pqyav3IFldbs6HptKTSpC6MG7RuiOLuXyaL5a33644xdphviX12Kmzt0i1T5qSkHqdDJGr5FIUF25hpWeaq%2Foe%2FwysU8POVHnffqeQJK1ghI%2FOCRrHxu2zJNzV%2B4lrjK%2F92iAnFeZnCVCatT2Mws31TtbE4BJJtEP8ChHo4XuBbX%2B6nWtqVtuj9RNc%2B31IYCwyS%2FvWRvOIY8P6XiDp0eYVF1qUTM6BMOQrAXx8VUkFjX3iTEvNvXU3Yh1jN2P2U%2Fb6Frlpf6ah%2BRyqDMRgQGAT9SrAeQHuiiFQnAKCgiu2NhfC5w4qgEJxL84IFutP%2FDiKTnyHiTjQg8GdmI4mI0%2BPxU7wBvAvOOfQt6bx2%2BN8ARh9Hkpop7Y3nvayNe6o%2FbfObC%2F9UVEdPXm1c98LRI91xXPaOnqeXL5OXhz4X4nrw5tad1JN3xFN0y7ve6mELpM6DkcioSMWACNdHJQGcFe0Iq2Id7tAo9QVrh5O0vrYwDHlbDRZtAouiv9bF3BDu7bTWdNd4CBzPVQKl44h5VoH%2BNNr8DlFzhieE%2BV8qvWeecMYu2KJEhHEZ%2BjuNJ4wTY3mcPrMvYwVBN0%2BMAt9hwUw2fCe2AY6pgFnN5DUA7KJZaftdieP1QmAgFNqzRFt26V4HUBVzlA49LRtlxmArptCxpBFUMYt4Z8T351Tu1zhw3aEBfzR7YZxQYPwpawveWwvsyHWaVRyI%2BTOQZ8SQrrqhsmg46iMo7r%2FXOeVzcpAPuGxFZ8QEu7hjv1%2FAQEhsmvdz3mnyfHD0zY3DDpMkBfuqA9j8dbo%2BgHb78xQEnwAY5TDd8q5l2DBxzHcjIvZ&X-Amz-Signature=2f80590b01eb74a423747d20d4860079dcba664bc6acc62d4899eb79e34dff7f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Diagram_from_dbdiagram.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/c8ff27b9-8871-4002-ab2d-75445cadf6c6/Diagram_from_dbdiagram.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664H6VCTRZ%2F20261126%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261126T070314Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCOTmzNaAFbXh8ToAPJawYOuDgjG2VUeNjM2VraiC3EQQIgQ%2F5aLs%2FcDpNXSdjnm5ghSKL0UcxV%2B4zuUlW4M5VZeZYqiAQItv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDG4ON9r7tR3A7pp4kircAw8YpbzIfJuTRXGOMkErQsUgAJCWDT7fN5jLAibAztwjYTwzZ67db9k%2BuDle0p7eXPxzxroiINKK4Z%2BC4VG%2BLi2Qas0inzchJXbV%2FKRJ25SRTCjRPyMu3d19B9QnIMTBUX20PVgFwkqKbcokfj98BmhNQrP0mn11E4YnUM3MKYhyjyfzjUuSYC2GHx65SoXAbfW6TsTIGXHsiIGgnVv0anFD5Vr%2FhZbAwd9bHzmpnfUvyetnQ0Y3sQTeXQuOuhsBG5CTWff0akWLz1M8xhXtcgwQOOgJW8sm%2B2rCmVHNwX689hv0B0wblglYPwjJY%2F0wdJ5h6hMV8%2F6yAxdj7YBSfxv75J%2FKACxQDnVdZQhy9aOiwlhHeMILr6Ml1oWvOcQigkc3845Hwbc5x9bQ0xcZ5i%2FZ%2FeMKhftRoRMClfgVf1CdGDj%2FuPpti6BxlnnIq5xYDfJiuWosCHJUTZT%2Bpl%2FQuOzTZlY25elqmRfx7jPKERJ1saOPAiuxBcvq7iRI5tPd1qp4gN7t%2BrWkblHb4%2BzIpszMN9p8ncPNiVqfh3Gzt41Ql2PrbUUTrf7Jc%2FalSv5vyuN26zPjFrU6OkIS78hXgX8DrUtTU%2FvWNqCI9BCxxky5v34NU540TOz7nPg7MNTyntgGOqUBBOlww94c3JuWHJeZguPbbdy%2BBwoF6XyoPIaDYGV1jLDXVYjXgLHQ5SVyStnwR0s1ZCUVg%2BXp4exUE0OVO6CfFIdWc4dZ0e8lOPvXQ9%2FCYujLVl23cLMGzFNidZ6rqAzYeaKawvB4J1ZcAjL4E18IMcuroDnas4lpEAJJPX5LKwyGLG88wMu2VthfuAkR6AQoqJOugo9pqIH4aZXpOq5rt8qO134R&X-Amz-Signature=d94585afe0650c69ac5a79ee2c4aa1e5bf65bd8ec93601bdc0a6e7e7f4745880&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

