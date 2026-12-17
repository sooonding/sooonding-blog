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

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/cf58a057-1d0c-4c87-9646-4c2a419ae386/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666ARDZIMU%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T045015Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIHItk56ri5ClT%2BvE8AEgvdHIAFp2iqR%2FQPXzvIdYbc1FAiEAgvg%2B92F99EgXn9bfZSkcMjio3NTvceZ6Qeequ9kVG3UqiAQIrf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNeXAH1d8Dy5YSDT6ircAxh5gUBJsTM6eFTBkHPFnGRInwPr26oYkASL8AOaQwvDYp2vz5%2Bw2ccjbLNbvGVmgMnLWEluXTNnlg5IgFkjOYtqidpsvtWDK0i6DkQxQXTWq67qRrPqJY8G0lgJOzL3REmEx5JTx13YI88K136qh3N9bY%2B1sLQw9ymRJnO0K%2BCIKS8IJcdMsJX3gVsqpKlfHnSOTk%2B%2BStJXnltOVG7fiz%2BX27YvWTspq5fgbDf%2FOGPvBdznrmvWBkS1MunXz36DGQYPQ4JCTqaBiDflp8KEC4JUxR%2Bwhp7GVt%2Ffdgg2ov66Ev01f28GBqv3NnYgrGpiKg%2FBUCFrhh0t%2FvqJvz2TgQf5ggzq%2BzHZeKA0K1xMcc8nOBKH9nX%2FbzY%2B8eUN%2FAxhK6snaFxwTHip7m5KUGxHyAzCpbe6gGNiG09mRdTXbiD7LPHnxljd211vSy1nHp4YZaYBhJH7So1btDK8TPawoJInYkyum1NkJXqgKQMUg%2F4UnqVOnWqG2O5S84gvn4Lyp4jOKY1giI%2BBy%2BEHFhRu%2FqCCBIzxB2Ok7C9gxfiD1eaSKL9eOuqdjhoiSnDTDukO9ixfWHmKk2UccTfQCIZqiVVM2qPjsAfbtF0SYalRMrzdioaEvbLUMrg3ZGzqMNC4jdkGOqUB24cX1kiowQWDWMEmJI97beqy%2FWZHriqja9YyTgIbVo3Xa6NWQrXDvJpfrXJHyubhxSpfMvu%2BFHP4IHTwvVAGyhcKofj19%2FcPnV4x10qXsXtYVSF%2Fl0QbU%2BcESzmcCasmRzP4uDQMlvDYAOa0kA6a3iqW3CdbGrklVDBb%2BIKY1lM0rbvvChdTi8SXPg0%2F93uut%2BREPmMrFXH0c6XaR%2FRm2gt6worA&X-Amz-Signature=e38f3d53dd6d87ba952fa4dd1626b6840e4deb0aa10855058e96941471069909&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=147eeb1c9d41cbaa&x-notion-source=api)


### 데이터 명세서


    ![유저(사용자) 테이블 : 사용자 정보를 관리하는 테이블 username에 UNIQUE 제약조건을 추가하여 중복 가입 방지 프로필 이미지는 선택적 기입 가능하게 설계](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ac91cfb1-8136-4129-bfaf-c75363d81147/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46652PTBPY6%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T045015Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICnrOOFYdKHQcb0FGZCp%2BIX1yEznQozdsyTHp8KI9xKbAiBJh%2BTzn2qO02Tuf0IRMcrEvJDacLb%2BD6U4eT%2FySu2IBSqIBAit%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMHkZWkb4CRkQ5JMbJKtwDMjAN1gPldg48ciCTAEMu9maeEMjIV9d88D1HGF3Hh3JON5tWncwS7b%2BpoBUex%2F%2B4BJLfqpYSKEs7r9GRrswl1SH9qdN9DIaasxLGttJEr7ngx0MvXJ8rdHCkrcHb8noUZ3Hsr%2BQRQLo1SabQA4CUujPvWN4IQrxX8ytRdL1YYnIxB1U4Ard7os15H1VtKEHXRAGyNXtnlN3bUbaPvrfKoQUYrBcbtgW9YxOAdRIrgq2kZQ1A%2Bwwd15L4EjlXNBL1Urz2cEr5%2BVoizJ0dLdKi3VSAde50RLW4KCF5fwqSmkjRfddRkKbmrcxN7gU8%2FsgDORNOydTyyUBHI0nhcaBAbZzvkBKr2Ni0ZYj4huGCLRy9S8z08w5rNa9Wm52S3JspS07aOpMvOsOmWvlHZrii9fFzQj3gzOdujpK4C1RWbgwlL42%2Bw%2BPQNjAmP1TqXWly60z%2FKBvTEclZApkCUoLruM7IakQYFFUV30Ogo%2B2j%2B0grqVbg06pZUBshO2bafZvWx0pUb7NPiX44iUtVsxwGwVMGLKAIxf5B%2FojYlv29Dha2f6XP3jRyeoiOuUPbZqNtp6f8cC07ANjsn0JsPCONjo5do%2BLAXQvFZIzlXTgNIKXnfWUDOFAVoVMi0TwwgbqN2QY6pgFGceq9CdZJ4FQ4T0QK3Yb4FxbcR%2FKHL46Lsu2kJ%2F%2BAcxm69t4vN9fOZf%2F0uJGUQTDv37jV7c4Apr8%2BoMIRHV%2F1q%2FKgUtz%2Flaws6kLselhs5ttBptaOKknZfzHE5t98DooYJug8FojxZDYzZuYgZbEKm1U%2F9BPBiUYtwp%2Fi5KRV04nid0PLnFu%2BGLmekZKiEM6H8ofMYJTapmwrG5cNpd9T5kOJKt%2F2&X-Amz-Signature=709fb41b5a9ac6ade82968e1e9563968569e54dc418866237e53ed543adbd604&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6377e3623fc7cc33&x-notion-source=api)


    ![아티스트 테이블 artist_company는 NULL 허용 (독립 아티스트 고려), 데뷔일을 별도로 관리하여 연차별 분류 가능](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/9bdcd9f5-6777-4650-9389-febdfaae1a9c/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46652PTBPY6%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T045015Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICnrOOFYdKHQcb0FGZCp%2BIX1yEznQozdsyTHp8KI9xKbAiBJh%2BTzn2qO02Tuf0IRMcrEvJDacLb%2BD6U4eT%2FySu2IBSqIBAit%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMHkZWkb4CRkQ5JMbJKtwDMjAN1gPldg48ciCTAEMu9maeEMjIV9d88D1HGF3Hh3JON5tWncwS7b%2BpoBUex%2F%2B4BJLfqpYSKEs7r9GRrswl1SH9qdN9DIaasxLGttJEr7ngx0MvXJ8rdHCkrcHb8noUZ3Hsr%2BQRQLo1SabQA4CUujPvWN4IQrxX8ytRdL1YYnIxB1U4Ard7os15H1VtKEHXRAGyNXtnlN3bUbaPvrfKoQUYrBcbtgW9YxOAdRIrgq2kZQ1A%2Bwwd15L4EjlXNBL1Urz2cEr5%2BVoizJ0dLdKi3VSAde50RLW4KCF5fwqSmkjRfddRkKbmrcxN7gU8%2FsgDORNOydTyyUBHI0nhcaBAbZzvkBKr2Ni0ZYj4huGCLRy9S8z08w5rNa9Wm52S3JspS07aOpMvOsOmWvlHZrii9fFzQj3gzOdujpK4C1RWbgwlL42%2Bw%2BPQNjAmP1TqXWly60z%2FKBvTEclZApkCUoLruM7IakQYFFUV30Ogo%2B2j%2B0grqVbg06pZUBshO2bafZvWx0pUb7NPiX44iUtVsxwGwVMGLKAIxf5B%2FojYlv29Dha2f6XP3jRyeoiOuUPbZqNtp6f8cC07ANjsn0JsPCONjo5do%2BLAXQvFZIzlXTgNIKXnfWUDOFAVoVMi0TwwgbqN2QY6pgFGceq9CdZJ4FQ4T0QK3Yb4FxbcR%2FKHL46Lsu2kJ%2F%2BAcxm69t4vN9fOZf%2F0uJGUQTDv37jV7c4Apr8%2BoMIRHV%2F1q%2FKgUtz%2Flaws6kLselhs5ttBptaOKknZfzHE5t98DooYJug8FojxZDYzZuYgZbEKm1U%2F9BPBiUYtwp%2Fi5KRV04nid0PLnFu%2BGLmekZKiEM6H8ofMYJTapmwrG5cNpd9T5kOJKt%2F2&X-Amz-Signature=743bd29c47381e12ba42886196fedd32c32f82fd8fde70d98b058a2fe5cfc3ca&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d3a6319ca5d2d6e4&x-notion-source=api)


    ![팔로우, 투표 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/3afd5fac-9dc9-4207-94aa-f93e592c1fc7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46652PTBPY6%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T045015Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICnrOOFYdKHQcb0FGZCp%2BIX1yEznQozdsyTHp8KI9xKbAiBJh%2BTzn2qO02Tuf0IRMcrEvJDacLb%2BD6U4eT%2FySu2IBSqIBAit%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMHkZWkb4CRkQ5JMbJKtwDMjAN1gPldg48ciCTAEMu9maeEMjIV9d88D1HGF3Hh3JON5tWncwS7b%2BpoBUex%2F%2B4BJLfqpYSKEs7r9GRrswl1SH9qdN9DIaasxLGttJEr7ngx0MvXJ8rdHCkrcHb8noUZ3Hsr%2BQRQLo1SabQA4CUujPvWN4IQrxX8ytRdL1YYnIxB1U4Ard7os15H1VtKEHXRAGyNXtnlN3bUbaPvrfKoQUYrBcbtgW9YxOAdRIrgq2kZQ1A%2Bwwd15L4EjlXNBL1Urz2cEr5%2BVoizJ0dLdKi3VSAde50RLW4KCF5fwqSmkjRfddRkKbmrcxN7gU8%2FsgDORNOydTyyUBHI0nhcaBAbZzvkBKr2Ni0ZYj4huGCLRy9S8z08w5rNa9Wm52S3JspS07aOpMvOsOmWvlHZrii9fFzQj3gzOdujpK4C1RWbgwlL42%2Bw%2BPQNjAmP1TqXWly60z%2FKBvTEclZApkCUoLruM7IakQYFFUV30Ogo%2B2j%2B0grqVbg06pZUBshO2bafZvWx0pUb7NPiX44iUtVsxwGwVMGLKAIxf5B%2FojYlv29Dha2f6XP3jRyeoiOuUPbZqNtp6f8cC07ANjsn0JsPCONjo5do%2BLAXQvFZIzlXTgNIKXnfWUDOFAVoVMi0TwwgbqN2QY6pgFGceq9CdZJ4FQ4T0QK3Yb4FxbcR%2FKHL46Lsu2kJ%2F%2BAcxm69t4vN9fOZf%2F0uJGUQTDv37jV7c4Apr8%2BoMIRHV%2F1q%2FKgUtz%2Flaws6kLselhs5ttBptaOKknZfzHE5t98DooYJug8FojxZDYzZuYgZbEKm1U%2F9BPBiUYtwp%2Fi5KRV04nid0PLnFu%2BGLmekZKiEM6H8ofMYJTapmwrG5cNpd9T5kOJKt%2F2&X-Amz-Signature=fca4c91e3023df984c9e8bc80b5a311c71ceee89de3d4ecc3381bec8c71193c8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=38f1f87c06373134&x-notion-source=api)


    ![크레딧, 조공 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/14fcc257-93f2-41a4-beea-289258d1487f/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46652PTBPY6%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T045015Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICnrOOFYdKHQcb0FGZCp%2BIX1yEznQozdsyTHp8KI9xKbAiBJh%2BTzn2qO02Tuf0IRMcrEvJDacLb%2BD6U4eT%2FySu2IBSqIBAit%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMHkZWkb4CRkQ5JMbJKtwDMjAN1gPldg48ciCTAEMu9maeEMjIV9d88D1HGF3Hh3JON5tWncwS7b%2BpoBUex%2F%2B4BJLfqpYSKEs7r9GRrswl1SH9qdN9DIaasxLGttJEr7ngx0MvXJ8rdHCkrcHb8noUZ3Hsr%2BQRQLo1SabQA4CUujPvWN4IQrxX8ytRdL1YYnIxB1U4Ard7os15H1VtKEHXRAGyNXtnlN3bUbaPvrfKoQUYrBcbtgW9YxOAdRIrgq2kZQ1A%2Bwwd15L4EjlXNBL1Urz2cEr5%2BVoizJ0dLdKi3VSAde50RLW4KCF5fwqSmkjRfddRkKbmrcxN7gU8%2FsgDORNOydTyyUBHI0nhcaBAbZzvkBKr2Ni0ZYj4huGCLRy9S8z08w5rNa9Wm52S3JspS07aOpMvOsOmWvlHZrii9fFzQj3gzOdujpK4C1RWbgwlL42%2Bw%2BPQNjAmP1TqXWly60z%2FKBvTEclZApkCUoLruM7IakQYFFUV30Ogo%2B2j%2B0grqVbg06pZUBshO2bafZvWx0pUb7NPiX44iUtVsxwGwVMGLKAIxf5B%2FojYlv29Dha2f6XP3jRyeoiOuUPbZqNtp6f8cC07ANjsn0JsPCONjo5do%2BLAXQvFZIzlXTgNIKXnfWUDOFAVoVMi0TwwgbqN2QY6pgFGceq9CdZJ4FQ4T0QK3Yb4FxbcR%2FKHL46Lsu2kJ%2F%2BAcxm69t4vN9fOZf%2F0uJGUQTDv37jV7c4Apr8%2BoMIRHV%2F1q%2FKgUtz%2Flaws6kLselhs5ttBptaOKknZfzHE5t98DooYJug8FojxZDYzZuYgZbEKm1U%2F9BPBiUYtwp%2Fi5KRV04nid0PLnFu%2BGLmekZKiEM6H8ofMYJTapmwrG5cNpd9T5kOJKt%2F2&X-Amz-Signature=b2b4b63ea5358f9fe2ab08010fe07f0c313170cd113c2e5e4294b75a89d37add&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a28fe900571b593f&x-notion-source=api)


    ![후원 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/90bf2e8c-87ca-4829-aff1-27be82131f4a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46652PTBPY6%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T045015Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICnrOOFYdKHQcb0FGZCp%2BIX1yEznQozdsyTHp8KI9xKbAiBJh%2BTzn2qO02Tuf0IRMcrEvJDacLb%2BD6U4eT%2FySu2IBSqIBAit%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMHkZWkb4CRkQ5JMbJKtwDMjAN1gPldg48ciCTAEMu9maeEMjIV9d88D1HGF3Hh3JON5tWncwS7b%2BpoBUex%2F%2B4BJLfqpYSKEs7r9GRrswl1SH9qdN9DIaasxLGttJEr7ngx0MvXJ8rdHCkrcHb8noUZ3Hsr%2BQRQLo1SabQA4CUujPvWN4IQrxX8ytRdL1YYnIxB1U4Ard7os15H1VtKEHXRAGyNXtnlN3bUbaPvrfKoQUYrBcbtgW9YxOAdRIrgq2kZQ1A%2Bwwd15L4EjlXNBL1Urz2cEr5%2BVoizJ0dLdKi3VSAde50RLW4KCF5fwqSmkjRfddRkKbmrcxN7gU8%2FsgDORNOydTyyUBHI0nhcaBAbZzvkBKr2Ni0ZYj4huGCLRy9S8z08w5rNa9Wm52S3JspS07aOpMvOsOmWvlHZrii9fFzQj3gzOdujpK4C1RWbgwlL42%2Bw%2BPQNjAmP1TqXWly60z%2FKBvTEclZApkCUoLruM7IakQYFFUV30Ogo%2B2j%2B0grqVbg06pZUBshO2bafZvWx0pUb7NPiX44iUtVsxwGwVMGLKAIxf5B%2FojYlv29Dha2f6XP3jRyeoiOuUPbZqNtp6f8cC07ANjsn0JsPCONjo5do%2BLAXQvFZIzlXTgNIKXnfWUDOFAVoVMi0TwwgbqN2QY6pgFGceq9CdZJ4FQ4T0QK3Yb4FxbcR%2FKHL46Lsu2kJ%2F%2BAcxm69t4vN9fOZf%2F0uJGUQTDv37jV7c4Apr8%2BoMIRHV%2F1q%2FKgUtz%2Flaws6kLselhs5ttBptaOKknZfzHE5t98DooYJug8FojxZDYzZuYgZbEKm1U%2F9BPBiUYtwp%2Fi5KRV04nid0PLnFu%2BGLmekZKiEM6H8ofMYJTapmwrG5cNpd9T5kOJKt%2F2&X-Amz-Signature=b5513fd747832fa88cc23f64817ddfebdaf9f0fcb92f299f072108c91abcb42c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=df14ff8b2d6aef2a&x-notion-source=api)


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


![Diagram_from_dbdiagram.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/c8ff27b9-8871-4002-ab2d-75445cadf6c6/Diagram_from_dbdiagram.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666ARDZIMU%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T045015Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIHItk56ri5ClT%2BvE8AEgvdHIAFp2iqR%2FQPXzvIdYbc1FAiEAgvg%2B92F99EgXn9bfZSkcMjio3NTvceZ6Qeequ9kVG3UqiAQIrf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNeXAH1d8Dy5YSDT6ircAxh5gUBJsTM6eFTBkHPFnGRInwPr26oYkASL8AOaQwvDYp2vz5%2Bw2ccjbLNbvGVmgMnLWEluXTNnlg5IgFkjOYtqidpsvtWDK0i6DkQxQXTWq67qRrPqJY8G0lgJOzL3REmEx5JTx13YI88K136qh3N9bY%2B1sLQw9ymRJnO0K%2BCIKS8IJcdMsJX3gVsqpKlfHnSOTk%2B%2BStJXnltOVG7fiz%2BX27YvWTspq5fgbDf%2FOGPvBdznrmvWBkS1MunXz36DGQYPQ4JCTqaBiDflp8KEC4JUxR%2Bwhp7GVt%2Ffdgg2ov66Ev01f28GBqv3NnYgrGpiKg%2FBUCFrhh0t%2FvqJvz2TgQf5ggzq%2BzHZeKA0K1xMcc8nOBKH9nX%2FbzY%2B8eUN%2FAxhK6snaFxwTHip7m5KUGxHyAzCpbe6gGNiG09mRdTXbiD7LPHnxljd211vSy1nHp4YZaYBhJH7So1btDK8TPawoJInYkyum1NkJXqgKQMUg%2F4UnqVOnWqG2O5S84gvn4Lyp4jOKY1giI%2BBy%2BEHFhRu%2FqCCBIzxB2Ok7C9gxfiD1eaSKL9eOuqdjhoiSnDTDukO9ixfWHmKk2UccTfQCIZqiVVM2qPjsAfbtF0SYalRMrzdioaEvbLUMrg3ZGzqMNC4jdkGOqUB24cX1kiowQWDWMEmJI97beqy%2FWZHriqja9YyTgIbVo3Xa6NWQrXDvJpfrXJHyubhxSpfMvu%2BFHP4IHTwvVAGyhcKofj19%2FcPnV4x10qXsXtYVSF%2Fl0QbU%2BcESzmcCasmRzP4uDQMlvDYAOa0kA6a3iqW3CdbGrklVDBb%2BIKY1lM0rbvvChdTi8SXPg0%2F93uut%2BREPmMrFXH0c6XaR%2FRm2gt6worA&X-Amz-Signature=015c0aae06592c59cff081bb23f0be561c618b25fb70e3796cd92626271c0e27&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d5aa5ebad3fee00b&x-notion-source=api)

