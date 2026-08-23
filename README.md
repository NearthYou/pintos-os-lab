# PintOS OS Lab

운영체제가 스레드와 사용자 프로세스, 가상 메모리를 어떻게 관리하는지 이해하기 위해 KAIST PintOS의 커널 기능을 C로 구현한 프로젝트입니다.

`C` `KAIST PintOS` `4인 팀 프로젝트`

[구현 흐름](docs/architecture.md) | [기여 기록](docs/contributions.md) | [재실행 결과](docs/verification.md)

![프로세스와 페이지 수명주기](docs/pintos-lifecycle.svg)

## 프로젝트를 시작한 이유

운영체제 수업에서 프로세스와 가상 메모리의 개념은 배웠지만, 실제 커널에서 한 기능의 수명이 어디서 시작해 어디서 끝나는지는 선명하지 않았습니다. `exec`와 `wait`를 따로 구현하면 왜 문제가 생기는지, 물리 메모리가 부족할 때 누구의 page table을 수정해야 하는지를 코드와 테스트로 확인하고 싶었습니다.

Threads, User Programs, Virtual Memory 순서로 기능을 구현하면서 scheduler에서 시작한 상태 관리가 프로세스와 page의 수명주기로 이어지는 과정을 배웠습니다.

## 프로젝트 개요

과정 중 팀이 바뀌어 Phase 1과 Phase 2가 서로 다른 공동 저장소에서 진행됐습니다. 두 저장소의 Git history는 이어지지 않지만 같은 PintOS 과정의 연속된 단계입니다. 이 저장소는 두 단계의 구현, 검증과 개인 기여 범위를 연결해 정리한 개인 포트폴리오입니다.

| 단계 | 공동 저장소 | 구현 범위 | 재실행 결과 |
|---|---|---|---|
| Threads와 User Programs | [`NearthYou/pintos_lab`](https://github.com/NearthYou/pintos_lab) | alarm, priority scheduling, fork, exec, wait, exit, syscall | Threads 27 / 27, User Programs 95 / 95 |
| Virtual Memory | [`whiskend/pintos_302_G1`](https://github.com/whiskend/pintos_302_G1) | SPT, frame, lazy loading, swap, eviction, stack, mmap | VM 42 / 47, 전체 120 / 141 |

Phase 1의 122개 테스트는 모두 통과했습니다. Phase 2는 VM 테스트 5개가 남아 있어 전체 통과로 표시하지 않습니다. 실패 항목과 실행 환경은 [재실행 결과](docs/verification.md)에 그대로 남겼습니다.

Phase 1은 2026년 4월 24일부터 5월 6일까지 진행했습니다. 팀이 바뀐 Phase 2는 5월 8일에 별도 저장소에서 시작해 5월 22일까지 SPT, frame, lazy loading, swap, eviction과 cleanup을 순서대로 통합했습니다.

## 구현한 범위

### Threads와 User Programs

- timer interrupt를 이용한 sleep과 wakeup
- priority scheduling과 lock을 따라가는 priority donation
- fork와 exec의 load 동기화
- 한 번만 가능한 wait와 exit 상태 전달
- user pointer 검증과 syscall dispatch
- file descriptor와 실행 파일의 수명 관리

### Virtual Memory

- supplemental page table과 frame table
- uninit page와 lazy segment loading
- bitmap과 disk를 사용한 anonymous swap
- victim frame 선택과 eviction
- stack growth와 mmap, munmap
- fork를 위한 SPT 복사와 종료 시 자원 정리

SPT, frame과 lazy loading은 `cad8798-cmd`와 페어 프로그래밍했습니다. Anonymous swap과 eviction은 이시원이 PR을 주도하고 팀 리뷰와 통합을 거쳤습니다. Virtual Memory는 개인 단독 구현이 아닙니다.

## 문제 해결 과정

각 사례는 문제와 원인, 선택과 구현, 검증과 한계 순서로 정리했습니다.

### exec와 wait를 하나의 프로세스 수명주기로 연결

`exec`가 load 실패를 놓치고 같은 자식을 두 번 `wait`할 수 있었습니다. load 완료와 exit 완료가 다름을 확인해 shared child state에 두 통지와 한 번 회수 규칙을 뒀습니다. 2026-07-18 재실행에서는 122/122가 통과했고 병합된 PR 166에서 구현 범위를 확인했습니다. PR 42는 종료된 미병합 scheduling 실험이며, 이 저장소에는 PintOS source가 없습니다.

### eviction 대상을 실제 메모리 소유자로 확인

2026-08-01 VM 재실행에서는 42/47, 전체 120/141가 통과했습니다. eviction 실행 thread와 victim frame owner가 달라 실행 thread page table을 수정하면 mapping을 지울 수 있었습니다.

owner page table로 unmap했고 PR 96에서 개인 주도와 팀 리뷰, 통합 범위를 확인했습니다. mmap, copy, page fault는 팀 통합이며 이 저장소에는 PintOS source가 없습니다.

### swap slot 0을 실패로 오인한 문제

swap allocator가 slot 0을 반환했을 때 failure로 읽으면 첫 slot이 버려졌습니다. allocator 반환 경계에서 index 0과 failure sentinel을 구분했습니다. 2026-08-01 VM 재실행에서는 42/47, 전체 120/141가 통과했고, 병합된 PR 92에서 anonymous swap의 개인 주도와 팀 리뷰 범위를 확인했습니다. 이 저장소에는 PintOS source가 없습니다.

## 구조를 이해한 방식

```mermaid
flowchart LR
    A["timer interrupt"] --> B["ready와 sleep queue"]
    B --> C["priority scheduler"]
    C --> D["fork, exec, wait, exit"]
    D --> E["supplemental page table"]
    E --> F["lazy loading과 frame table"]
    F --> G["eviction"]
    G --> H["anonymous swap"]
    G --> I["file-backed mmap"]
```

각 단계에서 다음 조건이 깨지지 않도록 확인했습니다.

- 부모는 한 자식에 대해 한 번만 wait하고 load 완료와 exit 완료를 구분합니다.
- supplemental page table은 page-aligned virtual address마다 하나의 page를 가집니다.
- resident page와 frame은 서로의 소유 관계를 일관되게 갱신합니다.
- swap-in이나 page 제거가 끝나면 사용한 swap slot을 반환합니다.
- process exit과 munmap에서 file, page와 frame을 중복 해제하지 않습니다.

## 검증과 한계

| 단계 | 명령 | 결과 |
|---|---|---:|
| Threads | `make -C threads check` | 27 / 27 통과 |
| User Programs | `make -C userprog check` | 95 / 95 통과 |
| Virtual Memory | `make -C vm check` | VM 42 / 47 통과 |
| VM 커널 전체 suite | `make -C vm check` | 120 / 141 통과 |

Phase 2에서 남은 VM 실패는 `mmap-kernel`, `mmap-misalign`, `mmap-unmap`, `page-merge-mm`, `cow-simple`입니다. 전체 suite에서는 이 5개와 Threads 16개가 실패했습니다. Threads 16개는 모두 `thread_current()`의 동일한 assertion에서 종료됐으며 원인을 해결하지 못한 상태로 남겼습니다.

당시 PR에 기록된 개별 성공과 현재 전체 재실행 결과를 같은 근거처럼 합치지 않았습니다. 자세한 commit, 실행일과 환경은 [검증 문서](docs/verification.md)에서 확인할 수 있습니다.

## 팀 결과와 개인 기여

| 단계 | 범위 | 역할 |
|---|---|---|
| Phase 1 | exec와 wait의 load, exit 수명주기 | 개인 주도 PR, 팀 리뷰와 병합 |
| Phase 1 | argument regression과 user process cleanup | 개인 구현 후 팀 통합 |
| Phase 2 | SPT, frame, lazy loading | 페어 프로그래밍 |
| Phase 2 | anonymous swap과 eviction | 개인 주도 PR, 팀 리뷰와 통합 |
| Phase 2 | SPT copy와 cleanup | 팀 통합과 후속 수정 |

PR과 commit별 근거는 [기여 기록](docs/contributions.md)에 연결했습니다. 공동 구현을 개인 작업으로 넓혀 적지 않고, 병합되지 않은 실험 branch도 최종 구현과 구분했습니다.

## 이 저장소에서 볼 수 있는 것

```text
.
├── README.md                 # 프로젝트 전체 흐름
├── docs/architecture.md      # scheduler부터 page 수명주기까지의 구조
├── docs/contributions.md     # 개인, 페어, 팀 기여 구분
├── docs/verification.md      # 재실행 명령과 통과, 실패 결과
├── docs/pintos-lifecycle.svg # 프로세스와 page 수명주기 그림
└── LICENSE-NOTICE.md         # 원본 코드와 라이선스 경계
```

## 원본 코드와 라이선스

이 저장소에는 KAIST PintOS 소스, 테스트, 바이너리와 강의 자료를 복제하지 않았습니다. 구현 코드는 위의 두 공동 저장소에서 확인할 수 있으며, 적용되는 라이선스는 [LICENSE-NOTICE.md](LICENSE-NOTICE.md)에 정리했습니다.
