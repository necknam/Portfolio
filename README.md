# 오호민 | AI 연구·개발 포트폴리오

단국대학교에서 수학을 전공하고 아주대학교 인공지능학과에서 석사 학위를 받았습니다. 석사 과정에서는 강화학습으로 무선 센서의 전송 정책을 연구했습니다. 팀 프로젝트 GrowPath에서는 역량 진단과 로드맵 에이전트를 개발하고, 모델 생성 작업을 사용자 화면과 연결했습니다.

| 주요 작업 | 직접 맡은 일 | 확인할 자료 |
| --- | --- | --- |
| **무선 센서 네트워크 연구** | Decision Transformer로 전송을 맡을 노드를 고르고, MATLAB에서 DQN·LEACH-RLC와 비교했습니다. | [연구 기록](docs/wsn-research.md) · [결과 CSV와 차트](https://github.com/necknam/wsn-rl-benchmark) |
| **GrowPath** | 진단 문항 사전 생성, LangGraph 기반 진단·로드맵 에이전트 개발, PostgreSQL 작업 상태 관리와 Qwen LoRA 학습·평가에 참여했습니다. | [프로젝트 기여 기록](docs/growpath.md) · [학습 흐름 PR #61](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/61) |

## 석사 연구 · 무선 센서의 전송 부담 분산

데이터를 모아 기지국에 보내는 역할이 일부 센서에 몰리면 그 센서부터 방전됩니다. 노드의 위치와 잔여 에너지를 상태에 넣고, 평균 에너지 소비와 노드 간 편차를 줄이도록 보상을 설계했습니다. 라운드마다 살아 있는 센서 수와 거리 정보를 고려해 전송을 맡을 노드 수도 조정했습니다.

센서 1,000개를 배치한 한 조건에서 첫 방전은 LEACH-RLC의 940라운드에서 제안 정책의 2,277라운드로 늦어졌습니다. 같은 조건의 평균 노드 수명은 DQN과 비슷했습니다. 관련 연구를 ICAIIC 2026에 제1저자로 발표해 우수논문상을 받았습니다. [아주대학교 학위논문](https://dcoll.ajou.ac.kr/dcollection/srch/srchDetail/000000035524) · [ICAIIC 논문](https://doi.org/10.1109/ICAIIC68212.2026.11454374)

## GrowPath · 사내 역량 진단과 학습 로드맵

SK네트웍스 Family AI 캠프에서 직원의 목표와 스킬을 바탕으로 학습 계획을 만드는 서비스를 개발했습니다.

- **화면에서 기다리는 구간 줄이기** — 직원이 입력을 검토하는 사이 FastAPI가 선택된 스킬의 진단 문항을 생성하도록 연결했습니다. 진단 뒤에는 로드맵과 자료도 백그라운드에서 준비했습니다. [학습 흐름 PR #61](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/61)
- **에이전트 개발** — LangGraph 기반 진단·로드맵 에이전트에서 확정된 스킬과 진단 결과를 다음 단계에 넘기는 입력 구조를 다듬고, Ollama 출력의 자료 참조와 과제를 검증했습니다. [에이전트 변경 PR #70](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/70)
- **PostgreSQL** — 팀의 DB·벡터 검색 초기 설계에 참여했습니다. 수정안 생성에서는 프로젝트 행 잠금으로 진행 작업 조회와 새 작업 등록을 한 트랜잭션에 묶었습니다. [수정안 PR #284](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/284)
- **Qwen LoRA 파인튜닝** — 팀원들과 Qwen 27B를 학습하고, 평가 입력별로 요청한 변경과 기존 항목의 보존 여부를 살폈습니다. [Qwen 실험 저장소](https://github.com/necknam/growpath-qwen-workbench)

## 사용한 기술

| 영역 | 기술과 활용 |
| --- | --- |
| 강화학습·시퀀스 모델링 | MATLAB, Decision Transformer, DQN으로 정책 구현과 실험 비교 |
| LLM·에이전트 | LangGraph로 진단과 로드맵 생성, Ollama로 모델 호출, Qwen LoRA 학습과 출력 평가 |
| 서비스 개발 | Python·FastAPI로 백그라운드 생성, React·TypeScript로 화면 상태 관리, PostgreSQL·pgvector로 작업 관리와 자료 검색 |

## 포트폴리오 자료

- [발표용 포트폴리오와 논문 자료](https://github.com/SKN-Project/Portfolio)
- [SKN AI 캠프 실습·팀 프로젝트](https://github.com/orgs/SKN-Project/repositories)
