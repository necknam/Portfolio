# 오호민 | AI 연구·개발

단국대학교에서 수학을 전공하고 아주대학교 인공지능학과에서 석사 학위를 받았습니다. 무선 센서의 전송 정책을 연구했고, 팀 프로젝트에서는 LLM 에이전트의 입력과 출력이 검색, API, 화면, 배포에 연결되는 과정을 다뤘습니다. 요즘은 에이전트와 모델이 정말 나아졌는지 작은 실험으로 비교하고 있습니다.

[포트폴리오 PDF](오호민_포트폴리오.pdf) · [이력서](오호민_이력서.pdf) · [자기소개서](오호민_자기소개서.pdf) · [학위논문 PDF](논문.pdf)

## 주요 연구와 프로젝트

| 작업 | 맡은 일 | 확인할 자료 |
| --- | --- | --- |
| **GrowPath** | 진단 문항 사전 생성, LangGraph 기반 진단·로드맵 에이전트, Ollama 응답 정규화, 코스별 자료 선택과 수정안 처리 등을 개발했습니다. PostgreSQL·pgvector 초기 설계와 Qwen LoRA 학습·평가는 혼자 맡았습니다. | [프로젝트 기여](docs/growpath.md) · [Qwen V18 재평가](docs/growpath.md#qwen-27b-lora-파인튜닝과-출력-평가) · [팀 저장소](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team) |
| **Agent Hub** | 개인 프로젝트입니다. Claude Code, Codex, Antigravity를 한 화면에서 쓰고, 한도에 걸리면 다른 에이전트가 이어받게 했습니다. 설계와 규칙, 검수를 맡고 구현은 에이전트에게 맡겼습니다. 세 에이전트의 교차 검토와 수정을 10회차까지 했고, 전체 테스트는 2,550개를 통과했습니다(2026.12.29). | [설계와 실패 사례](docs/agent-hub.md) |
| **무선 센서 네트워크 석사 연구** | Decision Transformer로 전송 노드를 고르는 정책을 설계하고, MATLAB에서 DQN·LEACH-RLC와 12개 조건을 비교했습니다. ICAIIC 2026에 제1저자로 발표해 우수논문상을 받았습니다. | [연구 기록](docs/wsn-research.md) · [비교 데이터와 차트](https://github.com/necknam/wsn-rl-benchmark) · [학회 논문](https://doi.org/10.1109/ICAIIC68212.2026.11454374) |
| **뇌과학 논문 근거 에이전트** | 개인 프로젝트입니다. 논문 200편에서 근거 문장을 찾아 답하는 에이전트를 만들고, 질문 30개와 새 질문 50개로 두 번 비교했습니다. 논문 검색은 효과가 있었습니다. 멀티에이전트는 내용을 잃던 두 곳을 고친 뒤에도 단일 에이전트보다 낫다는 근거가 없었고, 비용은 2.2배였습니다. 채점은 AI로만 했고 사람 채점과 비교하지는 못했습니다. 비용 한도와 고칠 곳은 제가 정했고, 설계와 코드 초안은 Claude가 작성했습니다. | [결과와 한계](https://github.com/necknam/neuro-evidence-agent) |
| **ai-lab** | 질문 하나에 답하는 작은 AI 실험 7개입니다. 버그 고치는 에이전트는 테스트 결과를 읽게 하자 고친 비율이 60.0%에서 78.7%로 올랐습니다. 도구 설명(MCP), 논문 검색, 따릉이 수요 예측, 재배치 트럭 경로(OR-Tools), 작은 모델 학습(LoRA), 예측 모델 매일 운영(Airflow)도 비교했습니다. 비교 방법은 결과를 보기 전에 정했고, 결과를 해석해 쓸 방법을 정했습니다. 코드는 Claude가 작성했습니다. | [실험과 한계](https://github.com/necknam/ai-lab) |
| **Paper Scholar** | arXiv 검색·저장과 PDF 다운로드를 구현하고 검색과 저장에 구조화 로그를 추가했습니다. 웹 서비스로 확장한 뒤에는 AWS·Docker 배포 자동화, Docker 빌드 캐시, RunPod의 Ollama 연결을 맡았습니다. | [검색에서 배포까지](docs/paper-scholar.md) · [3차 팀 저장소](https://github.com/SKN33-3rdProject-Team2/AcademicPaper_RAG_Chatbot) · [4차 팀 저장소](https://github.com/SKN33-4thProject-Team2/Paper_Scholar) |

## 데이터 프로젝트와 실습

| 프로젝트 | 맡은 역할 | 근거 |
| --- | --- | --- |
| **1차 서울 버스 노선·정류장 시각화** | 서비스 전체 구조 구상 및 ERD 구성<br>Streamlit 화면 구조 설계<br>앱 실행 진입점과 의존성 정리 | [팀 역할](https://github.com/SKN-Project/Project_1)<br>[의존성 PR #17](https://github.com/Team6-Project-1/Project_Team6/pull/17)<br>[실행 진입점 PR #21](https://github.com/Team6-Project-1/Project_Team6/pull/21) |
| **2차 Gym Churn Insight** | 회원 이탈 데이터 EDA 노트북 작성<br>전처리 절차 문서화<br>Streamlit 이탈 분석 대시보드 확장 | [EDA PR #2](https://github.com/P-2nd/Project-2nd/pull/2)<br>[전처리 문서 PR #5](https://github.com/P-2nd/Project-2nd/pull/5)<br>[대시보드 PR #6](https://github.com/P-2nd/Project-2nd/pull/6) |

- [프로젝트별 병합 PR과 이슈 인덱스](docs/contributions.md) · [SKN 캠프 프로젝트와 실습 안내](https://github.com/SKN-Project/Portfolio)
