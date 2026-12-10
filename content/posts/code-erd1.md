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

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/cf58a057-1d0c-4c87-9646-4c2a419ae386/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665JP2Y4N5%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T131600Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEQaCXVzLXdlc3QtMiJHMEUCIQC5s5%2FdXLFiIfWn9UmVeXTrujw8MjQwkPbz4N8enCtVBgIgRpYgVSB4RG1eo2Demh1xz1kJROaW%2Bnr9uS0te2WMD%2FEq%2FwMIDRAAGgw2Mzc0MjMxODM4MDUiDGd6VEMuxxOlLifO3ircA7m9hxDYvQNvm6fTRvUsV38vzqwb6atIXO90XSYeY8qqZx9IHD8jjrA7dXc6fR9HAPPVQSP4MXGC8ANP4DWNVu5Twgkvq%2FXLRhRV3T8kZ5AvdpMCVgcFaGari63nAGmcL%2BtiGcP%2BCcuRPBjvGyQ0RxnrPopdPLr37DJPkmR3CY0sq7cOdgW14QYPvY9MKMpmhEGEqJCUKS4zziGqHIKX5wqpU3AtxTqPxgNYxGx%2BbS3LApGTYYHwY7waPAaIAj4vT7ZFH2Yygd8m%2BOISMkNbz9%2BPmk0JsEMI922pgVKUfZVDhl%2BbETQTB6fiHfkdLhpQ0X2EEqd6vNtaBEQBQ4Aj7FANRDxjFSTDCfDcxaVWW99j%2BzgnW7K4DOnYAcQTm9BSECRWhPQqKfv%2FXCtMD5kG%2BoRrUG9jHxVbDeMDrd63GjXIGjIIH6fmSNkbvfrIIQgEgXv3Q9SLmQxzd1lmL3gX8cGAChLFbJGLZmrJlGVvbB7enMF5N6B%2Fs1b9Mjcrx85%2ByhX%2BckB5gh2Tmucs3uZ7uYvpI383pTeCbKZII0ja5gMLysSM1rKDikV1TigL%2FYKEIMDdop9pqVbdeURFdQwjnPjCLQKlGezbpS7ylpgQzx%2BnZ6Rf%2F0wDUa%2B%2FuzbLMJiq6tgGOqUBNpm80bPDOeFGnm2bCxjVQGZVF5%2FtAGxH1LWc5FzzU1jweTI4pEcBLL0%2FZ6gjsUPbq2iqBZ25HlY7uNlfqhvvSOfiHAWw7ADBq5ei0WoXr6GIRWYpllqMSEAJ2BBQB1XnmAp8qGSsqToYKqJ2necLgwlov1oprWlOEG%2BF3D2pUsDxttcUhf10IS2Cu5TZI7MGx1kYvBxcmvKxbDxMxMHrZmcCz6w3&X-Amz-Signature=abac4fcd7926dcccd989c3d3f6c9a39c902fdfdec8b06df2c4eb34b5c878b763&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


### 데이터 명세서


    ![유저(사용자) 테이블 : 사용자 정보를 관리하는 테이블 username에 UNIQUE 제약조건을 추가하여 중복 가입 방지 프로필 이미지는 선택적 기입 가능하게 설계](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ac91cfb1-8136-4129-bfaf-c75363d81147/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X4DJF7RZ%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T131600Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEQaCXVzLXdlc3QtMiJHMEUCIChj2MvST66%2BgVyuWGhNxedwC73EXFnCKUbxlFxJhjWNAiEAoNsG6y5I7qeMLPEI3I0wgXiDg0wT7xvHSZgTs9SRgn0q%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDChkob%2BhGuQvDWP%2FeCrcA3gSpaRjKP9i1cTn00nEB8XLlhaYuLKo22j8pagFpst5%2BgDkbeBqemTHgZF7RBrTMahKa8QMRpGen%2F8RMXyuBsXhCa2qjZPEEcqJ0AzDhaOqKz0833ouAvmelTuMewN%2B3R2l8n%2FpY4%2BQnEYucc6a1l2qjxh63Hu%2BTZpou7zYpiU7gWxe920%2FwoI9yJKvAhjyiLFdFAKi3IKsLLgzReZ4lRHDtF3RLLJj57YFCDpfJ7CZlA0b90fYyhz67sPdjdApfaR%2FPk3kuAdZD9eX3YGC3bU7Dk5iCkwK2KN2tC4MrX22H717%2FL7RKPVcP0OV9TH1DNQMliCmhPaHSeH3xDimy7bOffo8BISsblIEeDHn74HnsepYU9gw6AtLC6Ash5Ktud0N1HzaDRQfsQf3llNZfBa2WHGMZj0YU7jWgFWS7WKDqP1DvstVyDCkrVgyn53N%2BxuozfqC5klJju%2BzmXYBGmLSRMBoPlDEOSJuws8YUCsQHqSRdZiPUXWulaqQq15Z4bEu93zRnGTWljf8tyw3Fp%2FEBbVCWvnepviZz%2Fmr8TUj6IUisP2LriVHoflIScM2mHby9oFlVC8ZaVEH%2Bm53F1SEpK0z%2BDArI6NOlI36npB2p0TKogdJWWJYlxKLMMCq6tgGOqUBrEvsFyYDjb1y8QC%2F41LOhMkJDHuv%2Bp3hYRqrJJEaRfdjB%2F1O0LyDtvXOVqcdYDxeDsiSOqKBwwxbLu18sGwwEib5okTq%2BZ%2BToMVihSEVIkMcgg9asZcBSbcv0Eq0L6FtTt2W%2BNOOjdLNtrH7HjLaSfv%2FEIwySQe59WzhU9B5Kv%2B3DU387AtPNsz%2FnuBNDzOHSyWdRvHADP6aOCdrygCNPIOrIgMR&X-Amz-Signature=3dd769c07d927a481775e1c6a2be97c2eccc867dbb9d7beee2685f3f529fd845&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![아티스트 테이블 artist_company는 NULL 허용 (독립 아티스트 고려), 데뷔일을 별도로 관리하여 연차별 분류 가능](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/9bdcd9f5-6777-4650-9389-febdfaae1a9c/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X4DJF7RZ%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T131600Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEQaCXVzLXdlc3QtMiJHMEUCIChj2MvST66%2BgVyuWGhNxedwC73EXFnCKUbxlFxJhjWNAiEAoNsG6y5I7qeMLPEI3I0wgXiDg0wT7xvHSZgTs9SRgn0q%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDChkob%2BhGuQvDWP%2FeCrcA3gSpaRjKP9i1cTn00nEB8XLlhaYuLKo22j8pagFpst5%2BgDkbeBqemTHgZF7RBrTMahKa8QMRpGen%2F8RMXyuBsXhCa2qjZPEEcqJ0AzDhaOqKz0833ouAvmelTuMewN%2B3R2l8n%2FpY4%2BQnEYucc6a1l2qjxh63Hu%2BTZpou7zYpiU7gWxe920%2FwoI9yJKvAhjyiLFdFAKi3IKsLLgzReZ4lRHDtF3RLLJj57YFCDpfJ7CZlA0b90fYyhz67sPdjdApfaR%2FPk3kuAdZD9eX3YGC3bU7Dk5iCkwK2KN2tC4MrX22H717%2FL7RKPVcP0OV9TH1DNQMliCmhPaHSeH3xDimy7bOffo8BISsblIEeDHn74HnsepYU9gw6AtLC6Ash5Ktud0N1HzaDRQfsQf3llNZfBa2WHGMZj0YU7jWgFWS7WKDqP1DvstVyDCkrVgyn53N%2BxuozfqC5klJju%2BzmXYBGmLSRMBoPlDEOSJuws8YUCsQHqSRdZiPUXWulaqQq15Z4bEu93zRnGTWljf8tyw3Fp%2FEBbVCWvnepviZz%2Fmr8TUj6IUisP2LriVHoflIScM2mHby9oFlVC8ZaVEH%2Bm53F1SEpK0z%2BDArI6NOlI36npB2p0TKogdJWWJYlxKLMMCq6tgGOqUBrEvsFyYDjb1y8QC%2F41LOhMkJDHuv%2Bp3hYRqrJJEaRfdjB%2F1O0LyDtvXOVqcdYDxeDsiSOqKBwwxbLu18sGwwEib5okTq%2BZ%2BToMVihSEVIkMcgg9asZcBSbcv0Eq0L6FtTt2W%2BNOOjdLNtrH7HjLaSfv%2FEIwySQe59WzhU9B5Kv%2B3DU387AtPNsz%2FnuBNDzOHSyWdRvHADP6aOCdrygCNPIOrIgMR&X-Amz-Signature=92998291d1cbc46c344d7608bc476013c03eb64447ff17e14b4f8627f3e20f09&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![팔로우, 투표 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/3afd5fac-9dc9-4207-94aa-f93e592c1fc7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X4DJF7RZ%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T131600Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEQaCXVzLXdlc3QtMiJHMEUCIChj2MvST66%2BgVyuWGhNxedwC73EXFnCKUbxlFxJhjWNAiEAoNsG6y5I7qeMLPEI3I0wgXiDg0wT7xvHSZgTs9SRgn0q%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDChkob%2BhGuQvDWP%2FeCrcA3gSpaRjKP9i1cTn00nEB8XLlhaYuLKo22j8pagFpst5%2BgDkbeBqemTHgZF7RBrTMahKa8QMRpGen%2F8RMXyuBsXhCa2qjZPEEcqJ0AzDhaOqKz0833ouAvmelTuMewN%2B3R2l8n%2FpY4%2BQnEYucc6a1l2qjxh63Hu%2BTZpou7zYpiU7gWxe920%2FwoI9yJKvAhjyiLFdFAKi3IKsLLgzReZ4lRHDtF3RLLJj57YFCDpfJ7CZlA0b90fYyhz67sPdjdApfaR%2FPk3kuAdZD9eX3YGC3bU7Dk5iCkwK2KN2tC4MrX22H717%2FL7RKPVcP0OV9TH1DNQMliCmhPaHSeH3xDimy7bOffo8BISsblIEeDHn74HnsepYU9gw6AtLC6Ash5Ktud0N1HzaDRQfsQf3llNZfBa2WHGMZj0YU7jWgFWS7WKDqP1DvstVyDCkrVgyn53N%2BxuozfqC5klJju%2BzmXYBGmLSRMBoPlDEOSJuws8YUCsQHqSRdZiPUXWulaqQq15Z4bEu93zRnGTWljf8tyw3Fp%2FEBbVCWvnepviZz%2Fmr8TUj6IUisP2LriVHoflIScM2mHby9oFlVC8ZaVEH%2Bm53F1SEpK0z%2BDArI6NOlI36npB2p0TKogdJWWJYlxKLMMCq6tgGOqUBrEvsFyYDjb1y8QC%2F41LOhMkJDHuv%2Bp3hYRqrJJEaRfdjB%2F1O0LyDtvXOVqcdYDxeDsiSOqKBwwxbLu18sGwwEib5okTq%2BZ%2BToMVihSEVIkMcgg9asZcBSbcv0Eq0L6FtTt2W%2BNOOjdLNtrH7HjLaSfv%2FEIwySQe59WzhU9B5Kv%2B3DU387AtPNsz%2FnuBNDzOHSyWdRvHADP6aOCdrygCNPIOrIgMR&X-Amz-Signature=d53bebb3b2182e4b6911a76414ccfd607dd31ba1d9b5a39459b27be4940c1803&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![크레딧, 조공 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/14fcc257-93f2-41a4-beea-289258d1487f/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X4DJF7RZ%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T131600Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEQaCXVzLXdlc3QtMiJHMEUCIChj2MvST66%2BgVyuWGhNxedwC73EXFnCKUbxlFxJhjWNAiEAoNsG6y5I7qeMLPEI3I0wgXiDg0wT7xvHSZgTs9SRgn0q%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDChkob%2BhGuQvDWP%2FeCrcA3gSpaRjKP9i1cTn00nEB8XLlhaYuLKo22j8pagFpst5%2BgDkbeBqemTHgZF7RBrTMahKa8QMRpGen%2F8RMXyuBsXhCa2qjZPEEcqJ0AzDhaOqKz0833ouAvmelTuMewN%2B3R2l8n%2FpY4%2BQnEYucc6a1l2qjxh63Hu%2BTZpou7zYpiU7gWxe920%2FwoI9yJKvAhjyiLFdFAKi3IKsLLgzReZ4lRHDtF3RLLJj57YFCDpfJ7CZlA0b90fYyhz67sPdjdApfaR%2FPk3kuAdZD9eX3YGC3bU7Dk5iCkwK2KN2tC4MrX22H717%2FL7RKPVcP0OV9TH1DNQMliCmhPaHSeH3xDimy7bOffo8BISsblIEeDHn74HnsepYU9gw6AtLC6Ash5Ktud0N1HzaDRQfsQf3llNZfBa2WHGMZj0YU7jWgFWS7WKDqP1DvstVyDCkrVgyn53N%2BxuozfqC5klJju%2BzmXYBGmLSRMBoPlDEOSJuws8YUCsQHqSRdZiPUXWulaqQq15Z4bEu93zRnGTWljf8tyw3Fp%2FEBbVCWvnepviZz%2Fmr8TUj6IUisP2LriVHoflIScM2mHby9oFlVC8ZaVEH%2Bm53F1SEpK0z%2BDArI6NOlI36npB2p0TKogdJWWJYlxKLMMCq6tgGOqUBrEvsFyYDjb1y8QC%2F41LOhMkJDHuv%2Bp3hYRqrJJEaRfdjB%2F1O0LyDtvXOVqcdYDxeDsiSOqKBwwxbLu18sGwwEib5okTq%2BZ%2BToMVihSEVIkMcgg9asZcBSbcv0Eq0L6FtTt2W%2BNOOjdLNtrH7HjLaSfv%2FEIwySQe59WzhU9B5Kv%2B3DU387AtPNsz%2FnuBNDzOHSyWdRvHADP6aOCdrygCNPIOrIgMR&X-Amz-Signature=06c56e99ed98cdd2895ddaf745a58a452314e4ca6150a25fd6d9ea80e5709ca1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![후원 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/90bf2e8c-87ca-4829-aff1-27be82131f4a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X4DJF7RZ%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T131600Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEQaCXVzLXdlc3QtMiJHMEUCIChj2MvST66%2BgVyuWGhNxedwC73EXFnCKUbxlFxJhjWNAiEAoNsG6y5I7qeMLPEI3I0wgXiDg0wT7xvHSZgTs9SRgn0q%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDChkob%2BhGuQvDWP%2FeCrcA3gSpaRjKP9i1cTn00nEB8XLlhaYuLKo22j8pagFpst5%2BgDkbeBqemTHgZF7RBrTMahKa8QMRpGen%2F8RMXyuBsXhCa2qjZPEEcqJ0AzDhaOqKz0833ouAvmelTuMewN%2B3R2l8n%2FpY4%2BQnEYucc6a1l2qjxh63Hu%2BTZpou7zYpiU7gWxe920%2FwoI9yJKvAhjyiLFdFAKi3IKsLLgzReZ4lRHDtF3RLLJj57YFCDpfJ7CZlA0b90fYyhz67sPdjdApfaR%2FPk3kuAdZD9eX3YGC3bU7Dk5iCkwK2KN2tC4MrX22H717%2FL7RKPVcP0OV9TH1DNQMliCmhPaHSeH3xDimy7bOffo8BISsblIEeDHn74HnsepYU9gw6AtLC6Ash5Ktud0N1HzaDRQfsQf3llNZfBa2WHGMZj0YU7jWgFWS7WKDqP1DvstVyDCkrVgyn53N%2BxuozfqC5klJju%2BzmXYBGmLSRMBoPlDEOSJuws8YUCsQHqSRdZiPUXWulaqQq15Z4bEu93zRnGTWljf8tyw3Fp%2FEBbVCWvnepviZz%2Fmr8TUj6IUisP2LriVHoflIScM2mHby9oFlVC8ZaVEH%2Bm53F1SEpK0z%2BDArI6NOlI36npB2p0TKogdJWWJYlxKLMMCq6tgGOqUBrEvsFyYDjb1y8QC%2F41LOhMkJDHuv%2Bp3hYRqrJJEaRfdjB%2F1O0LyDtvXOVqcdYDxeDsiSOqKBwwxbLu18sGwwEib5okTq%2BZ%2BToMVihSEVIkMcgg9asZcBSbcv0Eq0L6FtTt2W%2BNOOjdLNtrH7HjLaSfv%2FEIwySQe59WzhU9B5Kv%2B3DU387AtPNsz%2FnuBNDzOHSyWdRvHADP6aOCdrygCNPIOrIgMR&X-Amz-Signature=61753c23e0b109e0a7ecb2a20c15b273e385f3d39cd454f8947ca08764cad510&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Diagram_from_dbdiagram.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/c8ff27b9-8871-4002-ab2d-75445cadf6c6/Diagram_from_dbdiagram.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665JP2Y4N5%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T131600Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEQaCXVzLXdlc3QtMiJHMEUCIQC5s5%2FdXLFiIfWn9UmVeXTrujw8MjQwkPbz4N8enCtVBgIgRpYgVSB4RG1eo2Demh1xz1kJROaW%2Bnr9uS0te2WMD%2FEq%2FwMIDRAAGgw2Mzc0MjMxODM4MDUiDGd6VEMuxxOlLifO3ircA7m9hxDYvQNvm6fTRvUsV38vzqwb6atIXO90XSYeY8qqZx9IHD8jjrA7dXc6fR9HAPPVQSP4MXGC8ANP4DWNVu5Twgkvq%2FXLRhRV3T8kZ5AvdpMCVgcFaGari63nAGmcL%2BtiGcP%2BCcuRPBjvGyQ0RxnrPopdPLr37DJPkmR3CY0sq7cOdgW14QYPvY9MKMpmhEGEqJCUKS4zziGqHIKX5wqpU3AtxTqPxgNYxGx%2BbS3LApGTYYHwY7waPAaIAj4vT7ZFH2Yygd8m%2BOISMkNbz9%2BPmk0JsEMI922pgVKUfZVDhl%2BbETQTB6fiHfkdLhpQ0X2EEqd6vNtaBEQBQ4Aj7FANRDxjFSTDCfDcxaVWW99j%2BzgnW7K4DOnYAcQTm9BSECRWhPQqKfv%2FXCtMD5kG%2BoRrUG9jHxVbDeMDrd63GjXIGjIIH6fmSNkbvfrIIQgEgXv3Q9SLmQxzd1lmL3gX8cGAChLFbJGLZmrJlGVvbB7enMF5N6B%2Fs1b9Mjcrx85%2ByhX%2BckB5gh2Tmucs3uZ7uYvpI383pTeCbKZII0ja5gMLysSM1rKDikV1TigL%2FYKEIMDdop9pqVbdeURFdQwjnPjCLQKlGezbpS7ylpgQzx%2BnZ6Rf%2F0wDUa%2B%2FuzbLMJiq6tgGOqUBNpm80bPDOeFGnm2bCxjVQGZVF5%2FtAGxH1LWc5FzzU1jweTI4pEcBLL0%2FZ6gjsUPbq2iqBZ25HlY7uNlfqhvvSOfiHAWw7ADBq5ei0WoXr6GIRWYpllqMSEAJ2BBQB1XnmAp8qGSsqToYKqJ2necLgwlov1oprWlOEG%2BF3D2pUsDxttcUhf10IS2Cu5TZI7MGx1kYvBxcmvKxbDxMxMHrZmcCz6w3&X-Amz-Signature=3d361d4984246bd1847697e70752019c16e8d06fe2b9dfdfb53682b60438473c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

