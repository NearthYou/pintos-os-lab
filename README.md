# PintOS OS Lab

운영체제가 스레드와 사용자 프로세스, 가상 메모리를 어떻게 관리하는지 이해하기 위해 KAIST PintOS의 커널 기능을 C로 구현한 프로젝트입니다.

`C` `KAIST PintOS` `4인 팀 프로젝트`

[구현 흐름](docs/architecture.md) | [기여 기록](docs/contributions.md) | [재실행 결과](docs/verification.md)

![프로세스와 페이지 수명주기](docs/pintos-lifecycle.svg)

## 프로젝트를 시작한 이유

운영체제 수업에서 프로세스와 가상 메모리의 개념은 배웠지만, 실제 커널에서 한 기능의 수명이 어디서 시작해 어디서 끝나는지는 선명하지 않았습니다. `exec`와 `wait`를 따로 구현하면 왜 문제가 생기는지, 물리 메모리가 부족할 때 누구의 page table을 수정해야 하는지를 코드와 테스트로 확인하고 싶었습니다.

Threads, User Programs, Virtual Memory 순서로 기능을 구현하면서 scheduler에서 시작한 상태 관리가 프로세스와 page의 수명주기로 이어지는 과정을 배웠습니다.

## 프로젝트 개요

Phase 1에서는 Threads와 User Programs를, 팀이 바뀐 Phase 2에서는 Virtual Memory를 구현했습니다.

| 단계 | 공동 저장소 | 구현 범위 | 검증 |
|---|---|---|---|
| Threads와 User Programs | [`NearthYou/pintos_lab`](https://github.com/NearthYou/pintos_lab) | alarm, priority scheduling, fork, exec, wait, exit, syscall | Threads 27 / 27, User Programs 95 / 95 |
| Virtual Memory | [`whiskend/pintos_302_G1`](https://github.com/whiskend/pintos_302_G1) | SPT, frame, lazy loading, swap, eviction, stack, mmap | anonymous swap과 eviction PR 병합 |

Phase 1의 Threads와 User Programs 테스트 122개를 모두 통과했습니다.

Phase 1은 2026년 4월 24일부터 5월 6일까지 진행했습니다. 팀이 바뀐 Phase 2는 5월 8일에 별도 저장소에서 시작해 5월 22일까지 SPT, frame, lazy loading, swap, eviction과 cleanup을 순서대로 통합했습니다.

## 구현 내용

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

SPT, frame과 lazy loading은 `cad8798-cmd`와 페어 프로그래밍했습니다. Anonymous swap과 eviction은 이시원이 주도하고 팀 리뷰를 거쳐 통합했습니다.

## 문제 해결 과정

### exec와 wait를 하나의 프로세스 수명주기로 연결

`exec`가 load 실패를 놓치고 같은 자식을 두 번 `wait`할 수 있었습니다. load 완료와 exit 완료가 다름을 확인해 shared child state에 두 통지와 한 번 회수 규칙을 뒀습니다. Threads와 User Programs 테스트 122개를 모두 통과했습니다.

### eviction 대상을 실제 메모리 소유자로 확인

eviction 실행 thread와 victim frame owner가 달라 실행 thread page table을 수정하면 mapping을 지울 수 있었습니다.

owner page table로 unmap해 victim frame의 실제 소유 관계를 유지했습니다. mmap, copy, page fault는 팀과 함께 통합했습니다.

### swap slot 0을 실패로 오인한 문제

swap allocator가 slot 0을 반환했을 때 failure로 읽으면 첫 slot이 버려졌습니다. allocator 반환 경계에서 index 0과 failure sentinel을 구분해 첫 slot부터 정상적으로 사용하도록 수정했습니다.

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

## 검증 결과

| 단계 | 명령 | 결과 |
|---|---|---:|
| Threads | `make -C threads check` | 27 / 27 통과 |
| User Programs | `make -C userprog check` | 95 / 95 통과 |
| Virtual Memory | 팀 test와 PR review | anonymous swap, eviction과 cleanup 흐름 검증 |

실행 명령과 환경은 [검증 문서](docs/verification.md)에 정리했습니다.

## 팀 결과와 개인 기여

| 단계 | 범위 | 역할 |
|---|---|---|
| Phase 1 | exec와 wait의 load, exit 수명주기 | 개인 주도 PR, 팀 리뷰와 병합 |
| Phase 1 | argument regression과 user process cleanup | 개인 구현 후 팀 통합 |
| Phase 2 | SPT, frame, lazy loading | 페어 프로그래밍 |
| Phase 2 | anonymous swap과 eviction | 개인 주도 PR, 팀 리뷰와 통합 |
| Phase 2 | SPT copy와 cleanup | 팀 통합과 후속 수정 |

세부 구현 범위와 PR은 [기여 기록](docs/contributions.md)에 정리했습니다.

## 문서 구성

```text
.
├── README.md                 # 프로젝트 전체 흐름
├── docs/architecture.md      # scheduler부터 page 수명주기까지의 구조
├── docs/contributions.md     # 개인, 페어, 팀 기여 구분
├── docs/verification.md      # 실행 명령과 검증 결과
└── docs/pintos-lifecycle.svg # 프로세스와 page 수명주기 그림
```
