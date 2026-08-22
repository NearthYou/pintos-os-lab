# 구조와 수명주기

두 팀에서 진행한 구현은 같은 PintOS 과정의 연속된 단계입니다. Git ancestry는 나뉘어 있지만 scheduler에서 시작한 상태 관리가 process와 page의 수명주기로 이어집니다.

## Phase 1: 스케줄링과 프로세스

```mermaid
flowchart LR
    T[timer interrupt] --> R[ready queue와 sleep queue]
    R --> S[priority scheduler]
    S --> D[lock을 따라가는 priority donation]
    U[user process] --> SC[syscall boundary]
    SC --> P[fork, exec, wait, exit]
    P --> F[file descriptor와 executable lifecycle]
```

timer와 scheduler를 구현한 뒤 user process의 생성, load, 대기, 종료와 자원 정리를 하나의 수명주기로 연결했습니다.

## Phase 2: 페이지 수명주기

```mermaid
flowchart LR
    VA[virtual address] --> SPT[supplemental page table]
    SPT --> U[uninit page와 lazy loading]
    U --> C[page claim]
    C --> F[frame table]
    F --> E[eviction]
    E --> A[anonymous swap]
    E --> M[file-backed mmap]
    A --> C
    M --> C
```

가상 주소의 page가 lazy loading을 거쳐 frame을 얻고, 메모리가 부족하면 swap이나 file-backed 경로로 이동하는 과정을 기준으로 코드를 읽었습니다.

## 유지해야 할 조건

- ready queue와 synchronization waiter는 유효 우선순위를 기준으로 선택합니다.
- 부모는 한 자식에 대해 한 번만 wait하며 load 완료와 exit 완료를 구분합니다.
- SPT는 page-aligned virtual address마다 하나의 page를 유지합니다.
- resident page와 frame은 서로의 소유 관계를 함께 갱신합니다.
- swap-in이나 page 제거 뒤에는 사용한 swap slot을 반환합니다.
- process exit과 munmap은 aux, file, page와 frame을 중복 해제하지 않습니다.
