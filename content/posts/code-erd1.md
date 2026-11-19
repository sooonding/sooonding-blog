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

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/cf58a057-1d0c-4c87-9646-4c2a419ae386/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46635PBSWZW%2F20261119%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261119T060927Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEUaCXVzLXdlc3QtMiJIMEYCIQCHS6hzn89G%2B4ZWrPX4E2blEyPgikrVgtfDsvCrH4qzawIhAKJhBo7pdiuEI0mI137R8vwxJxQKlc%2FTODS7qhzvN6xqKv8DCA0QABoMNjM3NDIzMTgzODA1IgxVWbWAPFHuaPsCDcQq3ANCklZ4ZaPan%2B11whu2jFd3kKr9zQSYuS4m0yawHtqFQLiGQI3v9uR2ZTzQskbQR0Ul%2FH%2FJXiebCwdNIUkNnxRN285ygjds%2B4lD8LhmHcua1wfA7f3rpGJ60x3rVAAVMzxMwLp6IaMzF0jI07LrUo3vLMQ0xQjzOg9NvtU0hGxf4r5sT3HUZHKDvpJZAlG0SLJzZfiiDRX0dXir35KUwFgbaFRwOUaZ%2F0acms2kRFaZ4qix86Uz2SnzNiMs6K8r46cf8A6TSifow%2Bu%2F7koKrLTmTAr1Bc%2F2sR66rzZm1tsCJGCKAR%2Fv5Hwr9ayS%2FNY9aNcWeOkPtvr5UXUJ8iOll92Ed8oeCa%2FIoJZU%2BSjZovh%2BV3UWAh3Hs3Cq1ek4%2BuNuT7JXLcO7Two6Z6kRBbeWh%2Fs3i5%2BKN5le5HiailkJAPErbRdp0ZWN9RWlOBZbp7MqH70Ns93k2f0uyn1X0VRRurSXQjPKlZCZgPavwGvM8aD466s6JVUu6du6RZhEvLlc087psErk4imDsDkZR%2BBktDD10E85XkbdbsXd8YWH81kT90J%2BxyAsEWa4DhzjgJ22sXLgPTPKtOt9TaEN9pbZA%2FBXt1w1GTnmE%2BhYxiV894L6xXnk7I%2FJOwvGp8ZF%2FzDCi%2FrXBjqkARCOcVKwk7xuHfPLoE%2BDVAoF%2F4Fdu8w%2Bf%2Fvdcg8OuVp%2BpBCCDQhrTXboScRKoBdvrhFIuRNTdVwG%2FTyGbdvXd8wgfDLZlFmJ9vOafaICkqMJHdywNuz7TMz3chitpPXDM0eMk8COjHFrbRx5OpOW%2FAQOVZ1B6ntJXxn1xIjHGD2%2FpVUa8leNGahH5OcXxY4Z2NwXoLlod3qvzmdNc%2FGYxI6lXJu0&X-Amz-Signature=056c665d0598d1fa64639b6074817a7f9b0d18e06d9186da4752874120800b5b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


### 데이터 명세서


    ![유저(사용자) 테이블 : 사용자 정보를 관리하는 테이블 username에 UNIQUE 제약조건을 추가하여 중복 가입 방지 프로필 이미지는 선택적 기입 가능하게 설계](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ac91cfb1-8136-4129-bfaf-c75363d81147/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UC2NRV3Y%2F20261119%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261119T060927Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEUaCXVzLXdlc3QtMiJHMEUCIArUnuNWBSSBIZAKeN31C6IEYP%2BSqQ2hkMjcTxdZSAnfAiEAsFmE9TpOMxvR3fw%2FuL9Ivi3WgokguvGXI543eJqwOv8q%2FwMIDhAAGgw2Mzc0MjMxODM4MDUiDAVp7Xel4fnBzKzXqSrcAzUtyYu1RtxjVfB3symrx46x%2FoUv2SccPW9oMV9qmtvQ40Cr4MKBTzyY%2FG4ulWRb2q1ij2wZdoTZlxj3QxPlasLM%2FUCN5WQwU0%2FSh9WW4U9EhMgESxLUCxvO6frBV0by7oY8IblhPQgt1KP6R5CLfA8r4%2Fn032Yu49yi82ajysws1nxwbst2cmTxCFxUqrp8js5FO%2Bbu5VsvDy%2FgL9w%2B%2BBdka9AWFxsqwvyaIppPrAoQ7BzNx5q7LQFcFz%2FFtyY4Jccc2npCcm%2F8IuM3M3oyOY7dSu8XVp9xF8PFCaIwpLYpU%2F6Ip51%2BiBNW353tC%2FlelERqN%2B3B4Tn2Peh8hvHaCZk9eHRHhst%2FhVlcrBFBo2hv%2B%2BUAUe4n%2B0Z5sJkhRJx8F9KuaddmPOVq1WG6FQ9vZvVysFXS3XFYE5RUitMaLT4voVLNSGI3KhKsVeBrV%2Fnv7UCAhgnZEVe3lrcki99pv2hcI5zUB8Qm0D%2BhBtdhEhGZEZJ281UyAbyXXiuwv5JLG94vpHf%2FIMUOFo%2BuhrrUdysTfVvhxoZ4GvC7QTarausPxavZyWDYw7vPLSG4kCPfu%2Fubu9nlMLn34dUAC9yPxDp%2FV5xp6hxf28fERdqHqrrKblngd7qWvBwpu498MIeL%2BtcGOqUBiX0LXSP3e%2Fkw%2BadaCRzgw3IygvDKfSNXcXI40TrqtrbQ05A7OPpnaB8HHaQorEJcbUb8RO4xeLJ32Itv2K%2Bk63NErAxeVZrFOGYIImcJvmbBasaUcPBAsX4bjBHntyMSUkCPn71U6vYRLYS14BbU22U8pxq3YgoM0Giy7l9eOyXrisYyt51E%2BRllfevpiSmda3FNH3x3QhhFcejVEIRexmHcJXnK&X-Amz-Signature=7314527d75adc1ce5bd05eac25556f033653e534d267e3f826e4aab6275cc2e1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![아티스트 테이블 artist_company는 NULL 허용 (독립 아티스트 고려), 데뷔일을 별도로 관리하여 연차별 분류 가능](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/9bdcd9f5-6777-4650-9389-febdfaae1a9c/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UC2NRV3Y%2F20261119%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261119T060927Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEUaCXVzLXdlc3QtMiJHMEUCIArUnuNWBSSBIZAKeN31C6IEYP%2BSqQ2hkMjcTxdZSAnfAiEAsFmE9TpOMxvR3fw%2FuL9Ivi3WgokguvGXI543eJqwOv8q%2FwMIDhAAGgw2Mzc0MjMxODM4MDUiDAVp7Xel4fnBzKzXqSrcAzUtyYu1RtxjVfB3symrx46x%2FoUv2SccPW9oMV9qmtvQ40Cr4MKBTzyY%2FG4ulWRb2q1ij2wZdoTZlxj3QxPlasLM%2FUCN5WQwU0%2FSh9WW4U9EhMgESxLUCxvO6frBV0by7oY8IblhPQgt1KP6R5CLfA8r4%2Fn032Yu49yi82ajysws1nxwbst2cmTxCFxUqrp8js5FO%2Bbu5VsvDy%2FgL9w%2B%2BBdka9AWFxsqwvyaIppPrAoQ7BzNx5q7LQFcFz%2FFtyY4Jccc2npCcm%2F8IuM3M3oyOY7dSu8XVp9xF8PFCaIwpLYpU%2F6Ip51%2BiBNW353tC%2FlelERqN%2B3B4Tn2Peh8hvHaCZk9eHRHhst%2FhVlcrBFBo2hv%2B%2BUAUe4n%2B0Z5sJkhRJx8F9KuaddmPOVq1WG6FQ9vZvVysFXS3XFYE5RUitMaLT4voVLNSGI3KhKsVeBrV%2Fnv7UCAhgnZEVe3lrcki99pv2hcI5zUB8Qm0D%2BhBtdhEhGZEZJ281UyAbyXXiuwv5JLG94vpHf%2FIMUOFo%2BuhrrUdysTfVvhxoZ4GvC7QTarausPxavZyWDYw7vPLSG4kCPfu%2Fubu9nlMLn34dUAC9yPxDp%2FV5xp6hxf28fERdqHqrrKblngd7qWvBwpu498MIeL%2BtcGOqUBiX0LXSP3e%2Fkw%2BadaCRzgw3IygvDKfSNXcXI40TrqtrbQ05A7OPpnaB8HHaQorEJcbUb8RO4xeLJ32Itv2K%2Bk63NErAxeVZrFOGYIImcJvmbBasaUcPBAsX4bjBHntyMSUkCPn71U6vYRLYS14BbU22U8pxq3YgoM0Giy7l9eOyXrisYyt51E%2BRllfevpiSmda3FNH3x3QhhFcejVEIRexmHcJXnK&X-Amz-Signature=f03ac34060f9a1e2eb2006627adbdc45879cd067eba5c6ff4afb249a3b715543&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![팔로우, 투표 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/3afd5fac-9dc9-4207-94aa-f93e592c1fc7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UC2NRV3Y%2F20261119%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261119T060927Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEUaCXVzLXdlc3QtMiJHMEUCIArUnuNWBSSBIZAKeN31C6IEYP%2BSqQ2hkMjcTxdZSAnfAiEAsFmE9TpOMxvR3fw%2FuL9Ivi3WgokguvGXI543eJqwOv8q%2FwMIDhAAGgw2Mzc0MjMxODM4MDUiDAVp7Xel4fnBzKzXqSrcAzUtyYu1RtxjVfB3symrx46x%2FoUv2SccPW9oMV9qmtvQ40Cr4MKBTzyY%2FG4ulWRb2q1ij2wZdoTZlxj3QxPlasLM%2FUCN5WQwU0%2FSh9WW4U9EhMgESxLUCxvO6frBV0by7oY8IblhPQgt1KP6R5CLfA8r4%2Fn032Yu49yi82ajysws1nxwbst2cmTxCFxUqrp8js5FO%2Bbu5VsvDy%2FgL9w%2B%2BBdka9AWFxsqwvyaIppPrAoQ7BzNx5q7LQFcFz%2FFtyY4Jccc2npCcm%2F8IuM3M3oyOY7dSu8XVp9xF8PFCaIwpLYpU%2F6Ip51%2BiBNW353tC%2FlelERqN%2B3B4Tn2Peh8hvHaCZk9eHRHhst%2FhVlcrBFBo2hv%2B%2BUAUe4n%2B0Z5sJkhRJx8F9KuaddmPOVq1WG6FQ9vZvVysFXS3XFYE5RUitMaLT4voVLNSGI3KhKsVeBrV%2Fnv7UCAhgnZEVe3lrcki99pv2hcI5zUB8Qm0D%2BhBtdhEhGZEZJ281UyAbyXXiuwv5JLG94vpHf%2FIMUOFo%2BuhrrUdysTfVvhxoZ4GvC7QTarausPxavZyWDYw7vPLSG4kCPfu%2Fubu9nlMLn34dUAC9yPxDp%2FV5xp6hxf28fERdqHqrrKblngd7qWvBwpu498MIeL%2BtcGOqUBiX0LXSP3e%2Fkw%2BadaCRzgw3IygvDKfSNXcXI40TrqtrbQ05A7OPpnaB8HHaQorEJcbUb8RO4xeLJ32Itv2K%2Bk63NErAxeVZrFOGYIImcJvmbBasaUcPBAsX4bjBHntyMSUkCPn71U6vYRLYS14BbU22U8pxq3YgoM0Giy7l9eOyXrisYyt51E%2BRllfevpiSmda3FNH3x3QhhFcejVEIRexmHcJXnK&X-Amz-Signature=01f9509f013772ab7be203cfe1eb1266e9cd67cced0dfa4407361af70156ea57&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![크레딧, 조공 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/14fcc257-93f2-41a4-beea-289258d1487f/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UC2NRV3Y%2F20261119%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261119T060927Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEUaCXVzLXdlc3QtMiJHMEUCIArUnuNWBSSBIZAKeN31C6IEYP%2BSqQ2hkMjcTxdZSAnfAiEAsFmE9TpOMxvR3fw%2FuL9Ivi3WgokguvGXI543eJqwOv8q%2FwMIDhAAGgw2Mzc0MjMxODM4MDUiDAVp7Xel4fnBzKzXqSrcAzUtyYu1RtxjVfB3symrx46x%2FoUv2SccPW9oMV9qmtvQ40Cr4MKBTzyY%2FG4ulWRb2q1ij2wZdoTZlxj3QxPlasLM%2FUCN5WQwU0%2FSh9WW4U9EhMgESxLUCxvO6frBV0by7oY8IblhPQgt1KP6R5CLfA8r4%2Fn032Yu49yi82ajysws1nxwbst2cmTxCFxUqrp8js5FO%2Bbu5VsvDy%2FgL9w%2B%2BBdka9AWFxsqwvyaIppPrAoQ7BzNx5q7LQFcFz%2FFtyY4Jccc2npCcm%2F8IuM3M3oyOY7dSu8XVp9xF8PFCaIwpLYpU%2F6Ip51%2BiBNW353tC%2FlelERqN%2B3B4Tn2Peh8hvHaCZk9eHRHhst%2FhVlcrBFBo2hv%2B%2BUAUe4n%2B0Z5sJkhRJx8F9KuaddmPOVq1WG6FQ9vZvVysFXS3XFYE5RUitMaLT4voVLNSGI3KhKsVeBrV%2Fnv7UCAhgnZEVe3lrcki99pv2hcI5zUB8Qm0D%2BhBtdhEhGZEZJ281UyAbyXXiuwv5JLG94vpHf%2FIMUOFo%2BuhrrUdysTfVvhxoZ4GvC7QTarausPxavZyWDYw7vPLSG4kCPfu%2Fubu9nlMLn34dUAC9yPxDp%2FV5xp6hxf28fERdqHqrrKblngd7qWvBwpu498MIeL%2BtcGOqUBiX0LXSP3e%2Fkw%2BadaCRzgw3IygvDKfSNXcXI40TrqtrbQ05A7OPpnaB8HHaQorEJcbUb8RO4xeLJ32Itv2K%2Bk63NErAxeVZrFOGYIImcJvmbBasaUcPBAsX4bjBHntyMSUkCPn71U6vYRLYS14BbU22U8pxq3YgoM0Giy7l9eOyXrisYyt51E%2BRllfevpiSmda3FNH3x3QhhFcejVEIRexmHcJXnK&X-Amz-Signature=082c011e664d3ff8a8bbd41e60fc29e4d1a51d64b4b3bd18e0c0b6f06a77c62d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![후원 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/90bf2e8c-87ca-4829-aff1-27be82131f4a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UC2NRV3Y%2F20261119%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261119T060927Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEUaCXVzLXdlc3QtMiJHMEUCIArUnuNWBSSBIZAKeN31C6IEYP%2BSqQ2hkMjcTxdZSAnfAiEAsFmE9TpOMxvR3fw%2FuL9Ivi3WgokguvGXI543eJqwOv8q%2FwMIDhAAGgw2Mzc0MjMxODM4MDUiDAVp7Xel4fnBzKzXqSrcAzUtyYu1RtxjVfB3symrx46x%2FoUv2SccPW9oMV9qmtvQ40Cr4MKBTzyY%2FG4ulWRb2q1ij2wZdoTZlxj3QxPlasLM%2FUCN5WQwU0%2FSh9WW4U9EhMgESxLUCxvO6frBV0by7oY8IblhPQgt1KP6R5CLfA8r4%2Fn032Yu49yi82ajysws1nxwbst2cmTxCFxUqrp8js5FO%2Bbu5VsvDy%2FgL9w%2B%2BBdka9AWFxsqwvyaIppPrAoQ7BzNx5q7LQFcFz%2FFtyY4Jccc2npCcm%2F8IuM3M3oyOY7dSu8XVp9xF8PFCaIwpLYpU%2F6Ip51%2BiBNW353tC%2FlelERqN%2B3B4Tn2Peh8hvHaCZk9eHRHhst%2FhVlcrBFBo2hv%2B%2BUAUe4n%2B0Z5sJkhRJx8F9KuaddmPOVq1WG6FQ9vZvVysFXS3XFYE5RUitMaLT4voVLNSGI3KhKsVeBrV%2Fnv7UCAhgnZEVe3lrcki99pv2hcI5zUB8Qm0D%2BhBtdhEhGZEZJ281UyAbyXXiuwv5JLG94vpHf%2FIMUOFo%2BuhrrUdysTfVvhxoZ4GvC7QTarausPxavZyWDYw7vPLSG4kCPfu%2Fubu9nlMLn34dUAC9yPxDp%2FV5xp6hxf28fERdqHqrrKblngd7qWvBwpu498MIeL%2BtcGOqUBiX0LXSP3e%2Fkw%2BadaCRzgw3IygvDKfSNXcXI40TrqtrbQ05A7OPpnaB8HHaQorEJcbUb8RO4xeLJ32Itv2K%2Bk63NErAxeVZrFOGYIImcJvmbBasaUcPBAsX4bjBHntyMSUkCPn71U6vYRLYS14BbU22U8pxq3YgoM0Giy7l9eOyXrisYyt51E%2BRllfevpiSmda3FNH3x3QhhFcejVEIRexmHcJXnK&X-Amz-Signature=8154d82266c397fcda4e2b5039862c02e58a8355d3555ce853e728f507ff26b7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Diagram_from_dbdiagram.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/c8ff27b9-8871-4002-ab2d-75445cadf6c6/Diagram_from_dbdiagram.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46635PBSWZW%2F20261119%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261119T060927Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEUaCXVzLXdlc3QtMiJIMEYCIQCHS6hzn89G%2B4ZWrPX4E2blEyPgikrVgtfDsvCrH4qzawIhAKJhBo7pdiuEI0mI137R8vwxJxQKlc%2FTODS7qhzvN6xqKv8DCA0QABoMNjM3NDIzMTgzODA1IgxVWbWAPFHuaPsCDcQq3ANCklZ4ZaPan%2B11whu2jFd3kKr9zQSYuS4m0yawHtqFQLiGQI3v9uR2ZTzQskbQR0Ul%2FH%2FJXiebCwdNIUkNnxRN285ygjds%2B4lD8LhmHcua1wfA7f3rpGJ60x3rVAAVMzxMwLp6IaMzF0jI07LrUo3vLMQ0xQjzOg9NvtU0hGxf4r5sT3HUZHKDvpJZAlG0SLJzZfiiDRX0dXir35KUwFgbaFRwOUaZ%2F0acms2kRFaZ4qix86Uz2SnzNiMs6K8r46cf8A6TSifow%2Bu%2F7koKrLTmTAr1Bc%2F2sR66rzZm1tsCJGCKAR%2Fv5Hwr9ayS%2FNY9aNcWeOkPtvr5UXUJ8iOll92Ed8oeCa%2FIoJZU%2BSjZovh%2BV3UWAh3Hs3Cq1ek4%2BuNuT7JXLcO7Two6Z6kRBbeWh%2Fs3i5%2BKN5le5HiailkJAPErbRdp0ZWN9RWlOBZbp7MqH70Ns93k2f0uyn1X0VRRurSXQjPKlZCZgPavwGvM8aD466s6JVUu6du6RZhEvLlc087psErk4imDsDkZR%2BBktDD10E85XkbdbsXd8YWH81kT90J%2BxyAsEWa4DhzjgJ22sXLgPTPKtOt9TaEN9pbZA%2FBXt1w1GTnmE%2BhYxiV894L6xXnk7I%2FJOwvGp8ZF%2FzDCi%2FrXBjqkARCOcVKwk7xuHfPLoE%2BDVAoF%2F4Fdu8w%2Bf%2Fvdcg8OuVp%2BpBCCDQhrTXboScRKoBdvrhFIuRNTdVwG%2FTyGbdvXd8wgfDLZlFmJ9vOafaICkqMJHdywNuz7TMz3chitpPXDM0eMk8COjHFrbRx5OpOW%2FAQOVZ1B6ntJXxn1xIjHGD2%2FpVUa8leNGahH5OcXxY4Z2NwXoLlod3qvzmdNc%2FGYxI6lXJu0&X-Amz-Signature=f35b3c2379c504f88aa516d4132f6ca62e1b1344f6bf87b73df37d5c5b5e6e7d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

