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

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/cf58a057-1d0c-4c87-9646-4c2a419ae386/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667337TY7C%2F20261116%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261116T050039Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIGcG4VNYGWxEkMqwagF2WHL0Vk2YsCFK1GyTX3zOFpwZAiA2wDuX79zNIvTOdB6NLw%2FRf9n5O6pFkhk%2FtLSOCT4%2FjSqIBAjE%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMxRxrXw9hVbfLVUxIKtwDzaODLuoZbAg2UTy0yM9cSrXna2Y0W7zrsPbc7bo%2BtzWfqeGvKroXf%2Bl8786fiQi4Sre47q32C8Im9%2BWTUci2u%2B19BIJHzwWk2bqSvpa6N5qQnZ%2FcYsGLq52ym8IbPveORjyiSlWWoKpdL4tfVIUg9wUpW6PIXAIIo%2F4hm47LnRKljoiNQ7KR%2Fd743wXjMPxJZYQVktRUv5sDKJxCBpIiiLLyxb8%2FmteldLeNT9y8SF%2FgiTwgrPW5nBCYkI2C63eRTOQuCuvw3o%2F8%2FW0zz31Irr89LAnq7%2BOaO8vWReNGXrn3lWzxL1etGwjekxcf3%2Bdpe7rQECB2DYQkuP%2B6ipZMVWRtyVt2dm51RSOg3lHxQYCrY7D2HpmnuwnEsFSnGRewbiPdfttsaOxoFHiZeGhB2SxDy5PcKG3GZo%2Bc5zhY2dRlPU0YrZoQDlPlOS7dkRKSaD%2FSxB9s6XTpUp6a1%2BI4gBWMpP8cBt%2BG4pXR8HcWi%2FIVtdZdaTxKvqlTQIp3LHAZ%2BGZsJDKZL7eoM%2FbC5N18pas4WEFY051uPZGQUPGTdmjEd%2FZSv33OOfCBL1QB80rNGn9OTm2%2BteAq31e22%2BkSXYIFxmbaXl52VyMCcN3NN%2FR7vLg6r1J6riOPI9sw%2Burp1wY6pgEGZHHb76VYT9IwdgseowCMi44TYh%2BmgJfZAnORO0%2FD4Rr3MZQDS6QuzaEjid1z7vA3xgFHQtu%2BGUt892Iuj4%2BrhtStL8mO10qtn4SIBZmfZNVU26t%2F7V5%2FjucSYntnijKxtH8dY8VIcPB2KTzQuq1wEonI0VhxFDp2WaCYaUzOnKfsQv1E7UVuRbtSVpuJkTAYUxH0OktKvwKgV3%2F9Z8CYf2dAo5NR&X-Amz-Signature=3aae773d13decfb736d5b106807a23ba71cc8281941755cef9460025b94f7c42&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


### 데이터 명세서


    ![유저(사용자) 테이블 : 사용자 정보를 관리하는 테이블 username에 UNIQUE 제약조건을 추가하여 중복 가입 방지 프로필 이미지는 선택적 기입 가능하게 설계](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ac91cfb1-8136-4129-bfaf-c75363d81147/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662YPCHENV%2F20261116%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261116T050039Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIHitgbygEBoV7xM3loHQXQfE0PtMBEsEzUGmVcls3qXTAiEAhGjYxwWcaIoQgKTApmnb6CsW3JUmGIWqcbFoECHSv%2FUqiAQIw%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFGXtw36Y5XuXOFfrircAyM0NwsoBLofoQTxKQ1Teo5iJPAxTqrq6m5vAP5w5qKiPbR3HhKAGpMX7B4l250k3MiajHAksF6B4HxOvaJqbqBEkhN%2B8Z4Vzd0%2BcbwmTiO5QRQYiamNi9l6M4V9P6RrloJIb4sDvusqYNeZpWxRQ%2B6aqMoaaRrEk3fCwGFjn9o8RpQFXIoXjSmEzXd3Is7wnal%2B63OlOtAcnLX9qqkbm6pgeY3WJHcvw7qIcgcZi20qTNqFRXtaPW4t5wjrF6zK%2BtoVxYKnG%2BbT8zQrhH8Bi1jKuiqNWHva%2FFbfNBXbg2zv1JjN9%2FFzCflWZhfc%2F1EAZHteYtDaAMtvozFbL55ZMe6cAkwhybGgw00w4UnPJaYdMUrzsQTeFFHdvL6nnvOA%2FeaQ3Ci0O8a%2FoqreaxcfcrqiUI%2FWlpvw8zLzNvvuWfyZYKO8QZN%2Fz6V%2BhS9MlTVoLv2fFemxfEoCYVDz9Sg2DQYADQVs1zJw8OVQz1f0qt5RubqsVG4xHBA5t9CgL%2BKd%2BlIhjD309bFezVV9ezZdXVLZRfPW93yivm2%2BE1I40zspBtas65802z9m8bEIHVBRBWBAND%2FTBU14Qs9rCs6f%2B4T28rfOCU6G%2BCWnbrK3UQ7jdJGZboJ2%2BbS3wdzUMIHh6dcGOqUBZvWff9T%2Fe71xhv4G0J9MX7o5Qwkg%2BxoCAz7XG4ECmGwNEmMq7WX5moIyYhLFnS%2Bq0LxxYgX9utxwTb2WwHxhP5fUMaj%2FjB9IH5eFEc7NBAGEnp2dAwQAq4AZ%2F5scyNahmE%2FGsshTIyJFnekMEUspKwqZ24c9lBw9iSekIaLKW8hQjI4uQVqSmhBe9luG4Y%2FZVYChIL1sy6sC0EQlXMJj60lWLacu&X-Amz-Signature=816606f1eea8c682e3f37e9669d3dbf24058464d0d74dd4e88d5e7881e2c90a7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![아티스트 테이블 artist_company는 NULL 허용 (독립 아티스트 고려), 데뷔일을 별도로 관리하여 연차별 분류 가능](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/9bdcd9f5-6777-4650-9389-febdfaae1a9c/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662YPCHENV%2F20261116%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261116T050039Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIHitgbygEBoV7xM3loHQXQfE0PtMBEsEzUGmVcls3qXTAiEAhGjYxwWcaIoQgKTApmnb6CsW3JUmGIWqcbFoECHSv%2FUqiAQIw%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFGXtw36Y5XuXOFfrircAyM0NwsoBLofoQTxKQ1Teo5iJPAxTqrq6m5vAP5w5qKiPbR3HhKAGpMX7B4l250k3MiajHAksF6B4HxOvaJqbqBEkhN%2B8Z4Vzd0%2BcbwmTiO5QRQYiamNi9l6M4V9P6RrloJIb4sDvusqYNeZpWxRQ%2B6aqMoaaRrEk3fCwGFjn9o8RpQFXIoXjSmEzXd3Is7wnal%2B63OlOtAcnLX9qqkbm6pgeY3WJHcvw7qIcgcZi20qTNqFRXtaPW4t5wjrF6zK%2BtoVxYKnG%2BbT8zQrhH8Bi1jKuiqNWHva%2FFbfNBXbg2zv1JjN9%2FFzCflWZhfc%2F1EAZHteYtDaAMtvozFbL55ZMe6cAkwhybGgw00w4UnPJaYdMUrzsQTeFFHdvL6nnvOA%2FeaQ3Ci0O8a%2FoqreaxcfcrqiUI%2FWlpvw8zLzNvvuWfyZYKO8QZN%2Fz6V%2BhS9MlTVoLv2fFemxfEoCYVDz9Sg2DQYADQVs1zJw8OVQz1f0qt5RubqsVG4xHBA5t9CgL%2BKd%2BlIhjD309bFezVV9ezZdXVLZRfPW93yivm2%2BE1I40zspBtas65802z9m8bEIHVBRBWBAND%2FTBU14Qs9rCs6f%2B4T28rfOCU6G%2BCWnbrK3UQ7jdJGZboJ2%2BbS3wdzUMIHh6dcGOqUBZvWff9T%2Fe71xhv4G0J9MX7o5Qwkg%2BxoCAz7XG4ECmGwNEmMq7WX5moIyYhLFnS%2Bq0LxxYgX9utxwTb2WwHxhP5fUMaj%2FjB9IH5eFEc7NBAGEnp2dAwQAq4AZ%2F5scyNahmE%2FGsshTIyJFnekMEUspKwqZ24c9lBw9iSekIaLKW8hQjI4uQVqSmhBe9luG4Y%2FZVYChIL1sy6sC0EQlXMJj60lWLacu&X-Amz-Signature=d62d4f32b22c259803d484e6e03399646441f7566cf0d21bd02b23f4cabb8a55&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![팔로우, 투표 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/3afd5fac-9dc9-4207-94aa-f93e592c1fc7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662YPCHENV%2F20261116%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261116T050039Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIHitgbygEBoV7xM3loHQXQfE0PtMBEsEzUGmVcls3qXTAiEAhGjYxwWcaIoQgKTApmnb6CsW3JUmGIWqcbFoECHSv%2FUqiAQIw%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFGXtw36Y5XuXOFfrircAyM0NwsoBLofoQTxKQ1Teo5iJPAxTqrq6m5vAP5w5qKiPbR3HhKAGpMX7B4l250k3MiajHAksF6B4HxOvaJqbqBEkhN%2B8Z4Vzd0%2BcbwmTiO5QRQYiamNi9l6M4V9P6RrloJIb4sDvusqYNeZpWxRQ%2B6aqMoaaRrEk3fCwGFjn9o8RpQFXIoXjSmEzXd3Is7wnal%2B63OlOtAcnLX9qqkbm6pgeY3WJHcvw7qIcgcZi20qTNqFRXtaPW4t5wjrF6zK%2BtoVxYKnG%2BbT8zQrhH8Bi1jKuiqNWHva%2FFbfNBXbg2zv1JjN9%2FFzCflWZhfc%2F1EAZHteYtDaAMtvozFbL55ZMe6cAkwhybGgw00w4UnPJaYdMUrzsQTeFFHdvL6nnvOA%2FeaQ3Ci0O8a%2FoqreaxcfcrqiUI%2FWlpvw8zLzNvvuWfyZYKO8QZN%2Fz6V%2BhS9MlTVoLv2fFemxfEoCYVDz9Sg2DQYADQVs1zJw8OVQz1f0qt5RubqsVG4xHBA5t9CgL%2BKd%2BlIhjD309bFezVV9ezZdXVLZRfPW93yivm2%2BE1I40zspBtas65802z9m8bEIHVBRBWBAND%2FTBU14Qs9rCs6f%2B4T28rfOCU6G%2BCWnbrK3UQ7jdJGZboJ2%2BbS3wdzUMIHh6dcGOqUBZvWff9T%2Fe71xhv4G0J9MX7o5Qwkg%2BxoCAz7XG4ECmGwNEmMq7WX5moIyYhLFnS%2Bq0LxxYgX9utxwTb2WwHxhP5fUMaj%2FjB9IH5eFEc7NBAGEnp2dAwQAq4AZ%2F5scyNahmE%2FGsshTIyJFnekMEUspKwqZ24c9lBw9iSekIaLKW8hQjI4uQVqSmhBe9luG4Y%2FZVYChIL1sy6sC0EQlXMJj60lWLacu&X-Amz-Signature=d1000bb9e6b0bdd882ec153a106e77cc6f5dcacd69eb49b85e4d4fb878a72afe&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![크레딧, 조공 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/14fcc257-93f2-41a4-beea-289258d1487f/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662YPCHENV%2F20261116%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261116T050039Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIHitgbygEBoV7xM3loHQXQfE0PtMBEsEzUGmVcls3qXTAiEAhGjYxwWcaIoQgKTApmnb6CsW3JUmGIWqcbFoECHSv%2FUqiAQIw%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFGXtw36Y5XuXOFfrircAyM0NwsoBLofoQTxKQ1Teo5iJPAxTqrq6m5vAP5w5qKiPbR3HhKAGpMX7B4l250k3MiajHAksF6B4HxOvaJqbqBEkhN%2B8Z4Vzd0%2BcbwmTiO5QRQYiamNi9l6M4V9P6RrloJIb4sDvusqYNeZpWxRQ%2B6aqMoaaRrEk3fCwGFjn9o8RpQFXIoXjSmEzXd3Is7wnal%2B63OlOtAcnLX9qqkbm6pgeY3WJHcvw7qIcgcZi20qTNqFRXtaPW4t5wjrF6zK%2BtoVxYKnG%2BbT8zQrhH8Bi1jKuiqNWHva%2FFbfNBXbg2zv1JjN9%2FFzCflWZhfc%2F1EAZHteYtDaAMtvozFbL55ZMe6cAkwhybGgw00w4UnPJaYdMUrzsQTeFFHdvL6nnvOA%2FeaQ3Ci0O8a%2FoqreaxcfcrqiUI%2FWlpvw8zLzNvvuWfyZYKO8QZN%2Fz6V%2BhS9MlTVoLv2fFemxfEoCYVDz9Sg2DQYADQVs1zJw8OVQz1f0qt5RubqsVG4xHBA5t9CgL%2BKd%2BlIhjD309bFezVV9ezZdXVLZRfPW93yivm2%2BE1I40zspBtas65802z9m8bEIHVBRBWBAND%2FTBU14Qs9rCs6f%2B4T28rfOCU6G%2BCWnbrK3UQ7jdJGZboJ2%2BbS3wdzUMIHh6dcGOqUBZvWff9T%2Fe71xhv4G0J9MX7o5Qwkg%2BxoCAz7XG4ECmGwNEmMq7WX5moIyYhLFnS%2Bq0LxxYgX9utxwTb2WwHxhP5fUMaj%2FjB9IH5eFEc7NBAGEnp2dAwQAq4AZ%2F5scyNahmE%2FGsshTIyJFnekMEUspKwqZ24c9lBw9iSekIaLKW8hQjI4uQVqSmhBe9luG4Y%2FZVYChIL1sy6sC0EQlXMJj60lWLacu&X-Amz-Signature=ec471cebf4f7c07106a59d5f922310dcd6b7b8037d030f0a4b53d269fc822456&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


    ![후원 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/90bf2e8c-87ca-4829-aff1-27be82131f4a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662YPCHENV%2F20261116%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261116T050039Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIHitgbygEBoV7xM3loHQXQfE0PtMBEsEzUGmVcls3qXTAiEAhGjYxwWcaIoQgKTApmnb6CsW3JUmGIWqcbFoECHSv%2FUqiAQIw%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFGXtw36Y5XuXOFfrircAyM0NwsoBLofoQTxKQ1Teo5iJPAxTqrq6m5vAP5w5qKiPbR3HhKAGpMX7B4l250k3MiajHAksF6B4HxOvaJqbqBEkhN%2B8Z4Vzd0%2BcbwmTiO5QRQYiamNi9l6M4V9P6RrloJIb4sDvusqYNeZpWxRQ%2B6aqMoaaRrEk3fCwGFjn9o8RpQFXIoXjSmEzXd3Is7wnal%2B63OlOtAcnLX9qqkbm6pgeY3WJHcvw7qIcgcZi20qTNqFRXtaPW4t5wjrF6zK%2BtoVxYKnG%2BbT8zQrhH8Bi1jKuiqNWHva%2FFbfNBXbg2zv1JjN9%2FFzCflWZhfc%2F1EAZHteYtDaAMtvozFbL55ZMe6cAkwhybGgw00w4UnPJaYdMUrzsQTeFFHdvL6nnvOA%2FeaQ3Ci0O8a%2FoqreaxcfcrqiUI%2FWlpvw8zLzNvvuWfyZYKO8QZN%2Fz6V%2BhS9MlTVoLv2fFemxfEoCYVDz9Sg2DQYADQVs1zJw8OVQz1f0qt5RubqsVG4xHBA5t9CgL%2BKd%2BlIhjD309bFezVV9ezZdXVLZRfPW93yivm2%2BE1I40zspBtas65802z9m8bEIHVBRBWBAND%2FTBU14Qs9rCs6f%2B4T28rfOCU6G%2BCWnbrK3UQ7jdJGZboJ2%2BbS3wdzUMIHh6dcGOqUBZvWff9T%2Fe71xhv4G0J9MX7o5Qwkg%2BxoCAz7XG4ECmGwNEmMq7WX5moIyYhLFnS%2Bq0LxxYgX9utxwTb2WwHxhP5fUMaj%2FjB9IH5eFEc7NBAGEnp2dAwQAq4AZ%2F5scyNahmE%2FGsshTIyJFnekMEUspKwqZ24c9lBw9iSekIaLKW8hQjI4uQVqSmhBe9luG4Y%2FZVYChIL1sy6sC0EQlXMJj60lWLacu&X-Amz-Signature=6c8de06a9c9405f39c61ee8db27cadf12231628c896a5ea50f9e9d26b4467264&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Diagram_from_dbdiagram.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/c8ff27b9-8871-4002-ab2d-75445cadf6c6/Diagram_from_dbdiagram.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667337TY7C%2F20261116%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261116T050039Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIGcG4VNYGWxEkMqwagF2WHL0Vk2YsCFK1GyTX3zOFpwZAiA2wDuX79zNIvTOdB6NLw%2FRf9n5O6pFkhk%2FtLSOCT4%2FjSqIBAjE%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMxRxrXw9hVbfLVUxIKtwDzaODLuoZbAg2UTy0yM9cSrXna2Y0W7zrsPbc7bo%2BtzWfqeGvKroXf%2Bl8786fiQi4Sre47q32C8Im9%2BWTUci2u%2B19BIJHzwWk2bqSvpa6N5qQnZ%2FcYsGLq52ym8IbPveORjyiSlWWoKpdL4tfVIUg9wUpW6PIXAIIo%2F4hm47LnRKljoiNQ7KR%2Fd743wXjMPxJZYQVktRUv5sDKJxCBpIiiLLyxb8%2FmteldLeNT9y8SF%2FgiTwgrPW5nBCYkI2C63eRTOQuCuvw3o%2F8%2FW0zz31Irr89LAnq7%2BOaO8vWReNGXrn3lWzxL1etGwjekxcf3%2Bdpe7rQECB2DYQkuP%2B6ipZMVWRtyVt2dm51RSOg3lHxQYCrY7D2HpmnuwnEsFSnGRewbiPdfttsaOxoFHiZeGhB2SxDy5PcKG3GZo%2Bc5zhY2dRlPU0YrZoQDlPlOS7dkRKSaD%2FSxB9s6XTpUp6a1%2BI4gBWMpP8cBt%2BG4pXR8HcWi%2FIVtdZdaTxKvqlTQIp3LHAZ%2BGZsJDKZL7eoM%2FbC5N18pas4WEFY051uPZGQUPGTdmjEd%2FZSv33OOfCBL1QB80rNGn9OTm2%2BteAq31e22%2BkSXYIFxmbaXl52VyMCcN3NN%2FR7vLg6r1J6riOPI9sw%2Burp1wY6pgEGZHHb76VYT9IwdgseowCMi44TYh%2BmgJfZAnORO0%2FD4Rr3MZQDS6QuzaEjid1z7vA3xgFHQtu%2BGUt892Iuj4%2BrhtStL8mO10qtn4SIBZmfZNVU26t%2F7V5%2FjucSYntnijKxtH8dY8VIcPB2KTzQuq1wEonI0VhxFDp2WaCYaUzOnKfsQv1E7UVuRbtSVpuJkTAYUxH0OktKvwKgV3%2F9Z8CYf2dAo5NR&X-Amz-Signature=9637e627e0907d90ed7257b8bd38b3287f3c626869849f8497b234738ac26dbb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

