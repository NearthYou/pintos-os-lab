# Pintos OS Lab - From Threads to Virtual Memory

> A two-phase KAIST Pintos project where I deepened my understanding of operating systems by implementing scheduler, user-process, and virtual-memory mechanisms in C.

운영체제와 컴퓨터 시스템을 깊이 이해하기 위해 C로 커널 기능을 직접 구현했습니다.

## At a glance

Threads → User Programs → Virtual Memory 순서로 스케줄링, 프로세스 생명주기, 가상 메모리의 핵심 경계를 구현했습니다.

| 단계 | 저장소 | 핵심 범위 | 검증 상태 |
| --- | --- | --- | --- |
| Phase 1 | [`NearthYou/pintos_lab`](https://github.com/NearthYou/pintos_lab) | alarm/priority scheduling, donation, fork/exec/wait/exit, syscall | Threads 27/27, User Programs 95/95 재실행 통과 |
| Phase 2 | [`whiskend/pintos_302_G1`](https://github.com/whiskend/pintos_302_G1) | SPT, frame, lazy loading, swap, eviction, stack, mmap | VM 42/47 재실행 통과, 전체 `vm check` 120/141 통과 |

첫 팀에서 Threads와 User Programs를 진행한 뒤 팀이 바뀌면서 두 번째 저장소가 별도로 초기화되었습니다. Git ancestry는 연결되지 않지만 학습 진도는 같은 과정의 Virtual Memory 단계로 이어졌습니다.

실제 일정과 팀 변경을 [타임라인](docs/timeline.md)에 기록했습니다.

![프로세스와 페이지 수명주기](docs/pintos-lifecycle.svg)

## Phase 1 - Threads & User Programs

- timer interrupt 기반 sleep/wakeup과 priority scheduling
- lock holder chain을 따라가는 priority donation
- fork/exec load 동기화, 한 번만 가능한 wait, exit notification
- user pointer 검증, syscall dispatch, file descriptor와 executable lifecycle

## Phase 2 - Virtual Memory

- supplemental page table과 frame table
- uninit page와 lazy segment loading
- bitmap/disk 기반 anonymous swap
- victim frame eviction과 owner page table 처리
- stack growth, mmap/munmap, SPT copy와 resource cleanup

SPT, frame, lazy loading은 `cad8798-cmd`와 페어프로그래밍했습니다. Anonymous swap과 eviction은 NearthYou가 PR을 주도하고 팀 리뷰와 통합을 거쳤습니다. VM 전체를 단독 구현으로 표현하지 않습니다.

## 구현 과정에서 바로잡은 두 경계

### exec와 wait를 프로세스 수명주기로 연결

`exec`가 새 프로그램을 적재하는 순간과 부모가 `wait`로 종료 상태를 읽는 순간을 별개 syscall로만 처리하면, 적재 실패를 부모가 알기 전에 실행이 이어지거나 종료 정보를 두 번 읽을 수 있습니다. 자식 생성, 적재 완료 통지, 한 번만 가능한 wait, 종료 상태 전달과 자원 회수를 하나의 수명주기로 연결했습니다.

현재 보존 저장소에서 Threads 27개와 User Programs 95개, 총 122개 테스트를 다시 실행해 통과했습니다.

### eviction은 현재 thread가 아니라 frame의 실제 소유자를 기준으로 처리

물리 메모리가 부족해 victim frame을 고를 때 현재 실행 중인 thread의 page table을 사용하면, 다른 프로세스가 소유한 frame의 매핑을 잘못 해제할 수 있습니다. frame에 연결된 실제 page와 소유자의 page table을 기준으로 매핑을 해제하도록 수정했습니다.

Swap에서는 bitmap이 반환한 slot 0을 실패로 오인하지 않도록 정상 인덱스 0과 할당 실패 값을 구분했습니다. 2026년 8월 1일 팀 저장소의 `2f84f63`에서 VM suite를 다시 실행해 47개 중 42개를 통과했습니다. 같은 VM 커널로 실행되는 전체 `make -C vm check`는 141개 중 120개를 통과했습니다. 실패한 테스트와 재현 명령은 [검증 문서](docs/verification.md)에 구분해 남겼습니다.

## Architecture journey

스케줄러와 프로세스 경계가 가상 메모리 page lifecycle로 어떻게 이어지는지는 [아키텍처 문서](docs/architecture.md)에 정리했습니다.

## My contribution boundary

- Phase 1: 병합된 `exec`/`wait` lifecycle, argument regression, kernel/user cleanup 근거
- Phase 2 페어 구현: `cad8798-cmd`와 SPT, frame, lazy loading
- Phase 2 PR 주도: anonymous swap, eviction, cleanup follow-up

자세한 PR과 commit 연결은 [기여 지도](docs/contributions.md)를 확인하세요.

## Evidence map

- [진행 타임라인](docs/timeline.md)
- [운영체제 구조와 invariant](docs/architecture.md)
- [개인, 페어, 팀 기여 지도](docs/contributions.md)
- [재실행 결과와 당시 PR 기록](docs/verification.md)

## License boundary

이 저장소에는 KAIST Pintos 소스, 테스트, 바이너리, 강의 문서를 복제하지 않습니다. 구현 코드는 원래 팀 저장소에서 확인하며 라이선스 경계는 [LICENSE-NOTICE.md](LICENSE-NOTICE.md)를 따릅니다.
