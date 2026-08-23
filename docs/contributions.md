# 기여 기록

아래 표는 원본 공동 저장소의 PR과 commit을 기준으로 개인 주도, 페어 프로그래밍, 팀 통합을 구분합니다. GitHub에서 병합되지 않은 PR은 최종 구현 근거로 사용하지 않습니다.

| Phase | 범위 | 역할 | 근거 | 경계 |
| --- | --- | --- | --- | --- |
| 1 | exec와 wait의 load, exit lifecycle | 개인 주도, 팀 리뷰 | [PR 166](https://github.com/NearthYou/pintos_lab/pull/166) | 최종 `main` 포함 |
| 1 | argument regression | 개인 commit, 팀 통합 | [commit d977178](https://github.com/NearthYou/pintos_lab/commit/d977178) | 최종 `main` 포함 |
| 1 | USERPROG cleanup | 개인 주도, 팀 리뷰 | [PR 171](https://github.com/NearthYou/pintos_lab/pull/171) | 최종 `main` 포함 |
| 1 | alarm과 priority scheduling 실험 | branch 실험 | [PR 42](https://github.com/NearthYou/pintos_lab/pull/42) | 종료됐지만 병합되지 않음 |
| 2 | SPT, frame, lazy loading | 페어 프로그래밍과 팀 구현 | [PR 85](https://github.com/whiskend/pintos_302_G1/pull/85), [PR 88](https://github.com/whiskend/pintos_302_G1/pull/88) | 개인 단독 구현 아님 |
| 2 | user process regression | 개인 주도, 팀 리뷰 | [PR 90](https://github.com/whiskend/pintos_302_G1/pull/90) | VM 기초 구현과 별도 수정 |
| 2 | anonymous swap | 개인 주도, 팀 리뷰 | [PR 92](https://github.com/whiskend/pintos_302_G1/pull/92) | 전체 VM 단독 소유 아님 |
| 2 | frame eviction | 개인 주도, 팀 리뷰 | [PR 96](https://github.com/whiskend/pintos_302_G1/pull/96) | page fault와 mmap은 팀 통합 |
| 2 | SPT copy와 cleanup | 팀 통합과 개인 후속 수정 | [PR 99](https://github.com/whiskend/pintos_302_G1/pull/99), [PR 102](https://github.com/whiskend/pintos_302_G1/pull/102) | 선행 구현과 후속 수정 구분 |

커밋 수는 구현 범위를 찾는 단서일 뿐 기여량을 점수로 환산하는 근거가 아닙니다.
