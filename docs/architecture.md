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

```mermaid
sequenceDiagram
    participant Parent as 부모 process
    participant ChildState as 공유 child 상태
    participant Child as 자식 process
    participant Loader as executable loader

    Parent->>ChildState: 생성하고 wait 대상 등록
    Parent->>Child: fork 또는 exec 요청
    Child->>Loader: executable load
    Loader-->>ChildState: load 성공 또는 실패 기록
    ChildState-->>Parent: load 완료 통지
    Parent->>ChildState: 한 번만 wait
    Child->>ChildState: exit status 기록
    ChildState-->>Parent: 종료 완료 통지
    Parent->>ChildState: 상태 회수와 참조 해제
```

이 그림은 두 공동 저장소에서 확인한 lifecycle을 개념 수준으로 연결한 것입니다. 이 portfolio 저장소에는 PintOS C source가 없으므로 실제 struct 이름을 새로 만들어 class 관계처럼 표시하지 않습니다.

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

```mermaid
flowchart TD
    Process[process] -->|소유| SPT[supplemental page table]
    SPT -->|virtual address로 조회| Page[page]
    Page <-->|resident mapping| Frame[frame]
    Frame -->|실제 소유자의 page table 갱신| OwnerMap[owner page table]
    Page -->|anonymous eviction| Swap[swap slot]
    Swap -->|swap-in 뒤 slot 반환| Page
    Page -->|file-backed eviction| File[file과 mmap]
    File -->|lazy load 또는 fault| Page
```

핵심은 eviction을 실행한 thread와 frame의 실제 소유자가 다를 수 있다는 점입니다. 그래서 `frame`, `page`와 owner page table의 연결을 함께 갱신해야 합니다.

## 유지해야 할 조건

- ready queue와 synchronization waiter는 유효 우선순위를 기준으로 선택합니다.
- 부모는 한 자식에 대해 한 번만 wait하며 load 완료와 exit 완료를 구분합니다.
- SPT는 page-aligned virtual address마다 하나의 page를 유지합니다.
- resident page와 frame은 서로의 소유 관계를 함께 갱신합니다.
- swap-in이나 page 제거 뒤에는 사용한 swap slot을 반환합니다.
- process exit과 munmap은 aux, file, page와 frame을 중복 해제하지 않습니다.
