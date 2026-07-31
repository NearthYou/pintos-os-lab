# Verification map

재실행 결과와 당시 PR 기록을 같은 수준의 증거로 섞지 않습니다. 재실행 결과는 현재 보존된 소스를 다시 빌드해 얻었고, 당시 기록은 PR과 CI에 남아 있는 내용입니다.

## 재실행 결과

| 단계 | 소스 커밋 | 명령 | 실행일 | 결과 |
| --- | --- | --- | --- | --- |
| Phase 1 | `739dc58` | `make -C threads check` | 2026-07-18 | Threads 27/27 통과 |
| Phase 1 | `739dc58` | `make -C userprog check` | 2026-07-18 | User Programs 95/95 통과 |
| Phase 2 | `2f84f63` | `make -C vm check` | 2026-08-01 | 전체 120/141 통과, 이 중 VM 42/47 통과 |

Phase 2는 저장소의 `.devcontainer/Dockerfile`로 만든 linux/amd64 환경에서 실행했습니다.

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

전체 141개 기준으로는 VM 5개와 Threads 16개가 실패했습니다. Threads 실패 16개는 모두 `thread_current()`의 `is_thread(t)` assertion에서 같은 kernel panic으로 종료됐습니다. 따라서 이 문서는 VM 전체 통과를 주장하지 않습니다.

## 당시 PR 기록

| 범위 | 근거 | 확인 가능한 내용 | 한계 |
| --- | --- | --- | --- |
| Anonymous swap | Phase 2 PR #96 | `swap-anon` 통과 기록과 slot 처리 변경 | 현재 전체 재실행 결과를 대신하지 않음 |
| Frame eviction | Phase 2 관련 PR과 commit | frame 소유자의 page table을 기준으로 eviction하도록 변경 | 전체 VM 기능을 개인 구현으로 주장하지 않음 |
| SPT, frame, lazy loading | 팀 저장소 commit과 review 기록 | 페어프로그래밍 및 통합 이력 | 개인 단독 기여가 아님 |

상세 PR과 commit 연결은 [기여 지도](contributions.md)를 확인하세요.
