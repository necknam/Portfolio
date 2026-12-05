# GrowPath에서 맡은 개발과 모델 평가

[포트폴리오 홈](../README.md)

SK네트웍스 Family AI 캠프 팀 프로젝트 · 2026.09.28–11.20

GrowPath는 직원의 업무 목표를 스킬과 학습 일정으로 연결하고, 직원과 부서장이 진행 상황과 피드백을 확인하는 서비스입니다.

## 모델이 반환한 자료와 과제 확인

직원이 스킬별로 강좌와 도서를 고르면 Ollama가 해당 자료로 수행할 과제를 제안합니다. JSON으로 읽히는 응답에도 선택 목록에 없는 자료 ID가 들어올 수 있고, 어떤 스킬은 과제가 빠지기도 했습니다. 모두 재생성하면 이미 확인한 과제까지 다시 받아야 했습니다.

첫 응답의 자료 참조와 요약이 검증을 통과했을 때, 빠진 과제는 아래 흐름으로 처리했습니다.

```mermaid
flowchart TD
    A{과제가 빠진 스킬이 있는가} -->|없음| B[검증한 결과 사용]
    A -->|있음| C[해당 스킬 과제만 한 번 재요청]
    C --> D{누락 과제를 모두 확보했는가}
    D -->|예| E[기존 과제와 결합]
    D -->|아니요| F[422 오류와 누락 스킬 반환]
```

- **자료 참조** — 객체로 반환된 자료 참조에서도 ID를 읽고, 해당 스킬에서 직원이 고른 자료 목록과 대조했습니다. [서버 구현](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/blob/1e49b699a2f5feafcba7bb74d9cbf9c1705f0a10/backend/app/services/activity_selection.py#L143)
- **누락된 과제** — 과제 검증을 통과한 스킬은 보존하고, 누락된 스킬만 다시 요청할 수 있게 했습니다. 테스트에서는 두 번째 요청의 스킬 범위와 먼저 받은 과제·요약이 유지되는지를 확인했습니다. [회귀 테스트](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/blob/1e49b699a2f5feafcba7bb74d9cbf9c1705f0a10/backend/tests/test_activity_coverage.py#L64)

변경 사항은 팀 저장소의 `main`에 병합됐고 관련 백엔드 테스트 64개가 통과했습니다. 검증 범위는 자료 참조 검사와 재요청 등 코드의 동작입니다. [구현 PR #265](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/265)

## 피드백 수정안의 중복 생성 처리

직원이 보완 요청 버튼을 다시 눌렀을 때 생성된 수정안이 있으면 바로 열고, 작성 중이면 진행 화면으로 이동하도록 React 화면을 수정했습니다. 서버에서는 같은 로드맵의 요청이 동시에 들어올 수 있어 PostgreSQL에서 프로젝트 행을 잠그고, 진행 중인 작업 조회와 새 작업 등록을 같은 트랜잭션에 묶었습니다. 충돌 시 서버는 HTTP `409`를 반환합니다. [구현 PR #284](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/284)

## 팀원들과 진행한 Qwen LoRA 실험

팀원들과 Qwen LoRA 학습과 출력 평가에 참여했습니다. 평가 입력과 생성 결과가 같은 사례인지 대조하고, 모델이 일정이나 자료 선택 같은 제약을 따르는지와 부분 수정 시 기존 항목을 보존하는지를 살폈습니다. 실험 설정과 출력 비교 기록은 별도 저장소에 있습니다. [Qwen Workbench](https://github.com/necknam/growpath-qwen-workbench)

프로젝트 초반에는 요구사항 정의서와 WBS를 작성해 기능별 구현 조건, 담당자, 검토 일정을 정리했습니다. [GrowPath 팀 저장소](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team)
