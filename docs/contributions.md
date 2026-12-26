# 프로젝트별 기여와 근거

[포트폴리오 홈](../README.md)

병합 PR은 반영된 변경을, 이슈는 당시 정리한 문제와 요구사항을 확인할 때 읽을 수 있습니다. 팀 프로젝트의 역할은 각 팀 저장소에도 기록되어 있습니다.

## GrowPath

[상세 기여 기록](growpath.md) · [팀 역할](https://github.com/SKN-Project/Project_final)

| 작업 | 변경과 확인 범위 | 근거 |
| --- | --- | --- |
| 문항 사전 생성 | 선택 스킬로 문항을 먼저 준비하고, 입력이 바뀐 뒤 도착한 이전 결과의 반영을 제한했습니다. 코스별 추천 ID와 선택 상태도 회귀 검사했습니다. | [학습 흐름 이슈 #59](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/issues/59) · [학습 흐름 PR #61](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/61) |
| 에이전트 입력 정리 | 중복 프로필과 정책을 줄이고 확정 스킬의 순서, 오답 근거와 필수 자료 ID를 보존했습니다. | [에이전트 PR #70](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/70) |
| 로컬 LLM 응답 처리 | 문자열 설문과 질문 키를 정규화했습니다. Ollama가 감싼 JSON을 풀고, 추가·누락·중복 스킬이 있는 추천 응답을 검사했습니다. | [문항 PR #94](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/94) · [Ollama PR #210](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/210) · [추천 검증 PR #321](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/321) |
| 코스·일정과 자료 선택 | 자료 재생성은 해당 코스에만 적용하고, 공통 강좌는 학습 주차와 홈 화면에 함께 반영했습니다. Free 코스는 확정 직전 강좌 가격을 다시 검증합니다. | [무료 정책 PR #46](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/46) · [자료 선택 PR #61](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/61) · [일정 PR #89](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/89) |
| 과제 누락과 자료 참조 | 선택 자료와 자료 ID를 대조하고, 빠진 스킬의 과제만 다시 요청했습니다. 기존 요약과 과제 유지가 테스트에 포함됐습니다. | [과제 복구 PR #265](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/265) |
| 피드백·수정안과 버전 | 기존 수정안과 진행 화면을 연결했습니다. 서버에서는 중복 요청을 제한하고, 기준 버전이 달라지면 최신 계획을 다시 불러오도록 했습니다. | [수정안 흐름 PR #284](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/284) · [버전 검사 PR #331](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/331) |
| 사후 퀴즈와 보고서 | 정오답과 해설을 먼저 확인할 수 있게 했습니다. 보고서가 준비되면 결과로 이동하고, 요청에 실패했을 때 입력했던 답을 남겼습니다. | [정오표 PR #191](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/191) · [보고서 PR #235](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/235) |
| API 입력 검사 | 잘못된 작업 ID를 DB 접근 전에 검사하고, 사후 평가 점수와 첨부 메타데이터의 검증을 추가했습니다. | [ID 검사 PR #187](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/187) · [사후 점검 PR #294](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/294) |
| 베타 검토 | 수정안 알림과 버전, 단일 스킬 재제안 범위, 퀴즈 보기 잘림과 검토 확정 조건을 보완했습니다. | [수정안 이슈 #287](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/issues/287) · [검토·재제안 이슈 #288](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/issues/288) · [베타 수정 PR #331](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/331) |
| DB 설계와 학습·평가 | PostgreSQL·pgvector 초기 설계와 Qwen 학습·평가를 혼자 맡았습니다. 설계 문서는 팀원들과 함께 작성했습니다. V18과 gpt-6-luna의 같은 입력 10건 비교와 V18 단독 200건의 보완 평가에서 제약 충족과 구조 계약을 따로 봤습니다. | [팀 역할](https://github.com/SKN-Project/Project_final) · [평가 기록](growpath.md#qwen-27b-lora-파인튜닝과-출력-평가) |

구내식당 정보가 나오지 않는 문제와 추천 자료 목록의 정렬·페이지네이션 요구는 이슈로 기록했습니다. [식단표 이슈 #327](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/issues/327) · [추천 목록 이슈 #326](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/issues/326)

## Paper Scholar

[상세 기여 기록](paper-scholar.md)

| 단계 | 작업 | 근거 |
| --- | --- | --- |
| 논문 RAG | arXiv 검색·저장 서비스에 로그를 추가하고, LangGraph와 Chroma로 검색 흐름을 분리했습니다. 검색 도구의 입력은 Pydantic으로 정의했습니다. | [검색·로그 PR #15](https://github.com/SKN33-3rdProject-Team2/AcademicPaper_RAG_Chatbot/pull/15) · [챗봇·도구 PR #23](https://github.com/SKN33-3rdProject-Team2/AcademicPaper_RAG_Chatbot/pull/23) · [검색 도구 PR #24](https://github.com/SKN33-3rdProject-Team2/AcademicPaper_RAG_Chatbot/pull/24) |
| 웹 서비스 배포 | GitHub Actions에서 Docker Hub 이미지 빌드와 SSH 배포를 연결하고, 배포 이미지의 패키지 충돌과 PyTorch 설치 계층을 정리했습니다. | [배포 PR #9](https://github.com/SKN33-4thProject-Team2/Paper_Scholar/pull/9) · [패키지 충돌 PR #18](https://github.com/SKN33-4thProject-Team2/Paper_Scholar/pull/18) · [캐시 PR #40](https://github.com/SKN33-4thProject-Team2/Paper_Scholar/pull/40) · [Dockerfile PR #41](https://github.com/SKN33-4thProject-Team2/Paper_Scholar/pull/41) |
| 웹 API와 모델 연동 | Django의 모델 연결 설정을 정리하고 요약·번역에서 원격 RunPod의 Ollama를 쓰도록 했습니다. | [API 라우팅 PR #42](https://github.com/SKN33-4thProject-Team2/Paper_Scholar/pull/42) · [원격 모델 PR #58](https://github.com/SKN33-4thProject-Team2/Paper_Scholar/pull/58) |

## 이전 데이터 프로젝트

| 프로젝트 | 맡은 작업 | 근거 |
| --- | --- | --- |
| Gym Churn Insight | EDA 노트북과 결과 파일을 만들고 전처리 문서를 업데이트했습니다. Streamlit에서 이탈 분석을 볼 수 있는 화면을 확장했습니다. | [팀 저장소](https://github.com/SKN-Project/Project_2) · [EDA PR #2](https://github.com/P-2nd/Project-2nd/pull/2) · [전처리 문서 PR #5](https://github.com/P-2nd/Project-2nd/pull/5) · [대시보드 PR #6](https://github.com/P-2nd/Project-2nd/pull/6) |
| 서울 버스 노선·정류장 시각화 | 팀 README에 전체 구조 구상, ERD와 Streamlit 구조 설계가 역할로 기록되어 있습니다. 의존성 파일과 앱 실행 진입점을 정리했습니다. | [팀 저장소](https://github.com/SKN-Project/Project_1) · [의존성 PR #17](https://github.com/Team6-Project-1/Project_Team6/pull/17) · [진입점 PR #21](https://github.com/Team6-Project-1/Project_Team6/pull/21) |
