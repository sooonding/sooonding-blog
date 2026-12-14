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

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/cf58a057-1d0c-4c87-9646-4c2a419ae386/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XKW5EBBA%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T124251Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC9vKuwHhkc21cQecdafEPRHrWct%2FrxyX%2BP6YelcwezFwIgAapN9Dzx8Hx%2Fe2rwLBJQNrMRws9TjSAxvQAw8H13Zwkq%2FwMIaxAAGgw2Mzc0MjMxODM4MDUiDDmaebjrlxJFNO66uyrcA4P70scmpj35E%2Bp9ocNzFkWwS29irEZKqH6h%2BydrfJY3plCUPe%2FaFGKLQ7MSgPzLFLfrDNdMrtmcOGMLdfHhOfDBoiV6dL5UPwYpsKm4ouxPkwwg2NANKGSDEJvdUGhMxy8o5n8nbgUrLs9OhPGAloo1BQuRGW4T1n6ODEuHBQ796O%2BJhYIajZo25RjrYhrDgyL6mul7gx35HAMC%2FMLVGobgrUaAY0wEeaWDW4kPTqH%2FhAlRCPrJo8lKkACVBafkhYs8swcPlH%2FRqluFYVfFzurLgwahLJedFIt0K%2BAwHJYYKdMMm8WnaBP89ayktOXa5vTwFapsExuqS5P%2BZuGHVR85JRru7l8yLUYB560IAP%2Ffxasxr%2Fjcvfa4OmRlaER8dcYpbJppOoZWvobTOgZuPaYcX15%2BQ7rbUYgH5XaskBE7njNylDiyFLmu%2FnTLQiqNl1zWEAxK4eLuh2LIlgaqOSLkSQHLtPqlw8ON4%2Fn1DeTfR6lglMYu%2BRhD032XqtSWgqWWLHAJfRXfJBYTPYcrK%2FuDCkkqdm1gFq01Cb%2FrPwiILzNZhpvjVErJKX0ynQO%2BBOEYZ4RjJsDHbpJ%2Fin6rtJ345dXhxDqWylPU7%2Bf95MjspEubiP0wTqVwGuybMJ6W%2F9gGOqUBqM%2BuOH%2FcP4igGDna50JpSkxwMHZIg1ERa7wL%2FMFjB2tcErFFdenRK3Tp62wSmLeyWwza2JFouKoR8A1SwPxqERIUVqZidEBd3ULCXPf%2FfnmpINY%2BWF0W2CbTsM1NHJXR7BRDbQ%2F0gcqU12Iud3px1ZGdJReASC40laGS9uetJxzbUYSD8AXnDS4IVK9pzpvHXwS2ZWqQI0heZwfVWcagPzyyo5V8&X-Amz-Signature=439b3cbcd72c58b8214796716c89994e53c1c55e461913fa69b15accb3af6f44&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=92a8cf0d6847a6bb&x-notion-source=api)


### 데이터 명세서


    ![유저(사용자) 테이블 : 사용자 정보를 관리하는 테이블 username에 UNIQUE 제약조건을 추가하여 중복 가입 방지 프로필 이미지는 선택적 기입 가능하게 설계](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/ac91cfb1-8136-4129-bfaf-c75363d81147/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XMCFZE3X%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T124252Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDgFy4JGdLR24yjc6gSduFNybU0xsyv8LcYpa4gsUlaYgIgb7YxicU%2BeWZxImqvfXfPmmfR4%2FfbRgMklhWnRwXFymYq%2FwMIbBAAGgw2Mzc0MjMxODM4MDUiDPqxcm2VWoTsJ7v33CrcA3GOziJiZvs%2BcGYEtgpBeCll5vPSiHseAdLIzXPsbCIgwXYljjl5WbHarltNTV9AnrbvvZ135VTXUpzU8clP%2FbIQTwMyV4OSDodvkJUxy6EW8Hy7LAQsc7S%2B9c9UazRgH3B8pEN1R5AlqPQHqYpV%2BI9XT2KGMQISib80AqXSPiiRbsuTf3PpV28ozIUfTQX2mjLF7n%2Fije0G80dx0iyGSV%2BMHrvfHr%2BiTOfIIGDSycA3iDGi4KlCD%2BP10CCuJ0AWtdhw48fDnqejvPFWItCOERK9FzZ1M4lNaq7ZbrcES3QQHl%2Fi7FVPxNoAqMJfrjNEtSQrg0QXbJ2Y%2B3x4UXZGZ0QjGqCSmJdhp0GZQLZLzRauYXwzn31wJMHQWS4mR04QMU00kMUzamTkIpoTTqJjZ9vhyYUbQ4BKLkhAf%2FhENqzy%2FxcVX1TGidUMqKryzjAGOV3VZMbdkWdL52M2U%2BmFzywgyedpRE6%2FsbnNmGLwCrutVQPqqM25c30TcQo3yS0tVxexFuGZpMngOz7ZvIkolhDc6ScmVMTO1KcPOtOTkVDfxJLsb66VqJnyD8NCp8loChNO3Mh2h6ykei67C70D96tIIno8JfX1zOBZFqhJ1kgU5YtjVDZ5RHJj6ceZMNWW%2F9gGOqUBUwTxyAhkbbohvjIyAzhZxeFW%2FaSaPEdio3ASoQB3J%2BtsTJTYJO8lRoTAq7lb8MJDpIjpSFdUj4C0rAWTPkb8J7OaVv7YXr%2BKEU%2Fq7Kxb2aY5xsLI38g27%2FExPVMwoBNPEh6KW%2FUFG8R9rAWcidvFzoMFqweMNj9FBJxXT9tVtAGRb3HzYUksMZA%2BDFiTaIF6Sqp9xoldAc7VzAw2JVx3VShvoZl%2B&X-Amz-Signature=ee50224d78465a5da4d284151273abe6c258989214bd2e15b455d65cfa793d44&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5c140fb8bb9482e5&x-notion-source=api)


    ![아티스트 테이블 artist_company는 NULL 허용 (독립 아티스트 고려), 데뷔일을 별도로 관리하여 연차별 분류 가능](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/9bdcd9f5-6777-4650-9389-febdfaae1a9c/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XMCFZE3X%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T124252Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDgFy4JGdLR24yjc6gSduFNybU0xsyv8LcYpa4gsUlaYgIgb7YxicU%2BeWZxImqvfXfPmmfR4%2FfbRgMklhWnRwXFymYq%2FwMIbBAAGgw2Mzc0MjMxODM4MDUiDPqxcm2VWoTsJ7v33CrcA3GOziJiZvs%2BcGYEtgpBeCll5vPSiHseAdLIzXPsbCIgwXYljjl5WbHarltNTV9AnrbvvZ135VTXUpzU8clP%2FbIQTwMyV4OSDodvkJUxy6EW8Hy7LAQsc7S%2B9c9UazRgH3B8pEN1R5AlqPQHqYpV%2BI9XT2KGMQISib80AqXSPiiRbsuTf3PpV28ozIUfTQX2mjLF7n%2Fije0G80dx0iyGSV%2BMHrvfHr%2BiTOfIIGDSycA3iDGi4KlCD%2BP10CCuJ0AWtdhw48fDnqejvPFWItCOERK9FzZ1M4lNaq7ZbrcES3QQHl%2Fi7FVPxNoAqMJfrjNEtSQrg0QXbJ2Y%2B3x4UXZGZ0QjGqCSmJdhp0GZQLZLzRauYXwzn31wJMHQWS4mR04QMU00kMUzamTkIpoTTqJjZ9vhyYUbQ4BKLkhAf%2FhENqzy%2FxcVX1TGidUMqKryzjAGOV3VZMbdkWdL52M2U%2BmFzywgyedpRE6%2FsbnNmGLwCrutVQPqqM25c30TcQo3yS0tVxexFuGZpMngOz7ZvIkolhDc6ScmVMTO1KcPOtOTkVDfxJLsb66VqJnyD8NCp8loChNO3Mh2h6ykei67C70D96tIIno8JfX1zOBZFqhJ1kgU5YtjVDZ5RHJj6ceZMNWW%2F9gGOqUBUwTxyAhkbbohvjIyAzhZxeFW%2FaSaPEdio3ASoQB3J%2BtsTJTYJO8lRoTAq7lb8MJDpIjpSFdUj4C0rAWTPkb8J7OaVv7YXr%2BKEU%2Fq7Kxb2aY5xsLI38g27%2FExPVMwoBNPEh6KW%2FUFG8R9rAWcidvFzoMFqweMNj9FBJxXT9tVtAGRb3HzYUksMZA%2BDFiTaIF6Sqp9xoldAc7VzAw2JVx3VShvoZl%2B&X-Amz-Signature=d71778f5cc81ad6ae0f3bed5d20f24f743feac5612822bbf5df6abe4ea1aba3e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=555b8b53f59fbc37&x-notion-source=api)


    ![팔로우, 투표 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/3afd5fac-9dc9-4207-94aa-f93e592c1fc7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XMCFZE3X%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T124252Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDgFy4JGdLR24yjc6gSduFNybU0xsyv8LcYpa4gsUlaYgIgb7YxicU%2BeWZxImqvfXfPmmfR4%2FfbRgMklhWnRwXFymYq%2FwMIbBAAGgw2Mzc0MjMxODM4MDUiDPqxcm2VWoTsJ7v33CrcA3GOziJiZvs%2BcGYEtgpBeCll5vPSiHseAdLIzXPsbCIgwXYljjl5WbHarltNTV9AnrbvvZ135VTXUpzU8clP%2FbIQTwMyV4OSDodvkJUxy6EW8Hy7LAQsc7S%2B9c9UazRgH3B8pEN1R5AlqPQHqYpV%2BI9XT2KGMQISib80AqXSPiiRbsuTf3PpV28ozIUfTQX2mjLF7n%2Fije0G80dx0iyGSV%2BMHrvfHr%2BiTOfIIGDSycA3iDGi4KlCD%2BP10CCuJ0AWtdhw48fDnqejvPFWItCOERK9FzZ1M4lNaq7ZbrcES3QQHl%2Fi7FVPxNoAqMJfrjNEtSQrg0QXbJ2Y%2B3x4UXZGZ0QjGqCSmJdhp0GZQLZLzRauYXwzn31wJMHQWS4mR04QMU00kMUzamTkIpoTTqJjZ9vhyYUbQ4BKLkhAf%2FhENqzy%2FxcVX1TGidUMqKryzjAGOV3VZMbdkWdL52M2U%2BmFzywgyedpRE6%2FsbnNmGLwCrutVQPqqM25c30TcQo3yS0tVxexFuGZpMngOz7ZvIkolhDc6ScmVMTO1KcPOtOTkVDfxJLsb66VqJnyD8NCp8loChNO3Mh2h6ykei67C70D96tIIno8JfX1zOBZFqhJ1kgU5YtjVDZ5RHJj6ceZMNWW%2F9gGOqUBUwTxyAhkbbohvjIyAzhZxeFW%2FaSaPEdio3ASoQB3J%2BtsTJTYJO8lRoTAq7lb8MJDpIjpSFdUj4C0rAWTPkb8J7OaVv7YXr%2BKEU%2Fq7Kxb2aY5xsLI38g27%2FExPVMwoBNPEh6KW%2FUFG8R9rAWcidvFzoMFqweMNj9FBJxXT9tVtAGRb3HzYUksMZA%2BDFiTaIF6Sqp9xoldAc7VzAw2JVx3VShvoZl%2B&X-Amz-Signature=ffc918e94edd5eef10c9161e2d54c1aa1da7a37f83600513e7e3d12282859b8a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4378997cc50e1a6b&x-notion-source=api)


    ![크레딧, 조공 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/14fcc257-93f2-41a4-beea-289258d1487f/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XMCFZE3X%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T124252Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDgFy4JGdLR24yjc6gSduFNybU0xsyv8LcYpa4gsUlaYgIgb7YxicU%2BeWZxImqvfXfPmmfR4%2FfbRgMklhWnRwXFymYq%2FwMIbBAAGgw2Mzc0MjMxODM4MDUiDPqxcm2VWoTsJ7v33CrcA3GOziJiZvs%2BcGYEtgpBeCll5vPSiHseAdLIzXPsbCIgwXYljjl5WbHarltNTV9AnrbvvZ135VTXUpzU8clP%2FbIQTwMyV4OSDodvkJUxy6EW8Hy7LAQsc7S%2B9c9UazRgH3B8pEN1R5AlqPQHqYpV%2BI9XT2KGMQISib80AqXSPiiRbsuTf3PpV28ozIUfTQX2mjLF7n%2Fije0G80dx0iyGSV%2BMHrvfHr%2BiTOfIIGDSycA3iDGi4KlCD%2BP10CCuJ0AWtdhw48fDnqejvPFWItCOERK9FzZ1M4lNaq7ZbrcES3QQHl%2Fi7FVPxNoAqMJfrjNEtSQrg0QXbJ2Y%2B3x4UXZGZ0QjGqCSmJdhp0GZQLZLzRauYXwzn31wJMHQWS4mR04QMU00kMUzamTkIpoTTqJjZ9vhyYUbQ4BKLkhAf%2FhENqzy%2FxcVX1TGidUMqKryzjAGOV3VZMbdkWdL52M2U%2BmFzywgyedpRE6%2FsbnNmGLwCrutVQPqqM25c30TcQo3yS0tVxexFuGZpMngOz7ZvIkolhDc6ScmVMTO1KcPOtOTkVDfxJLsb66VqJnyD8NCp8loChNO3Mh2h6ykei67C70D96tIIno8JfX1zOBZFqhJ1kgU5YtjVDZ5RHJj6ceZMNWW%2F9gGOqUBUwTxyAhkbbohvjIyAzhZxeFW%2FaSaPEdio3ASoQB3J%2BtsTJTYJO8lRoTAq7lb8MJDpIjpSFdUj4C0rAWTPkb8J7OaVv7YXr%2BKEU%2Fq7Kxb2aY5xsLI38g27%2FExPVMwoBNPEh6KW%2FUFG8R9rAWcidvFzoMFqweMNj9FBJxXT9tVtAGRb3HzYUksMZA%2BDFiTaIF6Sqp9xoldAc7VzAw2JVx3VShvoZl%2B&X-Amz-Signature=e68110c87d824c4d0f35cc0337b2e20cde49c64183847b5e6d82412492551727&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=629bcb9b44ea2469&x-notion-source=api)


    ![후원 테이블](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/90bf2e8c-87ca-4829-aff1-27be82131f4a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XMCFZE3X%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T124252Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDgFy4JGdLR24yjc6gSduFNybU0xsyv8LcYpa4gsUlaYgIgb7YxicU%2BeWZxImqvfXfPmmfR4%2FfbRgMklhWnRwXFymYq%2FwMIbBAAGgw2Mzc0MjMxODM4MDUiDPqxcm2VWoTsJ7v33CrcA3GOziJiZvs%2BcGYEtgpBeCll5vPSiHseAdLIzXPsbCIgwXYljjl5WbHarltNTV9AnrbvvZ135VTXUpzU8clP%2FbIQTwMyV4OSDodvkJUxy6EW8Hy7LAQsc7S%2B9c9UazRgH3B8pEN1R5AlqPQHqYpV%2BI9XT2KGMQISib80AqXSPiiRbsuTf3PpV28ozIUfTQX2mjLF7n%2Fije0G80dx0iyGSV%2BMHrvfHr%2BiTOfIIGDSycA3iDGi4KlCD%2BP10CCuJ0AWtdhw48fDnqejvPFWItCOERK9FzZ1M4lNaq7ZbrcES3QQHl%2Fi7FVPxNoAqMJfrjNEtSQrg0QXbJ2Y%2B3x4UXZGZ0QjGqCSmJdhp0GZQLZLzRauYXwzn31wJMHQWS4mR04QMU00kMUzamTkIpoTTqJjZ9vhyYUbQ4BKLkhAf%2FhENqzy%2FxcVX1TGidUMqKryzjAGOV3VZMbdkWdL52M2U%2BmFzywgyedpRE6%2FsbnNmGLwCrutVQPqqM25c30TcQo3yS0tVxexFuGZpMngOz7ZvIkolhDc6ScmVMTO1KcPOtOTkVDfxJLsb66VqJnyD8NCp8loChNO3Mh2h6ykei67C70D96tIIno8JfX1zOBZFqhJ1kgU5YtjVDZ5RHJj6ceZMNWW%2F9gGOqUBUwTxyAhkbbohvjIyAzhZxeFW%2FaSaPEdio3ASoQB3J%2BtsTJTYJO8lRoTAq7lb8MJDpIjpSFdUj4C0rAWTPkb8J7OaVv7YXr%2BKEU%2Fq7Kxb2aY5xsLI38g27%2FExPVMwoBNPEh6KW%2FUFG8R9rAWcidvFzoMFqweMNj9FBJxXT9tVtAGRb3HzYUksMZA%2BDFiTaIF6Sqp9xoldAc7VzAw2JVx3VShvoZl%2B&X-Amz-Signature=2653705df0fff6bc0754c8f2c3fc226f6154d08a513aa0ce72550bf6b4113420&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e3f4a0c1d0d89bcf&x-notion-source=api)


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


![Diagram_from_dbdiagram.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4e1eaacf-7652-45ea-9e3f-3232f5fbcc03/c8ff27b9-8871-4002-ab2d-75445cadf6c6/Diagram_from_dbdiagram.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XKW5EBBA%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T124251Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC9vKuwHhkc21cQecdafEPRHrWct%2FrxyX%2BP6YelcwezFwIgAapN9Dzx8Hx%2Fe2rwLBJQNrMRws9TjSAxvQAw8H13Zwkq%2FwMIaxAAGgw2Mzc0MjMxODM4MDUiDDmaebjrlxJFNO66uyrcA4P70scmpj35E%2Bp9ocNzFkWwS29irEZKqH6h%2BydrfJY3plCUPe%2FaFGKLQ7MSgPzLFLfrDNdMrtmcOGMLdfHhOfDBoiV6dL5UPwYpsKm4ouxPkwwg2NANKGSDEJvdUGhMxy8o5n8nbgUrLs9OhPGAloo1BQuRGW4T1n6ODEuHBQ796O%2BJhYIajZo25RjrYhrDgyL6mul7gx35HAMC%2FMLVGobgrUaAY0wEeaWDW4kPTqH%2FhAlRCPrJo8lKkACVBafkhYs8swcPlH%2FRqluFYVfFzurLgwahLJedFIt0K%2BAwHJYYKdMMm8WnaBP89ayktOXa5vTwFapsExuqS5P%2BZuGHVR85JRru7l8yLUYB560IAP%2Ffxasxr%2Fjcvfa4OmRlaER8dcYpbJppOoZWvobTOgZuPaYcX15%2BQ7rbUYgH5XaskBE7njNylDiyFLmu%2FnTLQiqNl1zWEAxK4eLuh2LIlgaqOSLkSQHLtPqlw8ON4%2Fn1DeTfR6lglMYu%2BRhD032XqtSWgqWWLHAJfRXfJBYTPYcrK%2FuDCkkqdm1gFq01Cb%2FrPwiILzNZhpvjVErJKX0ynQO%2BBOEYZ4RjJsDHbpJ%2Fin6rtJ345dXhxDqWylPU7%2Bf95MjspEubiP0wTqVwGuybMJ6W%2F9gGOqUBqM%2BuOH%2FcP4igGDna50JpSkxwMHZIg1ERa7wL%2FMFjB2tcErFFdenRK3Tp62wSmLeyWwza2JFouKoR8A1SwPxqERIUVqZidEBd3ULCXPf%2FfnmpINY%2BWF0W2CbTsM1NHJXR7BRDbQ%2F0gcqU12Iud3px1ZGdJReASC40laGS9uetJxzbUYSD8AXnDS4IVK9pzpvHXwS2ZWqQI0heZwfVWcagPzyyo5V8&X-Amz-Signature=fd724078fe07ed426b66d069658ab000232892c586ea37988ae938e5b4a4b925&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1932e430a1a40327&x-notion-source=api)

