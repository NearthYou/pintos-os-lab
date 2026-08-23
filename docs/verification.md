# 검증 기록

현재 재실행 결과와 당시 PR 기록을 같은 증거로 섞지 않습니다. 재실행 결과는 보존된 원본 소스를 다시 빌드한 기록이고, PR은 구현과 통합 이력을 확인하는 자료입니다.

## 재실행 결과

| 단계 | 소스 commit | 명령 | 실행일 | 결과 |
| --- | --- | --- | --- | --- |
| Phase 1 | `739dc58` | `make -C threads check` | 2026-07-18 | Threads 27/27 통과 |
| Phase 1 | `739dc58` | `make -C userprog check` | 2026-07-18 | User Programs 95/95 통과 |
| Phase 2 | `2f84f63` | `make -C vm check` | 2026-08-01 | 전체 120/141 통과, VM 42/47 통과 |

Phase 2는 원본 저장소의 `.devcontainer/Dockerfile`로 만든 linux/amd64 환경에서 실행했습니다.

```bash
source ./activate
make -C vm check
```

VM에서 실패한 테스트는 다음 5개입니다.

- `tests/vm/mmap-kernel`
- `tests/vm/mmap-misalign`
- `tests/vm/mmap-unmap`
- `tests/vm/page-merge-mm`
- `tests/vm/cow/cow-simple`

전체 141개 기준으로는 VM 5개와 Threads 16개가 실패했습니다. Threads 실패는 모두 `thread_current()`의 `is_thread(t)` assertion에서 같은 kernel panic으로 끝났습니다. 따라서 VM과 전체 suite 통과를 주장하지 않습니다.

## 당시 PR 기록

| 범위 | 근거 | 확인 가능한 내용 | 한계 |
| --- | --- | --- | --- |
| Anonymous swap | [Phase 2 PR 92](https://github.com/whiskend/pintos_302_G1/pull/92) | swap table과 anonymous swap 구현 | 현재 전체 재실행 결과를 대신하지 않음 |
| Frame eviction | [Phase 2 PR 96](https://github.com/whiskend/pintos_302_G1/pull/96) | frame 소유자의 page table을 기준으로 eviction | mmap과 copy를 포함한 전체 VM 단독 구현이 아님 |
| SPT와 lazy loading | [Phase 2 PR 85](https://github.com/whiskend/pintos_302_G1/pull/85), [PR 88](https://github.com/whiskend/pintos_302_G1/pull/88) | SPT 구조와 lazy page 통합 | 페어와 팀 구현 |
| SPT copy와 cleanup | [Phase 2 PR 99](https://github.com/whiskend/pintos_302_G1/pull/99), [PR 102](https://github.com/whiskend/pintos_302_G1/pull/102) | copy와 종료 자원 정리 | 선행 구현과 후속 수정 구분 |

PR과 commit별 역할은 [기여 기록](contributions.md)에 정리했습니다.
