# 검증 결과

## Threads와 User Programs

| 명령 | 결과 |
| --- | ---: |
| `make -C threads check` | 27/27 통과 |
| `make -C userprog check` | 95/95 통과 |

## Virtual Memory

| 구현 | 관련 PR |
| --- | --- |
| Anonymous swap | [PR 92](https://github.com/whiskend/pintos_302_G1/pull/92) |
| Frame eviction | [PR 96](https://github.com/whiskend/pintos_302_G1/pull/96) |
| SPT와 lazy loading | [PR 85](https://github.com/whiskend/pintos_302_G1/pull/85), [PR 88](https://github.com/whiskend/pintos_302_G1/pull/88) |
| SPT copy와 cleanup | [PR 99](https://github.com/whiskend/pintos_302_G1/pull/99), [PR 102](https://github.com/whiskend/pintos_302_G1/pull/102) |

## 실행

```bash
source ./activate
make -C threads check
make -C userprog check
make -C vm check
```
