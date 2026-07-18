# Verification map

| 저장소 | 커밋 | 명령 | 근거 유형 | 결과 | 남은 한계 |
| --- | --- | --- | --- | --- | --- |
| Phase 1 | `739dc58` | `make -C threads check` | fresh, 2026-07-18 | `All 27 tests passed.` | 기존 compiler warnings |
| Phase 1 | `739dc58` | `make -C userprog check` | fresh, 2026-07-18 | `All 95 tests passed.` | 기존 compiler warnings |
| Phase 2 | PR #96 시점 | `make -C pintos/vm/build tests/vm/swap-anon.result` | historical PR record | `swap-anon` 통과 기록 | 당시 mmap·SPT copy 의존 범위 미완성 |
| Phase 2 | `e573b78` | `make -C vm check` | 현재 재현 명령 | 이번 정리에서 미실행 | 전체 통과 주장 없음 |

Fresh 결과와 당시 PR 기록을 같은 수준의 증거로 취급하지 않습니다. 상세 내용은 각 원본 저장소의 `docs/portfolio/VERIFICATION.md`에 있습니다.
