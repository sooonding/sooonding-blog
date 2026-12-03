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

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/cf58a057-1d0c-4c87-9646-4c2a419ae386/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TDYHUBHC%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T235816Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDn1eeiVBuYsNd%2BOc6LvoANazUJr1J5HE2QNrbygdNbEAIgAw9iHQ2RC%2BM0dpbKK6Uf7Ne5p4ZrOX43yLvVqdWE0bEq%2FwMIcBAAGgw2Mzc0MjMxODM4MDUiDH1NzuL8OcXvTBsK2ircA%2BQ0zR0Yl%2FQCZiMv9xRnTHghDSwdCqCDF742SL1UQQVKm0oLVn%2BII%2B76tF3HU4O9h0bMGrZ5JNvMYmrEkfihVKP6EsyVZSF%2Bd1H%2BrC7TC7s8sd0fpeS44SUwSemLjH0UguPy%2F5W7WVWIQO1ZhVXEpAY2iogTa8xQuk9eH%2BWUlHcHk6RB2NSxVIj6UHPOUUcHdAp9N%2FLUeX8YBaTlH4e98o7rsTt7lvZAF4zhKvuZ0N4jgRYPBTM56pnhFHen0doy7AKUevyO4tU8%2B2EBMPxPci7lklquNPZM21sD8%2FgfHxWPY9szIcjxOw1bMlSYA0B7XPlgnLJCyU0KZsvyhKFbuUTvyB01%2FPRc5432nQGmzl44aOrPaRd0TLCwep3KNzhQsWKfWeWFXbgxo8sPXEV22S8PPyvsVyB8p43zDmx%2BYqHG6NTbVmEbs3ObnjF2d0NjWMWIDZ2i1EpwOwY8RchA4IgESuAMWqWgBe8RCEE%2FzSsru0wylyIAXTrDAV7fGme5wSCN6%2BydmsjgEcu9pZHdQhqb4za8x3NBRtqHDkO66MlUPiw0FMss3Hlbc0waB%2FCjrwhB%2FcRHcjjZUc8tnSoMYRr595KfNYJtTIt2xnIrjPFF2rr%2FpUX3Tg72hHDpMMznx9gGOqUBXo4m7qP8OCGrlSiCGkP1IAzVbOwulH3%2Fqz5RPQ2ypyWkku7vg9tFgqj3MdE20EpekrnxXKCnbjzk4aUtSLA41FN4kfWvFhArQpVkR%2F6%2BjnZd75Tptw9%2BBYIYd%2Feh7YKyuXjzini1b%2BQX%2FGyWO50trV9JjwZbl9ppoky9piDCn%2FmGB%2BOAZGGSOPevPHr5Tf2S%2FFFnCBrW9XIVHs2GIoR46vd0%2BtKW&X-Amz-Signature=6eb33a1569ba90ccf501975c5cec91893937384eef3589ab1952cac6e049b798&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


### 데이터 명세서


    ![유저(사용자) 테이블 : 사용자 정보를 관리하는 테이블 username에 UNIQUE 제약조건을 추가하여 중복 가입 방지 프로필 이미지는 선택적 기입 가능하게 설계](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ac91cfb1-8136-4129-bfaf-c75363d81147/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S35ZDSJ5%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T235816Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDRnTJw7seeaa6%2BHp6yCiWYu%2FBY%2BuIUZ%2BQYlwfqG2UBhwIhAIHB%2Fy31hGvfLIn%2FCBKbfHK3nlWfvI5%2FMGJ0dWIcfXrbKv8DCHAQABoMNjM3NDIzMTgzODA1IgxD4nFWOT6FUEZZVX0q3ANckpahQuii0y7opXQ5s2cN1Bqj%2FiJ68ZcR0NXvrRa6uWHHVJXQqgOweEsteNxW9zEw3tCBL9Vj4RYdKiUfL1HCcSrnddHH3GuJrPYpA1Oq3SqAwkiaCq0pjE%2B1Q3TvNHI%2Fl11RLFS3ZvqcMo%2BW%2BTe7T3El1NxVU4oQzVBS5%2Fbr5w5UuVlUURSACoEpAnQOo2gE15wfIa5iXRvZ9AqUfVssOfnbNyfnmfTvh3%2FY%2BCniH1yew74uwV51BxRNIjTCAbImTbaMsNRtT1sUkpp46qGsvNodz4xYeaYFm3s0jaODNim%2BA5t6byGulktOHMs%2FZ0ULdF6Nx%2B4PyGqRYa%2F4QtsjgJ7V1W0hl6kZpm9mha%2FBOLNDZrybFUy0nI%2FCJWUCl2DLJzfirdZOiqoHvOUgXmTGdhnb7v4uyYKNos7d%2BPrvMtN7ZzP1ehiyBILQk7KdUihTdDYs0kSeitzFeHV%2BkXMW60Bu2COYHo3EopfMweHT3PjciEMK9AXwHWW3oXkcclDnY6EROvvyE4i2M3sHWQUwc4gapSKau%2B9VTPZ4L8i1GNMAHD1EwTsn%2FY2Tm8Hy0IJDl3%2B9%2B3EynTmB%2BAJMoGjNwqiz3kzmhqca3%2FGhDIjCj2Pu%2Fgcy5IwXTTl0SDDU58fYBjqkATAyYJLe6%2B%2BeLKBOR38NgYjsOGNjiQgcSGF7OhItG8stwWNV09VHaIaeqKQtriuKWM8zWw%2Fp1EApV0FZZZ45FlHFCPKVNhO2lsol1%2FFcetpCY2I%2FotybmpwIVVV51KavydR%2F3WcKAJBGPz3ZWp%2BtfRHCp6ujm%2Bg5Ifkf5FOKsgDSj8wJYCPZ39zYiDhYfhJAVIK8jPSA5RZkraJNWrS8YfOnLPog&X-Amz-Signature=4bad4307705711dbb318fe79bc51d65df6782d9ec7ead58590160375d2b967e9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![아티스트 테이블 artist_company는 NULL 허용 (독립 아티스트 고려), 데뷔일을 별도로 관리하여 연차별 분류 가능](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/9bdcd9f5-6777-4650-9389-febdfaae1a9c/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S35ZDSJ5%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T235816Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDRnTJw7seeaa6%2BHp6yCiWYu%2FBY%2BuIUZ%2BQYlwfqG2UBhwIhAIHB%2Fy31hGvfLIn%2FCBKbfHK3nlWfvI5%2FMGJ0dWIcfXrbKv8DCHAQABoMNjM3NDIzMTgzODA1IgxD4nFWOT6FUEZZVX0q3ANckpahQuii0y7opXQ5s2cN1Bqj%2FiJ68ZcR0NXvrRa6uWHHVJXQqgOweEsteNxW9zEw3tCBL9Vj4RYdKiUfL1HCcSrnddHH3GuJrPYpA1Oq3SqAwkiaCq0pjE%2B1Q3TvNHI%2Fl11RLFS3ZvqcMo%2BW%2BTe7T3El1NxVU4oQzVBS5%2Fbr5w5UuVlUURSACoEpAnQOo2gE15wfIa5iXRvZ9AqUfVssOfnbNyfnmfTvh3%2FY%2BCniH1yew74uwV51BxRNIjTCAbImTbaMsNRtT1sUkpp46qGsvNodz4xYeaYFm3s0jaODNim%2BA5t6byGulktOHMs%2FZ0ULdF6Nx%2B4PyGqRYa%2F4QtsjgJ7V1W0hl6kZpm9mha%2FBOLNDZrybFUy0nI%2FCJWUCl2DLJzfirdZOiqoHvOUgXmTGdhnb7v4uyYKNos7d%2BPrvMtN7ZzP1ehiyBILQk7KdUihTdDYs0kSeitzFeHV%2BkXMW60Bu2COYHo3EopfMweHT3PjciEMK9AXwHWW3oXkcclDnY6EROvvyE4i2M3sHWQUwc4gapSKau%2B9VTPZ4L8i1GNMAHD1EwTsn%2FY2Tm8Hy0IJDl3%2B9%2B3EynTmB%2BAJMoGjNwqiz3kzmhqca3%2FGhDIjCj2Pu%2Fgcy5IwXTTl0SDDU58fYBjqkATAyYJLe6%2B%2BeLKBOR38NgYjsOGNjiQgcSGF7OhItG8stwWNV09VHaIaeqKQtriuKWM8zWw%2Fp1EApV0FZZZ45FlHFCPKVNhO2lsol1%2FFcetpCY2I%2FotybmpwIVVV51KavydR%2F3WcKAJBGPz3ZWp%2BtfRHCp6ujm%2Bg5Ifkf5FOKsgDSj8wJYCPZ39zYiDhYfhJAVIK8jPSA5RZkraJNWrS8YfOnLPog&X-Amz-Signature=d98a72ad8fa80092a6a1e4d7c3f2d55f1e98b936a1aa9e5883601b4d34f9b4ef&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![팔로우, 투표 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/3afd5fac-9dc9-4207-94aa-f93e592c1fc7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S35ZDSJ5%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T235816Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDRnTJw7seeaa6%2BHp6yCiWYu%2FBY%2BuIUZ%2BQYlwfqG2UBhwIhAIHB%2Fy31hGvfLIn%2FCBKbfHK3nlWfvI5%2FMGJ0dWIcfXrbKv8DCHAQABoMNjM3NDIzMTgzODA1IgxD4nFWOT6FUEZZVX0q3ANckpahQuii0y7opXQ5s2cN1Bqj%2FiJ68ZcR0NXvrRa6uWHHVJXQqgOweEsteNxW9zEw3tCBL9Vj4RYdKiUfL1HCcSrnddHH3GuJrPYpA1Oq3SqAwkiaCq0pjE%2B1Q3TvNHI%2Fl11RLFS3ZvqcMo%2BW%2BTe7T3El1NxVU4oQzVBS5%2Fbr5w5UuVlUURSACoEpAnQOo2gE15wfIa5iXRvZ9AqUfVssOfnbNyfnmfTvh3%2FY%2BCniH1yew74uwV51BxRNIjTCAbImTbaMsNRtT1sUkpp46qGsvNodz4xYeaYFm3s0jaODNim%2BA5t6byGulktOHMs%2FZ0ULdF6Nx%2B4PyGqRYa%2F4QtsjgJ7V1W0hl6kZpm9mha%2FBOLNDZrybFUy0nI%2FCJWUCl2DLJzfirdZOiqoHvOUgXmTGdhnb7v4uyYKNos7d%2BPrvMtN7ZzP1ehiyBILQk7KdUihTdDYs0kSeitzFeHV%2BkXMW60Bu2COYHo3EopfMweHT3PjciEMK9AXwHWW3oXkcclDnY6EROvvyE4i2M3sHWQUwc4gapSKau%2B9VTPZ4L8i1GNMAHD1EwTsn%2FY2Tm8Hy0IJDl3%2B9%2B3EynTmB%2BAJMoGjNwqiz3kzmhqca3%2FGhDIjCj2Pu%2Fgcy5IwXTTl0SDDU58fYBjqkATAyYJLe6%2B%2BeLKBOR38NgYjsOGNjiQgcSGF7OhItG8stwWNV09VHaIaeqKQtriuKWM8zWw%2Fp1EApV0FZZZ45FlHFCPKVNhO2lsol1%2FFcetpCY2I%2FotybmpwIVVV51KavydR%2F3WcKAJBGPz3ZWp%2BtfRHCp6ujm%2Bg5Ifkf5FOKsgDSj8wJYCPZ39zYiDhYfhJAVIK8jPSA5RZkraJNWrS8YfOnLPog&X-Amz-Signature=50286f6cb000d02ea2122941c4b4ececb63ae0179e54d273424f076330b2cb32&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![크레딧, 조공 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/14fcc257-93f2-41a4-beea-289258d1487f/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S35ZDSJ5%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T235816Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDRnTJw7seeaa6%2BHp6yCiWYu%2FBY%2BuIUZ%2BQYlwfqG2UBhwIhAIHB%2Fy31hGvfLIn%2FCBKbfHK3nlWfvI5%2FMGJ0dWIcfXrbKv8DCHAQABoMNjM3NDIzMTgzODA1IgxD4nFWOT6FUEZZVX0q3ANckpahQuii0y7opXQ5s2cN1Bqj%2FiJ68ZcR0NXvrRa6uWHHVJXQqgOweEsteNxW9zEw3tCBL9Vj4RYdKiUfL1HCcSrnddHH3GuJrPYpA1Oq3SqAwkiaCq0pjE%2B1Q3TvNHI%2Fl11RLFS3ZvqcMo%2BW%2BTe7T3El1NxVU4oQzVBS5%2Fbr5w5UuVlUURSACoEpAnQOo2gE15wfIa5iXRvZ9AqUfVssOfnbNyfnmfTvh3%2FY%2BCniH1yew74uwV51BxRNIjTCAbImTbaMsNRtT1sUkpp46qGsvNodz4xYeaYFm3s0jaODNim%2BA5t6byGulktOHMs%2FZ0ULdF6Nx%2B4PyGqRYa%2F4QtsjgJ7V1W0hl6kZpm9mha%2FBOLNDZrybFUy0nI%2FCJWUCl2DLJzfirdZOiqoHvOUgXmTGdhnb7v4uyYKNos7d%2BPrvMtN7ZzP1ehiyBILQk7KdUihTdDYs0kSeitzFeHV%2BkXMW60Bu2COYHo3EopfMweHT3PjciEMK9AXwHWW3oXkcclDnY6EROvvyE4i2M3sHWQUwc4gapSKau%2B9VTPZ4L8i1GNMAHD1EwTsn%2FY2Tm8Hy0IJDl3%2B9%2B3EynTmB%2BAJMoGjNwqiz3kzmhqca3%2FGhDIjCj2Pu%2Fgcy5IwXTTl0SDDU58fYBjqkATAyYJLe6%2B%2BeLKBOR38NgYjsOGNjiQgcSGF7OhItG8stwWNV09VHaIaeqKQtriuKWM8zWw%2Fp1EApV0FZZZ45FlHFCPKVNhO2lsol1%2FFcetpCY2I%2FotybmpwIVVV51KavydR%2F3WcKAJBGPz3ZWp%2BtfRHCp6ujm%2Bg5Ifkf5FOKsgDSj8wJYCPZ39zYiDhYfhJAVIK8jPSA5RZkraJNWrS8YfOnLPog&X-Amz-Signature=52b6427464b4fd595c1c669c3217be61ed7ada2fcca21a7dcb8c02731092bfb4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![후원 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/90bf2e8c-87ca-4829-aff1-27be82131f4a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S35ZDSJ5%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T235816Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDRnTJw7seeaa6%2BHp6yCiWYu%2FBY%2BuIUZ%2BQYlwfqG2UBhwIhAIHB%2Fy31hGvfLIn%2FCBKbfHK3nlWfvI5%2FMGJ0dWIcfXrbKv8DCHAQABoMNjM3NDIzMTgzODA1IgxD4nFWOT6FUEZZVX0q3ANckpahQuii0y7opXQ5s2cN1Bqj%2FiJ68ZcR0NXvrRa6uWHHVJXQqgOweEsteNxW9zEw3tCBL9Vj4RYdKiUfL1HCcSrnddHH3GuJrPYpA1Oq3SqAwkiaCq0pjE%2B1Q3TvNHI%2Fl11RLFS3ZvqcMo%2BW%2BTe7T3El1NxVU4oQzVBS5%2Fbr5w5UuVlUURSACoEpAnQOo2gE15wfIa5iXRvZ9AqUfVssOfnbNyfnmfTvh3%2FY%2BCniH1yew74uwV51BxRNIjTCAbImTbaMsNRtT1sUkpp46qGsvNodz4xYeaYFm3s0jaODNim%2BA5t6byGulktOHMs%2FZ0ULdF6Nx%2B4PyGqRYa%2F4QtsjgJ7V1W0hl6kZpm9mha%2FBOLNDZrybFUy0nI%2FCJWUCl2DLJzfirdZOiqoHvOUgXmTGdhnb7v4uyYKNos7d%2BPrvMtN7ZzP1ehiyBILQk7KdUihTdDYs0kSeitzFeHV%2BkXMW60Bu2COYHo3EopfMweHT3PjciEMK9AXwHWW3oXkcclDnY6EROvvyE4i2M3sHWQUwc4gapSKau%2B9VTPZ4L8i1GNMAHD1EwTsn%2FY2Tm8Hy0IJDl3%2B9%2B3EynTmB%2BAJMoGjNwqiz3kzmhqca3%2FGhDIjCj2Pu%2Fgcy5IwXTTl0SDDU58fYBjqkATAyYJLe6%2B%2BeLKBOR38NgYjsOGNjiQgcSGF7OhItG8stwWNV09VHaIaeqKQtriuKWM8zWw%2Fp1EApV0FZZZ45FlHFCPKVNhO2lsol1%2FFcetpCY2I%2FotybmpwIVVV51KavydR%2F3WcKAJBGPz3ZWp%2BtfRHCp6ujm%2Bg5Ifkf5FOKsgDSj8wJYCPZ39zYiDhYfhJAVIK8jPSA5RZkraJNWrS8YfOnLPog&X-Amz-Signature=b84d2fd17ef2468ce3cf0dd269f256852eb5f8a61ac0788a5c51340fc7ac158f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Diagram_from_dbdiagram.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/c8ff27b9-8871-4002-ab2d-75445cadf6c6/Diagram_from_dbdiagram.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TDYHUBHC%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T235816Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDn1eeiVBuYsNd%2BOc6LvoANazUJr1J5HE2QNrbygdNbEAIgAw9iHQ2RC%2BM0dpbKK6Uf7Ne5p4ZrOX43yLvVqdWE0bEq%2FwMIcBAAGgw2Mzc0MjMxODM4MDUiDH1NzuL8OcXvTBsK2ircA%2BQ0zR0Yl%2FQCZiMv9xRnTHghDSwdCqCDF742SL1UQQVKm0oLVn%2BII%2B76tF3HU4O9h0bMGrZ5JNvMYmrEkfihVKP6EsyVZSF%2Bd1H%2BrC7TC7s8sd0fpeS44SUwSemLjH0UguPy%2F5W7WVWIQO1ZhVXEpAY2iogTa8xQuk9eH%2BWUlHcHk6RB2NSxVIj6UHPOUUcHdAp9N%2FLUeX8YBaTlH4e98o7rsTt7lvZAF4zhKvuZ0N4jgRYPBTM56pnhFHen0doy7AKUevyO4tU8%2B2EBMPxPci7lklquNPZM21sD8%2FgfHxWPY9szIcjxOw1bMlSYA0B7XPlgnLJCyU0KZsvyhKFbuUTvyB01%2FPRc5432nQGmzl44aOrPaRd0TLCwep3KNzhQsWKfWeWFXbgxo8sPXEV22S8PPyvsVyB8p43zDmx%2BYqHG6NTbVmEbs3ObnjF2d0NjWMWIDZ2i1EpwOwY8RchA4IgESuAMWqWgBe8RCEE%2FzSsru0wylyIAXTrDAV7fGme5wSCN6%2BydmsjgEcu9pZHdQhqb4za8x3NBRtqHDkO66MlUPiw0FMss3Hlbc0waB%2FCjrwhB%2FcRHcjjZUc8tnSoMYRr595KfNYJtTIt2xnIrjPFF2rr%2FpUX3Tg72hHDpMMznx9gGOqUBXo4m7qP8OCGrlSiCGkP1IAzVbOwulH3%2Fqz5RPQ2ypyWkku7vg9tFgqj3MdE20EpekrnxXKCnbjzk4aUtSLA41FN4kfWvFhArQpVkR%2F6%2BjnZd75Tptw9%2BBYIYd%2Feh7YKyuXjzini1b%2BQX%2FGyWO50trV9JjwZbl9ppoky9piDCn%2FmGB%2BOAZGGSOPevPHr5Tf2S%2FFFnCBrW9XIVHs2GIoR46vd0%2BtKW&X-Amz-Signature=3f992dc5795cbe8364c9462f4dbf133dbd554a268cb3e11dc89d0ddc5bacb096&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

