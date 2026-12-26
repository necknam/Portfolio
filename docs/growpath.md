# GrowPath에서 맡은 개발과 모델 평가

[포트폴리오 홈](../README.md)

SK네트웍스 Family AI 캠프 팀 프로젝트 · 2026.09.28–11.20

GrowPath는 직원의 업무 목표를 스킬과 학습 일정으로 연결하고, 직원과 부서장이 진행 상황과 피드백을 확인하는 서비스입니다.

## 입력을 검토하는 동안 다음 문항 준비

사용자가 진단 화면으로 이동한 뒤 문항 생성을 시작하면 화면에서 생성이 끝날 때까지 기다려야 합니다. 그래서 React에서 선택 스킬을 확정하고 입력을 검토하는 단계에 FastAPI 생성 요청을 연결했습니다. 다음 화면에 필요한 문항은 백그라운드에서 준비하고, 진단이 끝난 뒤에는 로드맵과 코스별 자료를 백그라운드에서 준비하도록 했습니다. [학습 흐름과 서버·화면 변경 PR #61](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/61)

입력 범위가 바뀌면 이전 요청이 늦게 돌아올 수 있어 요청 상태를 나누고, 현재 화면에 해당하는 결과만 적용했습니다. 코스별 자료 추천도 따로 관리해 한 코스를 다시 만들 때 다른 코스의 선택이 지워지지 않도록 했습니다.

## 코스별 자료 선택과 학습 일정

코스를 고르는 동작과 자료를 새로 추천받는 동작을 나눴습니다. 코스만 바꾸면 기존 추천 ID와 선택이 남고, 재생성에 성공하면 해당 코스의 자료만 교체합니다. 여러 스킬에 같은 강좌가 들어갈 때는 강좌를 합쳐 표시하고 주차를 조정했습니다. 도서는 스킬 순서에 맞춰 따로 배치했습니다. [추천 자료 상태 PR #61](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/61) · [학습 일정 PR #89](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/89)

Free 코스에서는 비용이 확인된 무료 강좌를 먼저 후보로 걸렀습니다. 자료를 추천받은 뒤 가격이 바뀔 수 있어 확정이나 수정안 적용 직전에 DB의 최신 가격도 다시 확인했습니다. [무료 강좌 선정과 가격 검증 PR #46](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/46)

## LangGraph 기반 진단·로드맵 에이전트 개발

팀의 역할 분담에서 진단·로드맵 에이전트를 맡았습니다. 진단 뒤에 사용하는 프로필, 확정 스킬, 설문과 퀴즈 결과에 중복 입력이 있었습니다. 모델에 넘기는 내용을 스킬 순서에 맞게 정리하고, 오답과 미응답의 근거는 다음 로드맵 단계에서 쓸 수 있게 남겼습니다. 스킬 추천과 문항 생성의 잠금 범위도 나눴습니다. [GrowPath 역할 분담](https://github.com/SKN-Project/Project_final#%EC%97%AD%ED%95%A0-%EB%B6%84%EB%8B%B4) · [에이전트 변경 PR #70](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/70)

로드맵 역할의 모델 호출에는 입력 11,000토큰과 출력 7,000토큰 상한을 지정했습니다. 비교용 기획서로 스킬 수와 코스 등을 바꿔 입력 범위와 필수 자료 ID 보존을 검사했습니다. 검증은 모의 입력 구성과 코드 동작을 대상으로 했습니다. [입력 구성과 검증 조건 PR #70](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/70)

## 로컬 LLM의 응답 형식 맞추기

Qwen이 설문을 문자열 배열로 반환하거나 질문 키를 `q`, `question`, `text`로 다르게 보낼 때가 있었습니다. 문자열 설문을 문항 객체로 바꾸고 질문 키를 통일했습니다. RunPod에서 Ollama가 응답을 `answer` 같은 키로 감싸거나 JSON을 문자열에 넣어 반환하는 경우에는 래퍼를 풀고 필요한 JSON을 읽도록 했습니다. FastAPI 요청의 필수 필드와 타입은 별도의 Pydantic 스키마에서 검사합니다. [문항 정규화 PR #94](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/94) · [Ollama 응답 처리 PR #210](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/210) · [FastAPI 요청 스키마](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/blob/1e49b699a2f5feafcba7bb74d9cbf9c1705f0a10/backend/app/routers/preassessment.py#L101)

Crash 코스에서 모델이 지침 문구를 스킬 이름으로 복사한 사례가 있었습니다. 입력과 출력의 스킬명·개수·순서를 검사하고, 계약을 위반한 응답은 한 번만 교정 요청했습니다. 모의 응답 테스트에서는 추가 스킬, 누락과 중복, 문자열 대신 목록이 필요한 경우를 확인했습니다. [추천 출력 검사 PR #321](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/321)

## PostgreSQL과 pgvector 활용

팀의 DB·벡터 검색 초기 설계에 참여해 학습 자료, 사내 규정, 생활안내의 검색 범위를 나누고 키워드와 벡터를 함께 쓰는 검색 구조를 정리했습니다. [DB·학습 실험 저장소](https://github.com/necknam/growpath-qwen-workbench)

직원이 보완 요청 버튼을 다시 눌렀을 때 생성된 수정안이 있으면 바로 열고, 작성 중이면 진행 화면으로 이동하도록 React 화면을 수정했습니다. 서버에서는 같은 로드맵의 요청이 동시에 들어올 수 있어 PostgreSQL에서 프로젝트 행을 잠그고, 진행 중인 작업 조회와 새 작업 등록을 같은 트랜잭션에 묶었습니다. 충돌 시 서버는 HTTP `409`를 반환합니다. [수정안 PR #284](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/284)

후속 작업에서는 수정안 알림에 `revisionId`를 포함했습니다. 이미 다른 버전으로 넘어갔다면 최신 로드맵으로 이동합니다. 수정 시작 시 보낸 버전이 DB의 현재 값과 달라지면 서버에서 `409 REVISION_CHANGED`를 반환해 화면이 로드맵을 다시 불러오도록 했습니다. [수정안 알림과 버전 검사 PR #331](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/331)

## 사후 퀴즈와 결과 보고서

사후 퀴즈를 제출한 사용자가 보고서를 기다리는 동안 정답과 해설을 확인할 수 있게 정오표 화면을 연결했습니다. 보고서 생성이 끝나면 결과 화면으로 이동하고 알림을 표시합니다. 보고서 요청에 실패하면 이전에 입력한 응답과 자기평가를 다시 쓸 수 있게 상태를 보존했습니다. [정오표 PR #191](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/191) · [보고서 완료와 실패 처리 PR #235](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/235)

사후 점검 API의 점수 범위와 첨부 메타데이터를 저장 전에 검사하도록 했습니다. 워크스페이스 조회 때 사후 퀴즈의 준비가 반복 호출될 수 있는 경로도 좁혔습니다. 관련 단위 테스트에서 정상 입력과 잘못된 입력, 준비가 필요한 로드맵의 조건을 확인했습니다. [사후 점검 API PR #294](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/294)

## Qwen 27B LoRA 파인튜닝과 출력 평가

Qwen 27B LoRA 파인튜닝을 혼자 진행했습니다. 학습에 쓴 데이터와 별도 평가 입력을 나눴습니다. 부분 수정 요청에서는 바꿔야 할 항목을 반영했는지와 유지해야 할 기존 항목이 남았는지를 따로 확인했습니다. 학습 설정과 가중치 병합 및 GGUF 변환 기록을 정리했습니다. [Qwen 학습·비교 환경](https://github.com/necknam/growpath-qwen-workbench/tree/main/qwen_factory)

로드맵 생성 8건과 수정 2건을 같은 5점 척도로 평가했습니다. 논문을 참고한 기준에 따라 LLM이 채점했고, 사람 채점과는 비교하지 못했습니다. 같은 입력 10건의 종합 평균은 V18 3.86점, gpt-6-luna 4.44점이었습니다. V18의 기간·시수·시작 단계 제약 충족 점수는 3.30점, JSON 구조 계약 점수는 3.35점이었습니다. 부분 수정 2건에서 유지해야 할 경로가 바뀐 사례를 확인했습니다. [5개 평가 항목과 채점 결과](https://github.com/necknam/growpath-qwen-workbench/blob/main/docs/최신_평가_결과_보고서.md#v18-5차원-재평가)

처음에는 학습 전 모델(Base 27B)과도 비교했지만, Base 답변이 개정 전 입력으로 만들어진 것을 뒤늦게 확인해 그 비교를 뺐습니다. 두 모델이 같은 입력에 답한 10쌍을 다시 채점했을 때 차이는 작았고, 학습 효과로 해석하지 않았습니다. [비교 오류와 재채점 결과](https://github.com/necknam/growpath-qwen-workbench/blob/main/docs/최신_평가_결과_보고서.md#base-27b-비교-정정-2026-12-26)

V18만 대상으로 한 보완 평가 200건은 평균 4.32점이었고, 199건이 유효한 JSON이었습니다. 시작 단계 이전 중복 배정과 부분 수정 시 보존 경로 위반이 남았습니다. [200건의 평가 범위와 잔여 결함](https://github.com/necknam/growpath-qwen-workbench/blob/main/docs/최신_평가_결과_보고서.md#v18-단독-보완-평가-200건)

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

## 요구사항과 일정 정리

프로젝트 초반에는 요구사항 정의서와 WBS를 작성해 기능별 구현 조건, 담당자, 검토 일정을 정리했습니다. 수집 데이터 보고서에는 강좌와 규정 자료의 출처, 수집 시점과 저장 이력을 기록했습니다. [GrowPath 팀 저장소](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team) · [기능별 병합 PR과 이슈](contributions.md#growpath)
