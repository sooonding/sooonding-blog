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

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/cf58a057-1d0c-4c87-9646-4c2a419ae386/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SGHY4ZOJ%2F20261123%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261123T060009Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIFkacpSuRdbZtWNdD2Bx6OooSgeuRPsAQZbd4nWcYJU3AiEAmO7trB1D3uAOqcuDj5gU0wP4jKkdsPjSqxW4oht9FUcq%2FwMIbhAAGgw2Mzc0MjMxODM4MDUiDEXAbUo5KCo6jBF%2F%2BSrcA7fsDQ%2FNJkZbl%2BXnYu%2BaPrBQ6y3rPLIFpcsIJdTDhq4iFQlJ92MIf%2FixigKfLfFmCOOEQhjX2FqJHIwVt2%2BNGLilJuGVB2JS4i2ChJQSA8GXRymqDX2JZ2VdUkPsNV15aqE%2FNO1Kb3UDfPJly8U6FJOTPOD38225xUOPfWG4gm0KnnzqEywB2zhXkv2YyNMM3AdHBwgzRdkVGQF%2Bnkgwmn4z2tGgwAdpkdnu6RRBcR6U9QEFSB5GNbG8%2BN9gFoftFSysqaHf9mPBVcKQxYLwNgmkIFlmyD%2Fs8OhtK8iNrNZjc1GgCfP6L60rNt9XXOxGKJpH1e3fXJIVhIPREiavgffZ6fqedlHbuGr5%2FcnVF40urhjncsk5l490oFSVKkA4Hg%2FAC7zKRZ9S%2Bu3uXrp1s38Ji8MT1TY28ps2ayAZ9fCMN8XdORXegSbkYiqmRa5ps0ViuerpXe7k%2BdS3Q0IrMBacJ1l%2Bz8X5f8qfj7kjJ4kF%2BrDUfzRCMU%2FnF4IgtzrQw4GZprZ8zkAqojuJjx4DsEfEi1Dy9%2BTRiWvQNWf6ujwA%2B98o%2B3LAL7V7pqxbnvGSaZUws0fqO5CbT7vI%2BgNf5a0X%2BYqUwG4GnewbMz7AIuzjWyGmxewXvOEJdtusMKKTj9gGOqUBZo%2FwGOJI%2BFieX0OLymn4rhIVx%2B3TFIQCoEd%2FLDocgLnVilRLnVgHC8%2Fnb6bQlDqAmlxAyAE0d0pz0eL%2BiyjnprcLSyiOhD1PHuuJNzRMF1JNEBNkL99Tk2E%2BmRlekbR3zsSWiCPU%2Bk3zudPKAJHW0z0OrY3%2FF5anVVHRXvIOnYuw7GcPeaC%2FcPpPdhppMMVsDUcWF%2FAl8hLzrnSwPiMyI4YIY4Uc&X-Amz-Signature=38fc6e7b6a37cf30f49f9f1fe843a30ec1be5a1c0ccd30029b1eb234ae938d0b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


### 데이터 명세서


    ![유저(사용자) 테이블 : 사용자 정보를 관리하는 테이블 username에 UNIQUE 제약조건을 추가하여 중복 가입 방지 프로필 이미지는 선택적 기입 가능하게 설계](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ac91cfb1-8136-4129-bfaf-c75363d81147/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663OXAUIQT%2F20261123%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261123T060010Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDXvy2vFixG8XTmbRsSRCSvR8gDfZM2ZEy3%2F6O29WW8fAIgaE2V%2F6NswvSXcQXHqJxncoqMT5Zor4M5OdB3L2Q7feEq%2FwMIbhAAGgw2Mzc0MjMxODM4MDUiDBiOLNZGyK0kHLBR8ircAzp%2FWAHpYdbyFWZHHvSOQS%2B9QDdsWNyUIf%2FGEGp9ZjnNeBLbmJrxOXSRwfKhYs7FDSfFB723%2B9z5LIVVBjv%2F6wLhZOO4v2GTUQQKTVGIn44FeJKCSOuxF%2Fpp5RVMJUyTM9dYtah1Iw6%2FTCBT3OCj%2BJsUBoJd6Y9jP2WWBAmkv6DEOi9k0XlFCRKTn9CoPlSkxlZtzIWPN7j5f8%2FkrIpNHou03u1ATMVcSytWDgVr3C4AIuiXbfWvoTwEUCc9FqArgPdKkKYjWmzWCLgn1zbGP1kn8JN%2BGXrrZx8TcfhndTIRtdjl3vhBGfTX%2FUm9QPAJTi%2FIuNjhmuys22VDQlJfVHxIzgJnOGo0Y97B2Jf0DQy2OxdG%2FF%2BU38DL5n21%2Brc1GJoTMbAlUJN1%2FQbq7zE4RR7fdlbaDa72LE8pVejOeiTQFopbMRWyzL28jSJLgck8K%2FcT51wiaqLIQSgryp92RD36GvIOZca9Gz7JTdTFSXgqtOK3cNT8dwc7VPp8ZdC%2BREaLeluT3t240gJoW29NnsTZKd7r9sqV613o%2B7Uq2ZSxB%2B0X9OUXbnjCj0uHEneYAYJm845dHEd5PtDYv%2Fi2VIwEwAwgVJXpx4BiDd3nXpuNTTnEfO4mt066uOugMOyVj9gGOqUBR9jHXXjwhGGOmAjuwQ6PQqCaTFVVeROb49B8B6084o4zhlVYNNBxOiHsTKVC9EFlbcvfse%2FFbMuyl3La2CwabTkB8ccpTEV2MuAt2RKuI0dY6cOi0ke1bqK%2FGOUMh%2B6VuMOz84gjbCrIZqem9hIIc%2FgRcLspUo6CwpZws%2FZUDvnbvD6BwEH%2FuDP%2FY3RTXZRCH%2F6bktw96C4j9KHYB%2F3ALliujOva&X-Amz-Signature=99234a8b3321427b7f27d04c3a220a6a5bbae96c4defa9db82986c706092515e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![아티스트 테이블 artist_company는 NULL 허용 (독립 아티스트 고려), 데뷔일을 별도로 관리하여 연차별 분류 가능](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/9bdcd9f5-6777-4650-9389-febdfaae1a9c/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663OXAUIQT%2F20261123%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261123T060010Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDXvy2vFixG8XTmbRsSRCSvR8gDfZM2ZEy3%2F6O29WW8fAIgaE2V%2F6NswvSXcQXHqJxncoqMT5Zor4M5OdB3L2Q7feEq%2FwMIbhAAGgw2Mzc0MjMxODM4MDUiDBiOLNZGyK0kHLBR8ircAzp%2FWAHpYdbyFWZHHvSOQS%2B9QDdsWNyUIf%2FGEGp9ZjnNeBLbmJrxOXSRwfKhYs7FDSfFB723%2B9z5LIVVBjv%2F6wLhZOO4v2GTUQQKTVGIn44FeJKCSOuxF%2Fpp5RVMJUyTM9dYtah1Iw6%2FTCBT3OCj%2BJsUBoJd6Y9jP2WWBAmkv6DEOi9k0XlFCRKTn9CoPlSkxlZtzIWPN7j5f8%2FkrIpNHou03u1ATMVcSytWDgVr3C4AIuiXbfWvoTwEUCc9FqArgPdKkKYjWmzWCLgn1zbGP1kn8JN%2BGXrrZx8TcfhndTIRtdjl3vhBGfTX%2FUm9QPAJTi%2FIuNjhmuys22VDQlJfVHxIzgJnOGo0Y97B2Jf0DQy2OxdG%2FF%2BU38DL5n21%2Brc1GJoTMbAlUJN1%2FQbq7zE4RR7fdlbaDa72LE8pVejOeiTQFopbMRWyzL28jSJLgck8K%2FcT51wiaqLIQSgryp92RD36GvIOZca9Gz7JTdTFSXgqtOK3cNT8dwc7VPp8ZdC%2BREaLeluT3t240gJoW29NnsTZKd7r9sqV613o%2B7Uq2ZSxB%2B0X9OUXbnjCj0uHEneYAYJm845dHEd5PtDYv%2Fi2VIwEwAwgVJXpx4BiDd3nXpuNTTnEfO4mt066uOugMOyVj9gGOqUBR9jHXXjwhGGOmAjuwQ6PQqCaTFVVeROb49B8B6084o4zhlVYNNBxOiHsTKVC9EFlbcvfse%2FFbMuyl3La2CwabTkB8ccpTEV2MuAt2RKuI0dY6cOi0ke1bqK%2FGOUMh%2B6VuMOz84gjbCrIZqem9hIIc%2FgRcLspUo6CwpZws%2FZUDvnbvD6BwEH%2FuDP%2FY3RTXZRCH%2F6bktw96C4j9KHYB%2F3ALliujOva&X-Amz-Signature=8765ea342aa8620d86abc31a3cd2445ca365ffb4aa8469e7d7a5cbbed8ea4feb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![팔로우, 투표 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/3afd5fac-9dc9-4207-94aa-f93e592c1fc7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663OXAUIQT%2F20261123%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261123T060010Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDXvy2vFixG8XTmbRsSRCSvR8gDfZM2ZEy3%2F6O29WW8fAIgaE2V%2F6NswvSXcQXHqJxncoqMT5Zor4M5OdB3L2Q7feEq%2FwMIbhAAGgw2Mzc0MjMxODM4MDUiDBiOLNZGyK0kHLBR8ircAzp%2FWAHpYdbyFWZHHvSOQS%2B9QDdsWNyUIf%2FGEGp9ZjnNeBLbmJrxOXSRwfKhYs7FDSfFB723%2B9z5LIVVBjv%2F6wLhZOO4v2GTUQQKTVGIn44FeJKCSOuxF%2Fpp5RVMJUyTM9dYtah1Iw6%2FTCBT3OCj%2BJsUBoJd6Y9jP2WWBAmkv6DEOi9k0XlFCRKTn9CoPlSkxlZtzIWPN7j5f8%2FkrIpNHou03u1ATMVcSytWDgVr3C4AIuiXbfWvoTwEUCc9FqArgPdKkKYjWmzWCLgn1zbGP1kn8JN%2BGXrrZx8TcfhndTIRtdjl3vhBGfTX%2FUm9QPAJTi%2FIuNjhmuys22VDQlJfVHxIzgJnOGo0Y97B2Jf0DQy2OxdG%2FF%2BU38DL5n21%2Brc1GJoTMbAlUJN1%2FQbq7zE4RR7fdlbaDa72LE8pVejOeiTQFopbMRWyzL28jSJLgck8K%2FcT51wiaqLIQSgryp92RD36GvIOZca9Gz7JTdTFSXgqtOK3cNT8dwc7VPp8ZdC%2BREaLeluT3t240gJoW29NnsTZKd7r9sqV613o%2B7Uq2ZSxB%2B0X9OUXbnjCj0uHEneYAYJm845dHEd5PtDYv%2Fi2VIwEwAwgVJXpx4BiDd3nXpuNTTnEfO4mt066uOugMOyVj9gGOqUBR9jHXXjwhGGOmAjuwQ6PQqCaTFVVeROb49B8B6084o4zhlVYNNBxOiHsTKVC9EFlbcvfse%2FFbMuyl3La2CwabTkB8ccpTEV2MuAt2RKuI0dY6cOi0ke1bqK%2FGOUMh%2B6VuMOz84gjbCrIZqem9hIIc%2FgRcLspUo6CwpZws%2FZUDvnbvD6BwEH%2FuDP%2FY3RTXZRCH%2F6bktw96C4j9KHYB%2F3ALliujOva&X-Amz-Signature=d06a944062dc420d3eaaec5e8ebc2d5e5cc47a6f27d8d59b47a592521ab25e2c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![크레딧, 조공 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/14fcc257-93f2-41a4-beea-289258d1487f/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663OXAUIQT%2F20261123%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261123T060010Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDXvy2vFixG8XTmbRsSRCSvR8gDfZM2ZEy3%2F6O29WW8fAIgaE2V%2F6NswvSXcQXHqJxncoqMT5Zor4M5OdB3L2Q7feEq%2FwMIbhAAGgw2Mzc0MjMxODM4MDUiDBiOLNZGyK0kHLBR8ircAzp%2FWAHpYdbyFWZHHvSOQS%2B9QDdsWNyUIf%2FGEGp9ZjnNeBLbmJrxOXSRwfKhYs7FDSfFB723%2B9z5LIVVBjv%2F6wLhZOO4v2GTUQQKTVGIn44FeJKCSOuxF%2Fpp5RVMJUyTM9dYtah1Iw6%2FTCBT3OCj%2BJsUBoJd6Y9jP2WWBAmkv6DEOi9k0XlFCRKTn9CoPlSkxlZtzIWPN7j5f8%2FkrIpNHou03u1ATMVcSytWDgVr3C4AIuiXbfWvoTwEUCc9FqArgPdKkKYjWmzWCLgn1zbGP1kn8JN%2BGXrrZx8TcfhndTIRtdjl3vhBGfTX%2FUm9QPAJTi%2FIuNjhmuys22VDQlJfVHxIzgJnOGo0Y97B2Jf0DQy2OxdG%2FF%2BU38DL5n21%2Brc1GJoTMbAlUJN1%2FQbq7zE4RR7fdlbaDa72LE8pVejOeiTQFopbMRWyzL28jSJLgck8K%2FcT51wiaqLIQSgryp92RD36GvIOZca9Gz7JTdTFSXgqtOK3cNT8dwc7VPp8ZdC%2BREaLeluT3t240gJoW29NnsTZKd7r9sqV613o%2B7Uq2ZSxB%2B0X9OUXbnjCj0uHEneYAYJm845dHEd5PtDYv%2Fi2VIwEwAwgVJXpx4BiDd3nXpuNTTnEfO4mt066uOugMOyVj9gGOqUBR9jHXXjwhGGOmAjuwQ6PQqCaTFVVeROb49B8B6084o4zhlVYNNBxOiHsTKVC9EFlbcvfse%2FFbMuyl3La2CwabTkB8ccpTEV2MuAt2RKuI0dY6cOi0ke1bqK%2FGOUMh%2B6VuMOz84gjbCrIZqem9hIIc%2FgRcLspUo6CwpZws%2FZUDvnbvD6BwEH%2FuDP%2FY3RTXZRCH%2F6bktw96C4j9KHYB%2F3ALliujOva&X-Amz-Signature=f363d8f4635fa1b9077501e364bebc17e3f7a706033cc320ad962d57e637c7cc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![후원 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/90bf2e8c-87ca-4829-aff1-27be82131f4a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663OXAUIQT%2F20261123%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261123T060010Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDXvy2vFixG8XTmbRsSRCSvR8gDfZM2ZEy3%2F6O29WW8fAIgaE2V%2F6NswvSXcQXHqJxncoqMT5Zor4M5OdB3L2Q7feEq%2FwMIbhAAGgw2Mzc0MjMxODM4MDUiDBiOLNZGyK0kHLBR8ircAzp%2FWAHpYdbyFWZHHvSOQS%2B9QDdsWNyUIf%2FGEGp9ZjnNeBLbmJrxOXSRwfKhYs7FDSfFB723%2B9z5LIVVBjv%2F6wLhZOO4v2GTUQQKTVGIn44FeJKCSOuxF%2Fpp5RVMJUyTM9dYtah1Iw6%2FTCBT3OCj%2BJsUBoJd6Y9jP2WWBAmkv6DEOi9k0XlFCRKTn9CoPlSkxlZtzIWPN7j5f8%2FkrIpNHou03u1ATMVcSytWDgVr3C4AIuiXbfWvoTwEUCc9FqArgPdKkKYjWmzWCLgn1zbGP1kn8JN%2BGXrrZx8TcfhndTIRtdjl3vhBGfTX%2FUm9QPAJTi%2FIuNjhmuys22VDQlJfVHxIzgJnOGo0Y97B2Jf0DQy2OxdG%2FF%2BU38DL5n21%2Brc1GJoTMbAlUJN1%2FQbq7zE4RR7fdlbaDa72LE8pVejOeiTQFopbMRWyzL28jSJLgck8K%2FcT51wiaqLIQSgryp92RD36GvIOZca9Gz7JTdTFSXgqtOK3cNT8dwc7VPp8ZdC%2BREaLeluT3t240gJoW29NnsTZKd7r9sqV613o%2B7Uq2ZSxB%2B0X9OUXbnjCj0uHEneYAYJm845dHEd5PtDYv%2Fi2VIwEwAwgVJXpx4BiDd3nXpuNTTnEfO4mt066uOugMOyVj9gGOqUBR9jHXXjwhGGOmAjuwQ6PQqCaTFVVeROb49B8B6084o4zhlVYNNBxOiHsTKVC9EFlbcvfse%2FFbMuyl3La2CwabTkB8ccpTEV2MuAt2RKuI0dY6cOi0ke1bqK%2FGOUMh%2B6VuMOz84gjbCrIZqem9hIIc%2FgRcLspUo6CwpZws%2FZUDvnbvD6BwEH%2FuDP%2FY3RTXZRCH%2F6bktw96C4j9KHYB%2F3ALliujOva&X-Amz-Signature=879df1eec7694a164c665e6fb8208852debca5973f716bf843d7b95625f0a0e8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Diagram_from_dbdiagram.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/c8ff27b9-8871-4002-ab2d-75445cadf6c6/Diagram_from_dbdiagram.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SGHY4ZOJ%2F20261123%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261123T060009Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIFkacpSuRdbZtWNdD2Bx6OooSgeuRPsAQZbd4nWcYJU3AiEAmO7trB1D3uAOqcuDj5gU0wP4jKkdsPjSqxW4oht9FUcq%2FwMIbhAAGgw2Mzc0MjMxODM4MDUiDEXAbUo5KCo6jBF%2F%2BSrcA7fsDQ%2FNJkZbl%2BXnYu%2BaPrBQ6y3rPLIFpcsIJdTDhq4iFQlJ92MIf%2FixigKfLfFmCOOEQhjX2FqJHIwVt2%2BNGLilJuGVB2JS4i2ChJQSA8GXRymqDX2JZ2VdUkPsNV15aqE%2FNO1Kb3UDfPJly8U6FJOTPOD38225xUOPfWG4gm0KnnzqEywB2zhXkv2YyNMM3AdHBwgzRdkVGQF%2Bnkgwmn4z2tGgwAdpkdnu6RRBcR6U9QEFSB5GNbG8%2BN9gFoftFSysqaHf9mPBVcKQxYLwNgmkIFlmyD%2Fs8OhtK8iNrNZjc1GgCfP6L60rNt9XXOxGKJpH1e3fXJIVhIPREiavgffZ6fqedlHbuGr5%2FcnVF40urhjncsk5l490oFSVKkA4Hg%2FAC7zKRZ9S%2Bu3uXrp1s38Ji8MT1TY28ps2ayAZ9fCMN8XdORXegSbkYiqmRa5ps0ViuerpXe7k%2BdS3Q0IrMBacJ1l%2Bz8X5f8qfj7kjJ4kF%2BrDUfzRCMU%2FnF4IgtzrQw4GZprZ8zkAqojuJjx4DsEfEi1Dy9%2BTRiWvQNWf6ujwA%2B98o%2B3LAL7V7pqxbnvGSaZUws0fqO5CbT7vI%2BgNf5a0X%2BYqUwG4GnewbMz7AIuzjWyGmxewXvOEJdtusMKKTj9gGOqUBZo%2FwGOJI%2BFieX0OLymn4rhIVx%2B3TFIQCoEd%2FLDocgLnVilRLnVgHC8%2Fnb6bQlDqAmlxAyAE0d0pz0eL%2BiyjnprcLSyiOhD1PHuuJNzRMF1JNEBNkL99Tk2E%2BmRlekbR3zsSWiCPU%2Bk3zudPKAJHW0z0OrY3%2FF5anVVHRXvIOnYuw7GcPeaC%2FcPpPdhppMMVsDUcWF%2FAl8hLzrnSwPiMyI4YIY4Uc&X-Amz-Signature=9021d1f0a41e3bc88f657695dac9b5445c7f3fc051d66270b0d151e065bc4f73&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

