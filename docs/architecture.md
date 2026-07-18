# Architecture journey

## Phase 1 — scheduling and process lifecycle

```mermaid
flowchart LR
    T["timer interrupt"] --> R["ready/sleep queues"]
    R --> S["priority scheduler"]
    S --> D["donation through locks"]
    U["user process"] --> SC["syscall boundary"]
    SC --> P["fork / exec / wait / exit"]
    P --> F["descriptor and executable lifecycle"]
```

## Phase 2 — page lifecycle

```mermaid
flowchart LR
    VA["virtual address"] --> SPT["supplemental page table"]
    SPT --> U["uninit / lazy page"]
    U --> C["claim page"]
    C --> F["frame table"]
    F --> E["eviction"]
    E --> A["anonymous swap"]
    E --> M["file-backed mmap"]
    A --> C
    M --> C
```

## Invariants considered

- ready queue와 synchronization waiter는 유효 우선순위를 기준으로 선택합니다.
- 부모는 한 자식에 대해 한 번만 wait하며 load 완료와 exit 완료를 구분합니다.
- SPT는 page-aligned virtual address당 하나의 page를 유지합니다.
- resident page와 frame은 서로의 소유 관계를 일관되게 갱신합니다.
- swap-in이나 page destroy 뒤에는 사용한 swap slot을 반환합니다.
- process exit과 munmap에서 aux, file, page, frame을 중복 해제하지 않습니다.
