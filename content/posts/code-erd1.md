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

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/cf58a057-1d0c-4c87-9646-4c2a419ae386/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RDIX6WJO%2F20261109%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261109T045357Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFUaCXVzLXdlc3QtMiJHMEUCIHN3jKKefg%2FFk1dN09HOtAZGr9OG3C5FJDJyJ5%2FT8%2BvuAiEAuhjMsstlgrcHn89a9PrXHDLmRPeEc%2BeVfmgbnRA0HOMq%2FwMIHRAAGgw2Mzc0MjMxODM4MDUiDBJkC8OMKCQmWsSmiCrcA0zHa1a15EImIkF83XFoBBzCkUORFnaza6sEQQ1BMjyU%2BqeIJvjQQ0q5M6R0ieGMozrUc6UO5L%2ByY5QQpteEchDXpXjMXin%2F1kIEIxYuEENHbStNsn2qd2rGXkPkzTlcIMgATsEzf%2FE4N%2BbkDNyEz6xsTvEvRLKCIV8w20J3nDzzANFkOFlDXNnNnKnHO1gVXnyAVLb%2BllH2qzUSiKGv7tfxj4innZZAFHPuPVBST00VOWqeDGj6H2wQZyRXf%2Fivf86%2Ffef%2Biy%2FZWDWmesZtY7Lr9Iisw62Am%2BrLCdCXU%2BLKQa0sKUOHDRcrP1bBU75saDxKGOXqG3kxGGhGBVw20fnWAaCljzV1HBmQJshIHJdpc51hzuApI5d%2B85oJ9nFMSiT27PvitItIQPBGPyHfcRWqF6t%2BIAJT5iiufhR2OGGUvG05eIUClQqB%2BuUZ8zDh6HUgNhoeVZwelSTtLhqadk%2FXmn733%2F4ud59%2BQj0LhII8xM0dWx8h2qSYa5mGZ2xtlvrXB2P7gk9qZqIqiV32XR3sRaRzoAhg5Tnbyyc9KAXslYmaaC8yqWX9xq9b%2BRODkb8nHiP2IxY%2FBA5UCvI9FORfZ8hqo%2B%2FJq8OpB6B%2FP2wWB1pJc7A9mNmM4QzSMPeVxdcGOqUBOSdY%2FmB%2BeaFvMSoYjRtK2KlR0nZUfF6l0sGBIWuU6zLSsiK4pN5bVqptUIgebEnwTHGGm0doM1XB6vbWNj50TQZW5q0gvzn6RnkHlPrT6%2FMmq9fVSqLU5WThkOmJ66fqo8kVMbMp%2FCiBC7E5ECpVhnIDrRxtuu6LtZoSHcf3uZG%2Ftk363Vx9tAMwZx5ddLvGuRg65D%2BinpsRkXAiwt3m%2FPRWjE%2Bb&X-Amz-Signature=3c64b5f8031413b62e612aab7e9a575c476b0649940d35ce2361188787ff1628&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


### 데이터 명세서


    ![유저(사용자) 테이블 : 사용자 정보를 관리하는 테이블 username에 UNIQUE 제약조건을 추가하여 중복 가입 방지 프로필 이미지는 선택적 기입 가능하게 설계](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ac91cfb1-8136-4129-bfaf-c75363d81147/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VIY723QY%2F20261109%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261109T045357Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFUaCXVzLXdlc3QtMiJGMEQCIBprZJ4e%2By6zHG%2FJ%2Bjbnw1fTfnr6u4y6kvJqNGEhtR%2F7AiBz7LCG%2FCWjt8qbilXKsmRYoQ8NshnbCWyDzD19TWzo5yr%2FAwgdEAAaDDYzNzQyMzE4MzgwNSIMNtvArfcIddEmjmSXKtwDFC0WNrJ2lc6NmYuADWyslwbQwyvDnSCYtyKzD1VwFJRnBgn4Qv9Y3pt%2FierWLUUh7yrWdlkhkT1GUlE5EnMvO%2F%2B2m%2FbKrynRZL7Kq5R3KGdNIJ0T6N0RCehMQInEar96vCv5LbXne0qS%2FJV7rspYlLJYsy%2BAl0V8Syz9WCB07CuVKfHwMZvPbo9eIRt3s4a0OhCejY5xqhL4m1pozSlwFagIOy7cZXYKxeJz1oet8tqYzTdzmsbDOY7IfT9gofcXgHVE8j3i1spmEugBcqxATQniM1F9IgYaIltMxA9CluYuQfk5wZvpnj2Bl9uCnwbswxbhy3T6qhFhIxok%2BfNscEIi9MCe25sNkludwJ9UfO5NTHqwWGKzwyVOwzmPp7EPAz8s1DwJnbnC5HXdGa%2B%2FxwuK4z07k6AhtwM519TGI%2FuUoNgQunxIqP%2BjS37D2BlSGC%2FrSjPhWaO3ApbaKS6aBIbQLvLza09Aa0BUhj6NH4ZY5Ms24OZlgoKKqdzeqidRKiLG%2Be3IdGY8RqWnTvBpiZPqJ4yFdcvt7tHfZufXgzTVj7vEyjxjdufxZ0AkAb5m2LcLgAZxVOm7Je3IVFzHGJYhMQOLSvmiR0eVrFQIiX4zFDMUmamDXcFQJWcw85bF1wY6pgFWpFALJIkUQsN74%2BNV2Pdzn9%2BzvLf6YUdUPcPkU2sKsQJYbhHW9G1ZRB1CcBASavMBDl%2FsNhBvThsouuVb6a2wpowsFRwwhFWq2WJle8ZUGFkAEMGs%2FPGPt5%2BKRoO1pdwMRu7oUdZCixQxhipFYrP%2B9xRxt9mqBr7xXrZBFICVfaEmFT%2B2tKmWkdLMidGRZmLWGs3ohwWn6mwTiCZLCj0RtNrEp65%2F&X-Amz-Signature=eb5c0369dcbfb3edc86b28eb6ef587df96b6a50352b9c7c3396bd096af615532&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![아티스트 테이블 artist_company는 NULL 허용 (독립 아티스트 고려), 데뷔일을 별도로 관리하여 연차별 분류 가능](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/9bdcd9f5-6777-4650-9389-febdfaae1a9c/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VIY723QY%2F20261109%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261109T045357Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFUaCXVzLXdlc3QtMiJGMEQCIBprZJ4e%2By6zHG%2FJ%2Bjbnw1fTfnr6u4y6kvJqNGEhtR%2F7AiBz7LCG%2FCWjt8qbilXKsmRYoQ8NshnbCWyDzD19TWzo5yr%2FAwgdEAAaDDYzNzQyMzE4MzgwNSIMNtvArfcIddEmjmSXKtwDFC0WNrJ2lc6NmYuADWyslwbQwyvDnSCYtyKzD1VwFJRnBgn4Qv9Y3pt%2FierWLUUh7yrWdlkhkT1GUlE5EnMvO%2F%2B2m%2FbKrynRZL7Kq5R3KGdNIJ0T6N0RCehMQInEar96vCv5LbXne0qS%2FJV7rspYlLJYsy%2BAl0V8Syz9WCB07CuVKfHwMZvPbo9eIRt3s4a0OhCejY5xqhL4m1pozSlwFagIOy7cZXYKxeJz1oet8tqYzTdzmsbDOY7IfT9gofcXgHVE8j3i1spmEugBcqxATQniM1F9IgYaIltMxA9CluYuQfk5wZvpnj2Bl9uCnwbswxbhy3T6qhFhIxok%2BfNscEIi9MCe25sNkludwJ9UfO5NTHqwWGKzwyVOwzmPp7EPAz8s1DwJnbnC5HXdGa%2B%2FxwuK4z07k6AhtwM519TGI%2FuUoNgQunxIqP%2BjS37D2BlSGC%2FrSjPhWaO3ApbaKS6aBIbQLvLza09Aa0BUhj6NH4ZY5Ms24OZlgoKKqdzeqidRKiLG%2Be3IdGY8RqWnTvBpiZPqJ4yFdcvt7tHfZufXgzTVj7vEyjxjdufxZ0AkAb5m2LcLgAZxVOm7Je3IVFzHGJYhMQOLSvmiR0eVrFQIiX4zFDMUmamDXcFQJWcw85bF1wY6pgFWpFALJIkUQsN74%2BNV2Pdzn9%2BzvLf6YUdUPcPkU2sKsQJYbhHW9G1ZRB1CcBASavMBDl%2FsNhBvThsouuVb6a2wpowsFRwwhFWq2WJle8ZUGFkAEMGs%2FPGPt5%2BKRoO1pdwMRu7oUdZCixQxhipFYrP%2B9xRxt9mqBr7xXrZBFICVfaEmFT%2B2tKmWkdLMidGRZmLWGs3ohwWn6mwTiCZLCj0RtNrEp65%2F&X-Amz-Signature=3fe7676b2d39dcd521037a1d9f86caadf95abfa315b2009a45d23352d7a50c20&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![팔로우, 투표 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/3afd5fac-9dc9-4207-94aa-f93e592c1fc7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VIY723QY%2F20261109%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261109T045357Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFUaCXVzLXdlc3QtMiJGMEQCIBprZJ4e%2By6zHG%2FJ%2Bjbnw1fTfnr6u4y6kvJqNGEhtR%2F7AiBz7LCG%2FCWjt8qbilXKsmRYoQ8NshnbCWyDzD19TWzo5yr%2FAwgdEAAaDDYzNzQyMzE4MzgwNSIMNtvArfcIddEmjmSXKtwDFC0WNrJ2lc6NmYuADWyslwbQwyvDnSCYtyKzD1VwFJRnBgn4Qv9Y3pt%2FierWLUUh7yrWdlkhkT1GUlE5EnMvO%2F%2B2m%2FbKrynRZL7Kq5R3KGdNIJ0T6N0RCehMQInEar96vCv5LbXne0qS%2FJV7rspYlLJYsy%2BAl0V8Syz9WCB07CuVKfHwMZvPbo9eIRt3s4a0OhCejY5xqhL4m1pozSlwFagIOy7cZXYKxeJz1oet8tqYzTdzmsbDOY7IfT9gofcXgHVE8j3i1spmEugBcqxATQniM1F9IgYaIltMxA9CluYuQfk5wZvpnj2Bl9uCnwbswxbhy3T6qhFhIxok%2BfNscEIi9MCe25sNkludwJ9UfO5NTHqwWGKzwyVOwzmPp7EPAz8s1DwJnbnC5HXdGa%2B%2FxwuK4z07k6AhtwM519TGI%2FuUoNgQunxIqP%2BjS37D2BlSGC%2FrSjPhWaO3ApbaKS6aBIbQLvLza09Aa0BUhj6NH4ZY5Ms24OZlgoKKqdzeqidRKiLG%2Be3IdGY8RqWnTvBpiZPqJ4yFdcvt7tHfZufXgzTVj7vEyjxjdufxZ0AkAb5m2LcLgAZxVOm7Je3IVFzHGJYhMQOLSvmiR0eVrFQIiX4zFDMUmamDXcFQJWcw85bF1wY6pgFWpFALJIkUQsN74%2BNV2Pdzn9%2BzvLf6YUdUPcPkU2sKsQJYbhHW9G1ZRB1CcBASavMBDl%2FsNhBvThsouuVb6a2wpowsFRwwhFWq2WJle8ZUGFkAEMGs%2FPGPt5%2BKRoO1pdwMRu7oUdZCixQxhipFYrP%2B9xRxt9mqBr7xXrZBFICVfaEmFT%2B2tKmWkdLMidGRZmLWGs3ohwWn6mwTiCZLCj0RtNrEp65%2F&X-Amz-Signature=f9ee60ba2a8864c19a1e008832a707a5e02e4d20bbc262b0ce5ca24df92f0ca3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![크레딧, 조공 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/14fcc257-93f2-41a4-beea-289258d1487f/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VIY723QY%2F20261109%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261109T045357Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFUaCXVzLXdlc3QtMiJGMEQCIBprZJ4e%2By6zHG%2FJ%2Bjbnw1fTfnr6u4y6kvJqNGEhtR%2F7AiBz7LCG%2FCWjt8qbilXKsmRYoQ8NshnbCWyDzD19TWzo5yr%2FAwgdEAAaDDYzNzQyMzE4MzgwNSIMNtvArfcIddEmjmSXKtwDFC0WNrJ2lc6NmYuADWyslwbQwyvDnSCYtyKzD1VwFJRnBgn4Qv9Y3pt%2FierWLUUh7yrWdlkhkT1GUlE5EnMvO%2F%2B2m%2FbKrynRZL7Kq5R3KGdNIJ0T6N0RCehMQInEar96vCv5LbXne0qS%2FJV7rspYlLJYsy%2BAl0V8Syz9WCB07CuVKfHwMZvPbo9eIRt3s4a0OhCejY5xqhL4m1pozSlwFagIOy7cZXYKxeJz1oet8tqYzTdzmsbDOY7IfT9gofcXgHVE8j3i1spmEugBcqxATQniM1F9IgYaIltMxA9CluYuQfk5wZvpnj2Bl9uCnwbswxbhy3T6qhFhIxok%2BfNscEIi9MCe25sNkludwJ9UfO5NTHqwWGKzwyVOwzmPp7EPAz8s1DwJnbnC5HXdGa%2B%2FxwuK4z07k6AhtwM519TGI%2FuUoNgQunxIqP%2BjS37D2BlSGC%2FrSjPhWaO3ApbaKS6aBIbQLvLza09Aa0BUhj6NH4ZY5Ms24OZlgoKKqdzeqidRKiLG%2Be3IdGY8RqWnTvBpiZPqJ4yFdcvt7tHfZufXgzTVj7vEyjxjdufxZ0AkAb5m2LcLgAZxVOm7Je3IVFzHGJYhMQOLSvmiR0eVrFQIiX4zFDMUmamDXcFQJWcw85bF1wY6pgFWpFALJIkUQsN74%2BNV2Pdzn9%2BzvLf6YUdUPcPkU2sKsQJYbhHW9G1ZRB1CcBASavMBDl%2FsNhBvThsouuVb6a2wpowsFRwwhFWq2WJle8ZUGFkAEMGs%2FPGPt5%2BKRoO1pdwMRu7oUdZCixQxhipFYrP%2B9xRxt9mqBr7xXrZBFICVfaEmFT%2B2tKmWkdLMidGRZmLWGs3ohwWn6mwTiCZLCj0RtNrEp65%2F&X-Amz-Signature=d9258bfb314dffe2744f8d76130afc66e58e05782eb84b991e9de3fb47261b32&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![후원 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/90bf2e8c-87ca-4829-aff1-27be82131f4a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VIY723QY%2F20261109%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261109T045357Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFUaCXVzLXdlc3QtMiJGMEQCIBprZJ4e%2By6zHG%2FJ%2Bjbnw1fTfnr6u4y6kvJqNGEhtR%2F7AiBz7LCG%2FCWjt8qbilXKsmRYoQ8NshnbCWyDzD19TWzo5yr%2FAwgdEAAaDDYzNzQyMzE4MzgwNSIMNtvArfcIddEmjmSXKtwDFC0WNrJ2lc6NmYuADWyslwbQwyvDnSCYtyKzD1VwFJRnBgn4Qv9Y3pt%2FierWLUUh7yrWdlkhkT1GUlE5EnMvO%2F%2B2m%2FbKrynRZL7Kq5R3KGdNIJ0T6N0RCehMQInEar96vCv5LbXne0qS%2FJV7rspYlLJYsy%2BAl0V8Syz9WCB07CuVKfHwMZvPbo9eIRt3s4a0OhCejY5xqhL4m1pozSlwFagIOy7cZXYKxeJz1oet8tqYzTdzmsbDOY7IfT9gofcXgHVE8j3i1spmEugBcqxATQniM1F9IgYaIltMxA9CluYuQfk5wZvpnj2Bl9uCnwbswxbhy3T6qhFhIxok%2BfNscEIi9MCe25sNkludwJ9UfO5NTHqwWGKzwyVOwzmPp7EPAz8s1DwJnbnC5HXdGa%2B%2FxwuK4z07k6AhtwM519TGI%2FuUoNgQunxIqP%2BjS37D2BlSGC%2FrSjPhWaO3ApbaKS6aBIbQLvLza09Aa0BUhj6NH4ZY5Ms24OZlgoKKqdzeqidRKiLG%2Be3IdGY8RqWnTvBpiZPqJ4yFdcvt7tHfZufXgzTVj7vEyjxjdufxZ0AkAb5m2LcLgAZxVOm7Je3IVFzHGJYhMQOLSvmiR0eVrFQIiX4zFDMUmamDXcFQJWcw85bF1wY6pgFWpFALJIkUQsN74%2BNV2Pdzn9%2BzvLf6YUdUPcPkU2sKsQJYbhHW9G1ZRB1CcBASavMBDl%2FsNhBvThsouuVb6a2wpowsFRwwhFWq2WJle8ZUGFkAEMGs%2FPGPt5%2BKRoO1pdwMRu7oUdZCixQxhipFYrP%2B9xRxt9mqBr7xXrZBFICVfaEmFT%2B2tKmWkdLMidGRZmLWGs3ohwWn6mwTiCZLCj0RtNrEp65%2F&X-Amz-Signature=271b8413f53b26abaa5fe77098ecd044915dff427e9c79ce95daaecff2102f23&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Diagram_from_dbdiagram.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/c8ff27b9-8871-4002-ab2d-75445cadf6c6/Diagram_from_dbdiagram.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RDIX6WJO%2F20261109%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261109T045357Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFUaCXVzLXdlc3QtMiJHMEUCIHN3jKKefg%2FFk1dN09HOtAZGr9OG3C5FJDJyJ5%2FT8%2BvuAiEAuhjMsstlgrcHn89a9PrXHDLmRPeEc%2BeVfmgbnRA0HOMq%2FwMIHRAAGgw2Mzc0MjMxODM4MDUiDBJkC8OMKCQmWsSmiCrcA0zHa1a15EImIkF83XFoBBzCkUORFnaza6sEQQ1BMjyU%2BqeIJvjQQ0q5M6R0ieGMozrUc6UO5L%2ByY5QQpteEchDXpXjMXin%2F1kIEIxYuEENHbStNsn2qd2rGXkPkzTlcIMgATsEzf%2FE4N%2BbkDNyEz6xsTvEvRLKCIV8w20J3nDzzANFkOFlDXNnNnKnHO1gVXnyAVLb%2BllH2qzUSiKGv7tfxj4innZZAFHPuPVBST00VOWqeDGj6H2wQZyRXf%2Fivf86%2Ffef%2Biy%2FZWDWmesZtY7Lr9Iisw62Am%2BrLCdCXU%2BLKQa0sKUOHDRcrP1bBU75saDxKGOXqG3kxGGhGBVw20fnWAaCljzV1HBmQJshIHJdpc51hzuApI5d%2B85oJ9nFMSiT27PvitItIQPBGPyHfcRWqF6t%2BIAJT5iiufhR2OGGUvG05eIUClQqB%2BuUZ8zDh6HUgNhoeVZwelSTtLhqadk%2FXmn733%2F4ud59%2BQj0LhII8xM0dWx8h2qSYa5mGZ2xtlvrXB2P7gk9qZqIqiV32XR3sRaRzoAhg5Tnbyyc9KAXslYmaaC8yqWX9xq9b%2BRODkb8nHiP2IxY%2FBA5UCvI9FORfZ8hqo%2B%2FJq8OpB6B%2FP2wWB1pJc7A9mNmM4QzSMPeVxdcGOqUBOSdY%2FmB%2BeaFvMSoYjRtK2KlR0nZUfF6l0sGBIWuU6zLSsiK4pN5bVqptUIgebEnwTHGGm0doM1XB6vbWNj50TQZW5q0gvzn6RnkHlPrT6%2FMmq9fVSqLU5WThkOmJ66fqo8kVMbMp%2FCiBC7E5ECpVhnIDrRxtuu6LtZoSHcf3uZG%2Ftk363Vx9tAMwZx5ddLvGuRg65D%2BinpsRkXAiwt3m%2FPRWjE%2Bb&X-Amz-Signature=2ec5d3a7d7678df65b63b57c67dcbc2576cb4d3358f262ab085e3f708b24e129&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

