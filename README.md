# Pintos OS Lab — From Threads to Virtual Memory

> A two-phase KAIST Pintos project where I deepened my understanding of operating systems by implementing scheduler, user-process, and virtual-memory mechanisms in C.

AI 활용 프로젝트가 아니라, 운영체제와 컴퓨터 시스템을 깊이 이해하기 위해 C로 커널 기능을 직접 구현한 과정입니다.

## At a glance

**Threads → User Programs → Virtual Memory** 순서로 스케줄링, 프로세스 생명주기, 가상 메모리의 핵심 경계를 구현했습니다.

| 단계 | 저장소 | 핵심 범위 | 검증 상태 |
| --- | --- | --- | --- |
| Phase 1 | [`NearthYou/pintos_lab`](https://github.com/NearthYou/pintos_lab) | alarm/priority scheduling, donation, fork/exec/wait/exit, syscall | Threads 27/27, User Programs 95/95 fresh 통과 |
| Phase 2 | [`whiskend/pintos_302_G1`](https://github.com/whiskend/pintos_302_G1) | SPT, frame, lazy loading, swap, eviction, stack, mmap | 이번 정리에서 full suite 미실행; PR별 역사적 근거만 사용 |

## Why two repositories?

첫 팀에서 Threads와 User Programs를 진행한 뒤 팀이 바뀌면서 두 번째 저장소가 별도로 초기화되었습니다. Git ancestry는 연결되지 않지만 학습 진도는 같은 과정의 Virtual Memory 단계로 이어졌습니다.

두 저장소를 강제로 하나의 Git 이력처럼 보이게 만들지 않고, 실제 일정과 팀 변경을 [타임라인](docs/timeline.md)에 기록했습니다.

## Phase 1 — Threads & User Programs

- timer interrupt 기반 sleep/wakeup과 priority scheduling
- lock holder chain을 따라가는 priority donation
- fork/exec load 동기화, 한 번만 가능한 wait, exit notification
- user pointer 검증, syscall dispatch, file descriptor와 executable lifecycle

NearthYou의 최종 `main` 근거는 [PR #166](https://github.com/NearthYou/pintos_lab/pull/166), [PR #171](https://github.com/NearthYou/pintos_lab/pull/171) 등입니다. scheduling PR #42는 병합되지 않은 탐색 작업으로 분리합니다.

## Phase 2 — Virtual Memory

- supplemental page table과 frame table
- uninit page와 lazy segment loading
- bitmap/disk 기반 anonymous swap
- victim frame eviction과 owner page table 처리
- stack growth, mmap/munmap, SPT copy와 resource cleanup

SPT·frame·lazy loading은 `cad8798-cmd`와 페어프로그래밍했습니다. Anonymous swap과 eviction은 NearthYou가 PR을 주도하고 팀 리뷰·통합을 거쳤습니다. VM 전체를 단독 구현으로 표현하지 않습니다.

## Architecture journey

스케줄러와 프로세스 경계가 가상 메모리 page lifecycle로 어떻게 이어지는지는 [아키텍처 문서](docs/architecture.md)에 정리했습니다.

## My contribution boundary

- Phase 1: 병합된 `exec`/`wait` lifecycle, argument regression, kernel/user cleanup 근거
- Phase 2 페어 구현: `cad8798-cmd`와 SPT·frame·lazy loading
- Phase 2 PR 주도: anonymous swap, eviction, cleanup follow-up
- 팀 통합 결과와 개인 근거를 같은 것으로 취급하지 않음

자세한 PR·commit 연결은 [기여 지도](docs/contributions.md)를 확인하세요.

## Evidence map

- [진행 타임라인](docs/timeline.md)
- [운영체제 구조와 invariant](docs/architecture.md)
- [개인·페어·팀 기여 지도](docs/contributions.md)
- [fresh·historical 검증 결과](docs/verification.md)

## Verification status

Phase 1은 2026-07-18에 Docker/QEMU 환경에서 전체 Threads와 User Programs 스위트를 다시 실행했습니다. Phase 2는 이번 정리에서 full suite를 다시 실행하지 않았으므로 당시 PR 결과와 현재 재현 명령을 구분합니다.

## License boundary

이 저장소에는 KAIST Pintos 소스·테스트·바이너리·강의 문서를 복제하지 않습니다. 구현 코드는 원래 팀 저장소에서 확인하며 라이선스 경계는 [LICENSE-NOTICE.md](LICENSE-NOTICE.md)를 따릅니다.
