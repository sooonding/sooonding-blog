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

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/cf58a057-1d0c-4c87-9646-4c2a419ae386/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XQZ64HCC%2F20261112%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261112T055803Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBDso%2FTrvT%2Fv6KHhFQ2F84srQWNrs4XWSITA%2Bv6ZQ6akAiB%2Bz%2FjyUpMp%2FYoSQG31YO9U1DuifPNiJP6VncrQAF8akCr%2FAwhkEAAaDDYzNzQyMzE4MzgwNSIMKQ6VpfKI1Uos3BIGKtwDKg7JXOeXffNhWLOR%2BxAdq9TeeYlYpz4N7momhQKVLATBhFFP99dWo2FuGGio5LspYU%2FSHxANIIuzPHoUeY7BVBtfgqYo0r4ehgwMvT2ZlVnRLiRtciBgNtgxiJV6CS8ZumN73WNSCF58rXbnplfoyDbbb9A3u5KG2UntzH1Qj9Uf269QG8ifYYpPkMoE8By20xueln7%2FwQTn6bbmbK2UET6vmsqa4sqe77tBtOp3slPb2iTK0IC2q4iCS9PONHEBe2P6wj6yJ6Jjl%2Fb2avZtKiJ8jbNk6egWmd3FeM7xGmDayHAHdDKeyjUB0B1FhgxeoUVRjoGRB54M%2FzC9TnI6RyFTvYDx6qdJa4SMNA6Pr45KyGZlSVBMvIuoZ%2Ff7JYKTJVhaIthuzHIT%2FeQ8MmCSmJk4RKOAPWzVX863ABHGyaF3CRxkPWfGgbLC1ykPN1cJ8Ck%2BOMbqnPHQdN96CPYNHuQlmOcTkBRCIK089AcjlFXCWlgKuQ31cpEpOqvnppJZXn3lztEOyjfFYvxW4n%2FZSn6p6c6aLmGUBsGxYOY%2Bnq1kiy%2BZxS1w3JTYVZ3lia3CleiueGPj9xglFCkse3puvZdjp01PbZVZz6ZNM2i572A9UFJuAET1DWk893QwttvU1wY6pgE8f%2FLGhxOOfmKsk3kpu%2FBOqTjkd3K0TQnr%2B%2Bn8y7wKBihoIx3CU4lLnGSa61G30T30eRUv1rjhinU%2BqNNhmgAr3u0blHArIBBPIUNPyqht2q5dATBZmIxsktSudHh6A9sqt4zbEC3HSqnoPeT%2FdeDSyh%2FMJ3v5NRgSWc7KXPCY57yHCUhngD6KwqAPQ%2F%2FUC714GaGtvK8hCcZ7kbRm%2FVoT4SRdJBka&X-Amz-Signature=277150962a2bd4198d5d3d236612aaa4d6139553dba5539598942e141c2e5584&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


### 데이터 명세서


    ![유저(사용자) 테이블 : 사용자 정보를 관리하는 테이블 username에 UNIQUE 제약조건을 추가하여 중복 가입 방지 프로필 이미지는 선택적 기입 가능하게 설계](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ac91cfb1-8136-4129-bfaf-c75363d81147/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665IYSUIWQ%2F20261112%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261112T055804Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIGNna4CvHLbFOSowbShh5K95qJW5YaU7avbSbJxwevGoAiAmPmcJGFi0l2GiPiq3wWLi%2F0HvUab%2BuMAsU9Fga1Zu1Cr%2FAwhkEAAaDDYzNzQyMzE4MzgwNSIM1gBaMTkzwkrpZz29KtwDzP%2FpvcHeyUnFQpsufd%2FqdiwYdzUbrvWSJP%2BiLMU%2FDoMeaWT0%2FYDmlUPEUAEEkKxdtrf5v%2Bc2A6r8u6BdGEf9Nt%2FTB2ML9zXjU%2FcKIDWea4Wrc36zsaWkmFnAbr8cmuBJSxY77X6if1wxaElRufY3iPBcljABwQ43rzczGa%2FkXP6VN%2BwiG0RCm8RYhwlb77NonvWbmyIR2h%2F8zg0RXfFVl551UT%2BkPtL%2FlnLD7q2dmH5nROlLgzQQeTztyWeBplC7FYSvfPOnyWCJLZMiejIhv9%2FNb2yvOB%2FXZrj1uQhiGijrDP2KcHinlJGp0gbeKnkvvyBk%2F4yHgQdC1ZYnuRZzb96T1qcfrnqNAi7r21kQ9B6Wk3x4uBHQ0loSw4U%2F0pNku%2B9jqZ%2FAh3aMNSluUNfmhhQMv7IE7sRKo8m7X0T%2F7YAX34hL3VqgbM9HA6WToUajLu7ocxkvYHXq%2FBfkkHxy36xHs5fwlJwtL0S1er0rYco57sq5vDOWLt3W7tBxtB4XHNGyMCnfasu8pEEPHAtqlbJmBwqkN135zhjQZURp4%2B2nS3RKG2MuVFUWUrUgaD%2BLV%2BMUqs82K3ELB4tWAJYY%2F4hEbUlIAonNhWUnja5P0EV%2BVEXCfRe6MWxXJkQwj9zU1wY6pgFpCcTT9NH1drqMfTzDkSnb5WkjrGyV%2FYN4fzYo0TVZgqzIkCCIJ9wsYhuH6qdKwxiU9WYNJecQWfd%2FwEut0RFoocVDpe4Yb0xXBUHtt1d%2B3Wj5JwbjO7LCklCCGg7bZsu1ZRwAvJ4taxZs0Ml%2FNTY6dHyv2AbzTiJpUdr4qwZheuLnJAjY%2B%2BH1VzuWpp3DjUq9IFD87pbjdZVNbDaqJ1zEQXzyBWwD&X-Amz-Signature=f4a9486826ea0182fbf9ad7c5e2ee5894a4c5cdd4129c9db0e399a7063591b33&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![아티스트 테이블 artist_company는 NULL 허용 (독립 아티스트 고려), 데뷔일을 별도로 관리하여 연차별 분류 가능](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/9bdcd9f5-6777-4650-9389-febdfaae1a9c/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665IYSUIWQ%2F20261112%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261112T055804Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIGNna4CvHLbFOSowbShh5K95qJW5YaU7avbSbJxwevGoAiAmPmcJGFi0l2GiPiq3wWLi%2F0HvUab%2BuMAsU9Fga1Zu1Cr%2FAwhkEAAaDDYzNzQyMzE4MzgwNSIM1gBaMTkzwkrpZz29KtwDzP%2FpvcHeyUnFQpsufd%2FqdiwYdzUbrvWSJP%2BiLMU%2FDoMeaWT0%2FYDmlUPEUAEEkKxdtrf5v%2Bc2A6r8u6BdGEf9Nt%2FTB2ML9zXjU%2FcKIDWea4Wrc36zsaWkmFnAbr8cmuBJSxY77X6if1wxaElRufY3iPBcljABwQ43rzczGa%2FkXP6VN%2BwiG0RCm8RYhwlb77NonvWbmyIR2h%2F8zg0RXfFVl551UT%2BkPtL%2FlnLD7q2dmH5nROlLgzQQeTztyWeBplC7FYSvfPOnyWCJLZMiejIhv9%2FNb2yvOB%2FXZrj1uQhiGijrDP2KcHinlJGp0gbeKnkvvyBk%2F4yHgQdC1ZYnuRZzb96T1qcfrnqNAi7r21kQ9B6Wk3x4uBHQ0loSw4U%2F0pNku%2B9jqZ%2FAh3aMNSluUNfmhhQMv7IE7sRKo8m7X0T%2F7YAX34hL3VqgbM9HA6WToUajLu7ocxkvYHXq%2FBfkkHxy36xHs5fwlJwtL0S1er0rYco57sq5vDOWLt3W7tBxtB4XHNGyMCnfasu8pEEPHAtqlbJmBwqkN135zhjQZURp4%2B2nS3RKG2MuVFUWUrUgaD%2BLV%2BMUqs82K3ELB4tWAJYY%2F4hEbUlIAonNhWUnja5P0EV%2BVEXCfRe6MWxXJkQwj9zU1wY6pgFpCcTT9NH1drqMfTzDkSnb5WkjrGyV%2FYN4fzYo0TVZgqzIkCCIJ9wsYhuH6qdKwxiU9WYNJecQWfd%2FwEut0RFoocVDpe4Yb0xXBUHtt1d%2B3Wj5JwbjO7LCklCCGg7bZsu1ZRwAvJ4taxZs0Ml%2FNTY6dHyv2AbzTiJpUdr4qwZheuLnJAjY%2B%2BH1VzuWpp3DjUq9IFD87pbjdZVNbDaqJ1zEQXzyBWwD&X-Amz-Signature=37ff24ae6424afc8ac2fe82b93523ad79eb94a87c492f629bfd826a62bcec648&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![팔로우, 투표 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/3afd5fac-9dc9-4207-94aa-f93e592c1fc7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665IYSUIWQ%2F20261112%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261112T055804Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIGNna4CvHLbFOSowbShh5K95qJW5YaU7avbSbJxwevGoAiAmPmcJGFi0l2GiPiq3wWLi%2F0HvUab%2BuMAsU9Fga1Zu1Cr%2FAwhkEAAaDDYzNzQyMzE4MzgwNSIM1gBaMTkzwkrpZz29KtwDzP%2FpvcHeyUnFQpsufd%2FqdiwYdzUbrvWSJP%2BiLMU%2FDoMeaWT0%2FYDmlUPEUAEEkKxdtrf5v%2Bc2A6r8u6BdGEf9Nt%2FTB2ML9zXjU%2FcKIDWea4Wrc36zsaWkmFnAbr8cmuBJSxY77X6if1wxaElRufY3iPBcljABwQ43rzczGa%2FkXP6VN%2BwiG0RCm8RYhwlb77NonvWbmyIR2h%2F8zg0RXfFVl551UT%2BkPtL%2FlnLD7q2dmH5nROlLgzQQeTztyWeBplC7FYSvfPOnyWCJLZMiejIhv9%2FNb2yvOB%2FXZrj1uQhiGijrDP2KcHinlJGp0gbeKnkvvyBk%2F4yHgQdC1ZYnuRZzb96T1qcfrnqNAi7r21kQ9B6Wk3x4uBHQ0loSw4U%2F0pNku%2B9jqZ%2FAh3aMNSluUNfmhhQMv7IE7sRKo8m7X0T%2F7YAX34hL3VqgbM9HA6WToUajLu7ocxkvYHXq%2FBfkkHxy36xHs5fwlJwtL0S1er0rYco57sq5vDOWLt3W7tBxtB4XHNGyMCnfasu8pEEPHAtqlbJmBwqkN135zhjQZURp4%2B2nS3RKG2MuVFUWUrUgaD%2BLV%2BMUqs82K3ELB4tWAJYY%2F4hEbUlIAonNhWUnja5P0EV%2BVEXCfRe6MWxXJkQwj9zU1wY6pgFpCcTT9NH1drqMfTzDkSnb5WkjrGyV%2FYN4fzYo0TVZgqzIkCCIJ9wsYhuH6qdKwxiU9WYNJecQWfd%2FwEut0RFoocVDpe4Yb0xXBUHtt1d%2B3Wj5JwbjO7LCklCCGg7bZsu1ZRwAvJ4taxZs0Ml%2FNTY6dHyv2AbzTiJpUdr4qwZheuLnJAjY%2B%2BH1VzuWpp3DjUq9IFD87pbjdZVNbDaqJ1zEQXzyBWwD&X-Amz-Signature=b302737d3c7c262ad908b8b26668541d4c8995a3c504c1349c340b59973d9846&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![크레딧, 조공 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/14fcc257-93f2-41a4-beea-289258d1487f/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665IYSUIWQ%2F20261112%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261112T055804Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIGNna4CvHLbFOSowbShh5K95qJW5YaU7avbSbJxwevGoAiAmPmcJGFi0l2GiPiq3wWLi%2F0HvUab%2BuMAsU9Fga1Zu1Cr%2FAwhkEAAaDDYzNzQyMzE4MzgwNSIM1gBaMTkzwkrpZz29KtwDzP%2FpvcHeyUnFQpsufd%2FqdiwYdzUbrvWSJP%2BiLMU%2FDoMeaWT0%2FYDmlUPEUAEEkKxdtrf5v%2Bc2A6r8u6BdGEf9Nt%2FTB2ML9zXjU%2FcKIDWea4Wrc36zsaWkmFnAbr8cmuBJSxY77X6if1wxaElRufY3iPBcljABwQ43rzczGa%2FkXP6VN%2BwiG0RCm8RYhwlb77NonvWbmyIR2h%2F8zg0RXfFVl551UT%2BkPtL%2FlnLD7q2dmH5nROlLgzQQeTztyWeBplC7FYSvfPOnyWCJLZMiejIhv9%2FNb2yvOB%2FXZrj1uQhiGijrDP2KcHinlJGp0gbeKnkvvyBk%2F4yHgQdC1ZYnuRZzb96T1qcfrnqNAi7r21kQ9B6Wk3x4uBHQ0loSw4U%2F0pNku%2B9jqZ%2FAh3aMNSluUNfmhhQMv7IE7sRKo8m7X0T%2F7YAX34hL3VqgbM9HA6WToUajLu7ocxkvYHXq%2FBfkkHxy36xHs5fwlJwtL0S1er0rYco57sq5vDOWLt3W7tBxtB4XHNGyMCnfasu8pEEPHAtqlbJmBwqkN135zhjQZURp4%2B2nS3RKG2MuVFUWUrUgaD%2BLV%2BMUqs82K3ELB4tWAJYY%2F4hEbUlIAonNhWUnja5P0EV%2BVEXCfRe6MWxXJkQwj9zU1wY6pgFpCcTT9NH1drqMfTzDkSnb5WkjrGyV%2FYN4fzYo0TVZgqzIkCCIJ9wsYhuH6qdKwxiU9WYNJecQWfd%2FwEut0RFoocVDpe4Yb0xXBUHtt1d%2B3Wj5JwbjO7LCklCCGg7bZsu1ZRwAvJ4taxZs0Ml%2FNTY6dHyv2AbzTiJpUdr4qwZheuLnJAjY%2B%2BH1VzuWpp3DjUq9IFD87pbjdZVNbDaqJ1zEQXzyBWwD&X-Amz-Signature=b1c67300036aa37e66c7079e0af7b274590c28f4da83fb798ed6126eb82e8fe8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![후원 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/90bf2e8c-87ca-4829-aff1-27be82131f4a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665IYSUIWQ%2F20261112%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261112T055804Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIGNna4CvHLbFOSowbShh5K95qJW5YaU7avbSbJxwevGoAiAmPmcJGFi0l2GiPiq3wWLi%2F0HvUab%2BuMAsU9Fga1Zu1Cr%2FAwhkEAAaDDYzNzQyMzE4MzgwNSIM1gBaMTkzwkrpZz29KtwDzP%2FpvcHeyUnFQpsufd%2FqdiwYdzUbrvWSJP%2BiLMU%2FDoMeaWT0%2FYDmlUPEUAEEkKxdtrf5v%2Bc2A6r8u6BdGEf9Nt%2FTB2ML9zXjU%2FcKIDWea4Wrc36zsaWkmFnAbr8cmuBJSxY77X6if1wxaElRufY3iPBcljABwQ43rzczGa%2FkXP6VN%2BwiG0RCm8RYhwlb77NonvWbmyIR2h%2F8zg0RXfFVl551UT%2BkPtL%2FlnLD7q2dmH5nROlLgzQQeTztyWeBplC7FYSvfPOnyWCJLZMiejIhv9%2FNb2yvOB%2FXZrj1uQhiGijrDP2KcHinlJGp0gbeKnkvvyBk%2F4yHgQdC1ZYnuRZzb96T1qcfrnqNAi7r21kQ9B6Wk3x4uBHQ0loSw4U%2F0pNku%2B9jqZ%2FAh3aMNSluUNfmhhQMv7IE7sRKo8m7X0T%2F7YAX34hL3VqgbM9HA6WToUajLu7ocxkvYHXq%2FBfkkHxy36xHs5fwlJwtL0S1er0rYco57sq5vDOWLt3W7tBxtB4XHNGyMCnfasu8pEEPHAtqlbJmBwqkN135zhjQZURp4%2B2nS3RKG2MuVFUWUrUgaD%2BLV%2BMUqs82K3ELB4tWAJYY%2F4hEbUlIAonNhWUnja5P0EV%2BVEXCfRe6MWxXJkQwj9zU1wY6pgFpCcTT9NH1drqMfTzDkSnb5WkjrGyV%2FYN4fzYo0TVZgqzIkCCIJ9wsYhuH6qdKwxiU9WYNJecQWfd%2FwEut0RFoocVDpe4Yb0xXBUHtt1d%2B3Wj5JwbjO7LCklCCGg7bZsu1ZRwAvJ4taxZs0Ml%2FNTY6dHyv2AbzTiJpUdr4qwZheuLnJAjY%2B%2BH1VzuWpp3DjUq9IFD87pbjdZVNbDaqJ1zEQXzyBWwD&X-Amz-Signature=7bb43621d89c4b2f77b90d45325e4a8e87ec47e433c5973e6c76331af5fce478&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Diagram_from_dbdiagram.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/c8ff27b9-8871-4002-ab2d-75445cadf6c6/Diagram_from_dbdiagram.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XQZ64HCC%2F20261112%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261112T055803Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBDso%2FTrvT%2Fv6KHhFQ2F84srQWNrs4XWSITA%2Bv6ZQ6akAiB%2Bz%2FjyUpMp%2FYoSQG31YO9U1DuifPNiJP6VncrQAF8akCr%2FAwhkEAAaDDYzNzQyMzE4MzgwNSIMKQ6VpfKI1Uos3BIGKtwDKg7JXOeXffNhWLOR%2BxAdq9TeeYlYpz4N7momhQKVLATBhFFP99dWo2FuGGio5LspYU%2FSHxANIIuzPHoUeY7BVBtfgqYo0r4ehgwMvT2ZlVnRLiRtciBgNtgxiJV6CS8ZumN73WNSCF58rXbnplfoyDbbb9A3u5KG2UntzH1Qj9Uf269QG8ifYYpPkMoE8By20xueln7%2FwQTn6bbmbK2UET6vmsqa4sqe77tBtOp3slPb2iTK0IC2q4iCS9PONHEBe2P6wj6yJ6Jjl%2Fb2avZtKiJ8jbNk6egWmd3FeM7xGmDayHAHdDKeyjUB0B1FhgxeoUVRjoGRB54M%2FzC9TnI6RyFTvYDx6qdJa4SMNA6Pr45KyGZlSVBMvIuoZ%2Ff7JYKTJVhaIthuzHIT%2FeQ8MmCSmJk4RKOAPWzVX863ABHGyaF3CRxkPWfGgbLC1ykPN1cJ8Ck%2BOMbqnPHQdN96CPYNHuQlmOcTkBRCIK089AcjlFXCWlgKuQ31cpEpOqvnppJZXn3lztEOyjfFYvxW4n%2FZSn6p6c6aLmGUBsGxYOY%2Bnq1kiy%2BZxS1w3JTYVZ3lia3CleiueGPj9xglFCkse3puvZdjp01PbZVZz6ZNM2i572A9UFJuAET1DWk893QwttvU1wY6pgE8f%2FLGhxOOfmKsk3kpu%2FBOqTjkd3K0TQnr%2B%2Bn8y7wKBihoIx3CU4lLnGSa61G30T30eRUv1rjhinU%2BqNNhmgAr3u0blHArIBBPIUNPyqht2q5dATBZmIxsktSudHh6A9sqt4zbEC3HSqnoPeT%2FdeDSyh%2FMJ3v5NRgSWc7KXPCY57yHCUhngD6KwqAPQ%2F%2FUC714GaGtvK8hCcZ7kbRm%2FVoT4SRdJBka&X-Amz-Signature=0874278ea4601d956bd2b0011d3e0be1be7a1bf4b91550601fff0d3f06c5b650&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

