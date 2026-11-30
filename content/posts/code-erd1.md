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

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/cf58a057-1d0c-4c87-9646-4c2a419ae386/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZUSNVPCW%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T063144Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEE4aCXVzLXdlc3QtMiJHMEUCIEbxo1xRlzecjSad99NDtDSL%2F9m8R77jV0sTACqPCnkXAiEAw4yavBZoNFTYOkWk7veRV2i1rMgSK5yE%2F6lvtSqF1b4q%2FwMIFxAAGgw2Mzc0MjMxODM4MDUiDOmOysEyFrMC1WlHzircAzPv1fyghQ50nEocGNUD%2FypB3LiK5JpF%2Fxcq5MI6WL%2BJFGkVe5NURMRekIhFOW7Gjn4%2F5L0AEXZf3u7HHpRhYiiDnxFUPgIkWbiY3Q6LLstXHgsAv2uFyo%2Bu%2BkYco4%2B4QK5KIx4GL4BDZvSEECMeF0hNUSCSbz2w5W3YYeNTsIRs6tLIC7f61jN5fAlW8q2WabSLFHKTP5HaBJ0W8DExXt8o6rlrwQYCGNXnVA5ImlLhUuKX3HzNQaUp1VmfR6%2Fl06jn1hOmAn9au5IW710Jul0ycLs8LXjpl9c7OJvv89D3KhlkvlLRlgz7zvjmjwxFqbxntgJTjCEgFeGgNUNtjuT%2BeictyzwjgQt6nvoMnyFa4dSWRGrPy4UcUtNp2pcgboykGgE1rB9LzYmZJLx3BiPhKsuCrAoOcuGZyPPOQN44FTsHRkgXm%2BfOdH5WbkSSJ4vOro3RHSSqXvcUF3OLHawYouAVk5gDZI7wGyZgWAzX8BK%2F3PSLCt9EcGTMxjTMKiBzgUsLosPTI3mGj72gvZPkjIFcnrfvVm1MhNGbB1Odac09xTaUc5H5FAF6BfwA5tWzJgnCGoQtbHmKJ0kxejTsa3Jy5gw5JwllB0tC5KxjDkPrmZRP7GXR7RxgMPqVtNgGOqUBG6BxqUpycQEEGOOjpeHRKxuvu6X09nZ%2FVj6xzS8DyKKDGo%2FRVaPTXt7dLTq0g%2Fh4ZXjw01ndVSY66XQ7QvaWnC83dQnGlIVQd04py%2Flo2EFqs4%2FWpX%2F65FTPZAIWrJp1qn9%2FLJ3PJPi9HzFOD7%2BS8x1ehdEwxyFXmbMznwnod%2FfvEEK0w2ezFYOJ7Sas676IBwqTiLpRLE4DvnUhD6jFP%2Ff6Awak&X-Amz-Signature=f90c78cb4d23d06e71a68fe7e8f8c96f16e619de9fdd0e8550f6b821f7704329&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


### 데이터 명세서


    ![유저(사용자) 테이블 : 사용자 정보를 관리하는 테이블 username에 UNIQUE 제약조건을 추가하여 중복 가입 방지 프로필 이미지는 선택적 기입 가능하게 설계](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ac91cfb1-8136-4129-bfaf-c75363d81147/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RWSA6W4J%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T063144Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEE4aCXVzLXdlc3QtMiJGMEQCIFLDI22yUANtBE7o4FW0g2QvksVbKEGTaixql60J1n%2FcAiB7XRSXHaPti2NFp344l47E8FsNZMjzkhNQUV%2BmIXdJZSr%2FAwgXEAAaDDYzNzQyMzE4MzgwNSIM%2Bkz0mCPbjjQbH0IhKtwDuAIyOKe%2Fxh73vWBTOYVvSzk1NSsB5A3CUrG8PIg38iElfnw50gMKutSntbBgYxdg61GNP2D0H0udV800M8Ng7HjWEdcZVgTgPOfpzf%2Bgbkup82dSiUA3N%2F9kMlqjBosyFN4o2zh1oGYjj2GWqFKeMi7M4GmJVRt4FVIb7droY8vik1MAT0yO9nh%2B%2FkYHWAmyOAh%2Bpp35E4%2FgtemO7x220HxL2gH5B0jNuV9xQz0hqyOqiUx6JKiUq5%2Fuzk3BLelSbEVREVesbdhAwnoTADLEoXcZLfMFkKxnVu64QokSpBdWre%2FQFn8uFftTx%2Fpce0yMSzHNhaWc7Cg9pqbNhJDZ9MhLSVlZCcuI5wizTrA%2BKEsHDZDWfJfQC6owwQku7y7QM0g5rZpZJLU8EDGXUu17zGRVC7Ko2kBMeDVIh%2B%2FmZN4ZpaK7ig6jewpUtDHf2UIJQx7x1wIV8UHqM77pCWncoyItjlgUB4Cd32GsXYfHWTzB6UHJJdgP0PntdzZL9sv%2BGHofGsPLzNvf9hYzWgUDL99AbYUby8E9hic8scsqat%2FTkUPFiQBTnQUX7on5I7jasq05M99AqvU0ZIqQ%2F04GT5F0kL6VP6%2Ff%2BR%2BVfAw%2FUise%2FBvKcdCqlayv0RMwxZe02AY6pgFmPOi5biO7tUpULcT4NOYuQvGqLDDwMArVfYP%2BPBzmBXIGOjX3irEtCFrn29OPqCSyotfYGV9PI5MlTiSkD%2FcIh3Q4sTKHmzuzIJDVSA0r4u5o0DhXh0YYcEtyrXLNhlhbQEPDoJf08g8WfkhwSWaIlaNUT3b%2BDYeuIJYzcF0dp%2B%2BrmY03Y36aBxNWob%2FJc4dH5ZMC%2BMzru5l4uXqMiduMgCMec9Nj&X-Amz-Signature=984b4c67ac235507b4031617530bc72e7316dafa3c53d1d019eec643dd706e4b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![아티스트 테이블 artist_company는 NULL 허용 (독립 아티스트 고려), 데뷔일을 별도로 관리하여 연차별 분류 가능](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/9bdcd9f5-6777-4650-9389-febdfaae1a9c/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RWSA6W4J%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T063144Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEE4aCXVzLXdlc3QtMiJGMEQCIFLDI22yUANtBE7o4FW0g2QvksVbKEGTaixql60J1n%2FcAiB7XRSXHaPti2NFp344l47E8FsNZMjzkhNQUV%2BmIXdJZSr%2FAwgXEAAaDDYzNzQyMzE4MzgwNSIM%2Bkz0mCPbjjQbH0IhKtwDuAIyOKe%2Fxh73vWBTOYVvSzk1NSsB5A3CUrG8PIg38iElfnw50gMKutSntbBgYxdg61GNP2D0H0udV800M8Ng7HjWEdcZVgTgPOfpzf%2Bgbkup82dSiUA3N%2F9kMlqjBosyFN4o2zh1oGYjj2GWqFKeMi7M4GmJVRt4FVIb7droY8vik1MAT0yO9nh%2B%2FkYHWAmyOAh%2Bpp35E4%2FgtemO7x220HxL2gH5B0jNuV9xQz0hqyOqiUx6JKiUq5%2Fuzk3BLelSbEVREVesbdhAwnoTADLEoXcZLfMFkKxnVu64QokSpBdWre%2FQFn8uFftTx%2Fpce0yMSzHNhaWc7Cg9pqbNhJDZ9MhLSVlZCcuI5wizTrA%2BKEsHDZDWfJfQC6owwQku7y7QM0g5rZpZJLU8EDGXUu17zGRVC7Ko2kBMeDVIh%2B%2FmZN4ZpaK7ig6jewpUtDHf2UIJQx7x1wIV8UHqM77pCWncoyItjlgUB4Cd32GsXYfHWTzB6UHJJdgP0PntdzZL9sv%2BGHofGsPLzNvf9hYzWgUDL99AbYUby8E9hic8scsqat%2FTkUPFiQBTnQUX7on5I7jasq05M99AqvU0ZIqQ%2F04GT5F0kL6VP6%2Ff%2BR%2BVfAw%2FUise%2FBvKcdCqlayv0RMwxZe02AY6pgFmPOi5biO7tUpULcT4NOYuQvGqLDDwMArVfYP%2BPBzmBXIGOjX3irEtCFrn29OPqCSyotfYGV9PI5MlTiSkD%2FcIh3Q4sTKHmzuzIJDVSA0r4u5o0DhXh0YYcEtyrXLNhlhbQEPDoJf08g8WfkhwSWaIlaNUT3b%2BDYeuIJYzcF0dp%2B%2BrmY03Y36aBxNWob%2FJc4dH5ZMC%2BMzru5l4uXqMiduMgCMec9Nj&X-Amz-Signature=96466b59d8373f0a895a146d14a4c183acfba417ab41f8e3cb9a485dc91228a7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![팔로우, 투표 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/3afd5fac-9dc9-4207-94aa-f93e592c1fc7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RWSA6W4J%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T063144Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEE4aCXVzLXdlc3QtMiJGMEQCIFLDI22yUANtBE7o4FW0g2QvksVbKEGTaixql60J1n%2FcAiB7XRSXHaPti2NFp344l47E8FsNZMjzkhNQUV%2BmIXdJZSr%2FAwgXEAAaDDYzNzQyMzE4MzgwNSIM%2Bkz0mCPbjjQbH0IhKtwDuAIyOKe%2Fxh73vWBTOYVvSzk1NSsB5A3CUrG8PIg38iElfnw50gMKutSntbBgYxdg61GNP2D0H0udV800M8Ng7HjWEdcZVgTgPOfpzf%2Bgbkup82dSiUA3N%2F9kMlqjBosyFN4o2zh1oGYjj2GWqFKeMi7M4GmJVRt4FVIb7droY8vik1MAT0yO9nh%2B%2FkYHWAmyOAh%2Bpp35E4%2FgtemO7x220HxL2gH5B0jNuV9xQz0hqyOqiUx6JKiUq5%2Fuzk3BLelSbEVREVesbdhAwnoTADLEoXcZLfMFkKxnVu64QokSpBdWre%2FQFn8uFftTx%2Fpce0yMSzHNhaWc7Cg9pqbNhJDZ9MhLSVlZCcuI5wizTrA%2BKEsHDZDWfJfQC6owwQku7y7QM0g5rZpZJLU8EDGXUu17zGRVC7Ko2kBMeDVIh%2B%2FmZN4ZpaK7ig6jewpUtDHf2UIJQx7x1wIV8UHqM77pCWncoyItjlgUB4Cd32GsXYfHWTzB6UHJJdgP0PntdzZL9sv%2BGHofGsPLzNvf9hYzWgUDL99AbYUby8E9hic8scsqat%2FTkUPFiQBTnQUX7on5I7jasq05M99AqvU0ZIqQ%2F04GT5F0kL6VP6%2Ff%2BR%2BVfAw%2FUise%2FBvKcdCqlayv0RMwxZe02AY6pgFmPOi5biO7tUpULcT4NOYuQvGqLDDwMArVfYP%2BPBzmBXIGOjX3irEtCFrn29OPqCSyotfYGV9PI5MlTiSkD%2FcIh3Q4sTKHmzuzIJDVSA0r4u5o0DhXh0YYcEtyrXLNhlhbQEPDoJf08g8WfkhwSWaIlaNUT3b%2BDYeuIJYzcF0dp%2B%2BrmY03Y36aBxNWob%2FJc4dH5ZMC%2BMzru5l4uXqMiduMgCMec9Nj&X-Amz-Signature=1a327d71dba97222579d072a27f21864931b5b03e801627ce085642e728abc7d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![크레딧, 조공 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/14fcc257-93f2-41a4-beea-289258d1487f/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RWSA6W4J%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T063144Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEE4aCXVzLXdlc3QtMiJGMEQCIFLDI22yUANtBE7o4FW0g2QvksVbKEGTaixql60J1n%2FcAiB7XRSXHaPti2NFp344l47E8FsNZMjzkhNQUV%2BmIXdJZSr%2FAwgXEAAaDDYzNzQyMzE4MzgwNSIM%2Bkz0mCPbjjQbH0IhKtwDuAIyOKe%2Fxh73vWBTOYVvSzk1NSsB5A3CUrG8PIg38iElfnw50gMKutSntbBgYxdg61GNP2D0H0udV800M8Ng7HjWEdcZVgTgPOfpzf%2Bgbkup82dSiUA3N%2F9kMlqjBosyFN4o2zh1oGYjj2GWqFKeMi7M4GmJVRt4FVIb7droY8vik1MAT0yO9nh%2B%2FkYHWAmyOAh%2Bpp35E4%2FgtemO7x220HxL2gH5B0jNuV9xQz0hqyOqiUx6JKiUq5%2Fuzk3BLelSbEVREVesbdhAwnoTADLEoXcZLfMFkKxnVu64QokSpBdWre%2FQFn8uFftTx%2Fpce0yMSzHNhaWc7Cg9pqbNhJDZ9MhLSVlZCcuI5wizTrA%2BKEsHDZDWfJfQC6owwQku7y7QM0g5rZpZJLU8EDGXUu17zGRVC7Ko2kBMeDVIh%2B%2FmZN4ZpaK7ig6jewpUtDHf2UIJQx7x1wIV8UHqM77pCWncoyItjlgUB4Cd32GsXYfHWTzB6UHJJdgP0PntdzZL9sv%2BGHofGsPLzNvf9hYzWgUDL99AbYUby8E9hic8scsqat%2FTkUPFiQBTnQUX7on5I7jasq05M99AqvU0ZIqQ%2F04GT5F0kL6VP6%2Ff%2BR%2BVfAw%2FUise%2FBvKcdCqlayv0RMwxZe02AY6pgFmPOi5biO7tUpULcT4NOYuQvGqLDDwMArVfYP%2BPBzmBXIGOjX3irEtCFrn29OPqCSyotfYGV9PI5MlTiSkD%2FcIh3Q4sTKHmzuzIJDVSA0r4u5o0DhXh0YYcEtyrXLNhlhbQEPDoJf08g8WfkhwSWaIlaNUT3b%2BDYeuIJYzcF0dp%2B%2BrmY03Y36aBxNWob%2FJc4dH5ZMC%2BMzru5l4uXqMiduMgCMec9Nj&X-Amz-Signature=ec96f030f288270d4f9b4bfaace5b3469fa96df5f300e4ed8669ee177a7c1a8a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![후원 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/90bf2e8c-87ca-4829-aff1-27be82131f4a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RWSA6W4J%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T063144Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEE4aCXVzLXdlc3QtMiJGMEQCIFLDI22yUANtBE7o4FW0g2QvksVbKEGTaixql60J1n%2FcAiB7XRSXHaPti2NFp344l47E8FsNZMjzkhNQUV%2BmIXdJZSr%2FAwgXEAAaDDYzNzQyMzE4MzgwNSIM%2Bkz0mCPbjjQbH0IhKtwDuAIyOKe%2Fxh73vWBTOYVvSzk1NSsB5A3CUrG8PIg38iElfnw50gMKutSntbBgYxdg61GNP2D0H0udV800M8Ng7HjWEdcZVgTgPOfpzf%2Bgbkup82dSiUA3N%2F9kMlqjBosyFN4o2zh1oGYjj2GWqFKeMi7M4GmJVRt4FVIb7droY8vik1MAT0yO9nh%2B%2FkYHWAmyOAh%2Bpp35E4%2FgtemO7x220HxL2gH5B0jNuV9xQz0hqyOqiUx6JKiUq5%2Fuzk3BLelSbEVREVesbdhAwnoTADLEoXcZLfMFkKxnVu64QokSpBdWre%2FQFn8uFftTx%2Fpce0yMSzHNhaWc7Cg9pqbNhJDZ9MhLSVlZCcuI5wizTrA%2BKEsHDZDWfJfQC6owwQku7y7QM0g5rZpZJLU8EDGXUu17zGRVC7Ko2kBMeDVIh%2B%2FmZN4ZpaK7ig6jewpUtDHf2UIJQx7x1wIV8UHqM77pCWncoyItjlgUB4Cd32GsXYfHWTzB6UHJJdgP0PntdzZL9sv%2BGHofGsPLzNvf9hYzWgUDL99AbYUby8E9hic8scsqat%2FTkUPFiQBTnQUX7on5I7jasq05M99AqvU0ZIqQ%2F04GT5F0kL6VP6%2Ff%2BR%2BVfAw%2FUise%2FBvKcdCqlayv0RMwxZe02AY6pgFmPOi5biO7tUpULcT4NOYuQvGqLDDwMArVfYP%2BPBzmBXIGOjX3irEtCFrn29OPqCSyotfYGV9PI5MlTiSkD%2FcIh3Q4sTKHmzuzIJDVSA0r4u5o0DhXh0YYcEtyrXLNhlhbQEPDoJf08g8WfkhwSWaIlaNUT3b%2BDYeuIJYzcF0dp%2B%2BrmY03Y36aBxNWob%2FJc4dH5ZMC%2BMzru5l4uXqMiduMgCMec9Nj&X-Amz-Signature=f86260d373fb65985701ebef4bbc33b87f91c82f2f2244b4cc6d6021048edebf&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Diagram_from_dbdiagram.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/c8ff27b9-8871-4002-ab2d-75445cadf6c6/Diagram_from_dbdiagram.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZUSNVPCW%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T063144Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEE4aCXVzLXdlc3QtMiJHMEUCIEbxo1xRlzecjSad99NDtDSL%2F9m8R77jV0sTACqPCnkXAiEAw4yavBZoNFTYOkWk7veRV2i1rMgSK5yE%2F6lvtSqF1b4q%2FwMIFxAAGgw2Mzc0MjMxODM4MDUiDOmOysEyFrMC1WlHzircAzPv1fyghQ50nEocGNUD%2FypB3LiK5JpF%2Fxcq5MI6WL%2BJFGkVe5NURMRekIhFOW7Gjn4%2F5L0AEXZf3u7HHpRhYiiDnxFUPgIkWbiY3Q6LLstXHgsAv2uFyo%2Bu%2BkYco4%2B4QK5KIx4GL4BDZvSEECMeF0hNUSCSbz2w5W3YYeNTsIRs6tLIC7f61jN5fAlW8q2WabSLFHKTP5HaBJ0W8DExXt8o6rlrwQYCGNXnVA5ImlLhUuKX3HzNQaUp1VmfR6%2Fl06jn1hOmAn9au5IW710Jul0ycLs8LXjpl9c7OJvv89D3KhlkvlLRlgz7zvjmjwxFqbxntgJTjCEgFeGgNUNtjuT%2BeictyzwjgQt6nvoMnyFa4dSWRGrPy4UcUtNp2pcgboykGgE1rB9LzYmZJLx3BiPhKsuCrAoOcuGZyPPOQN44FTsHRkgXm%2BfOdH5WbkSSJ4vOro3RHSSqXvcUF3OLHawYouAVk5gDZI7wGyZgWAzX8BK%2F3PSLCt9EcGTMxjTMKiBzgUsLosPTI3mGj72gvZPkjIFcnrfvVm1MhNGbB1Odac09xTaUc5H5FAF6BfwA5tWzJgnCGoQtbHmKJ0kxejTsa3Jy5gw5JwllB0tC5KxjDkPrmZRP7GXR7RxgMPqVtNgGOqUBG6BxqUpycQEEGOOjpeHRKxuvu6X09nZ%2FVj6xzS8DyKKDGo%2FRVaPTXt7dLTq0g%2Fh4ZXjw01ndVSY66XQ7QvaWnC83dQnGlIVQd04py%2Flo2EFqs4%2FWpX%2F65FTPZAIWrJp1qn9%2FLJ3PJPi9HzFOD7%2BS8x1ehdEwxyFXmbMznwnod%2FfvEEK0w2ezFYOJ7Sas676IBwqTiLpRLE4DvnUhD6jFP%2Ff6Awak&X-Amz-Signature=c1b5274a91d7bb2fe5a98c2138efa1a7c579f6e6f9da18e89c8f8082a82f67dd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

