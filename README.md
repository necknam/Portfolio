# 오호민 | AI 연구·개발 포트폴리오

단국대학교에서 수학을 전공하고 아주대학교 인공지능학과에서 석사 학위를 받았습니다. 석사 과정에서는 강화학습으로 무선 센서의 전송 정책을 연구했습니다. 팀 프로젝트 GrowPath에서는 LLM이 만든 학습 계획을 검증하는 백엔드 기능을 구현했습니다.

| 주요 작업 | 직접 맡은 일 | 확인할 자료 |
| --- | --- | --- |
| **무선 센서 네트워크 연구** | Decision Transformer로 전송을 맡을 노드를 고르고, MATLAB에서 DQN·LEACH-RLC와 비교했습니다. | [연구 기록](docs/wsn-research.md) · [결과 CSV와 차트](https://github.com/necknam/wsn-rl-benchmark) |
| **GrowPath** | FastAPI에서 모델이 반환한 자료 ID를 검증하고, 빠진 과제만 다시 요청하도록 구현했습니다. | [프로젝트 기여 기록](docs/growpath.md) · [구현 PR #265](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team/pull/265) |

## 석사 연구 · 무선 센서의 전송 부담 분산

데이터를 모아 기지국에 보내는 역할이 일부 센서에 몰리면 그 센서부터 방전됩니다. 노드의 위치와 잔여 에너지를 상태에 넣고, 평균 에너지 소비와 노드 간 편차를 줄이도록 보상을 설계했습니다. 라운드마다 살아 있는 센서 수와 거리 정보를 고려해 전송을 맡을 노드 수도 조정했습니다.

센서 1,000개를 배치한 한 조건에서 첫 방전은 LEACH-RLC의 940라운드에서 제안 정책의 2,277라운드로 늦어졌습니다. 같은 조건의 평균 노드 수명은 DQN과 비슷했습니다. 관련 연구를 ICAIIC 2026에 제1저자로 발표해 우수논문상을 받았습니다. [아주대학교 학위논문](https://dcoll.ajou.ac.kr/dcollection/srch/srchDetail/000000035524) · [ICAIIC 논문](https://doi.org/10.1109/ICAIIC68212.2026.11454374)

## GrowPath · 사내 역량 진단과 학습 로드맵

SK네트웍스 Family AI 캠프에서 진행한 팀 프로젝트입니다. 직원이 고른 자료를 바탕으로 학습 과제를 제안합니다. Ollama가 반환한 JSON에 사용자가 고르지 않은 자료가 들어가거나 과제가 빠지는 경우가 있어, 자료 참조를 검사하고 누락된 스킬의 과제를 다시 요청하는 흐름을 구현했습니다.

부서장 피드백을 반영하는 단계에서는 React 화면에서 기존 수정안과 생성 중인 작업을 이어서 열도록 했습니다. 서버에서는 PostgreSQL 트랜잭션 안에서 진행 중인 작업 확인과 새 작업 등록을 처리했습니다. Qwen LoRA 학습과 출력 비교에도 팀원들과 참여했습니다. [팀 저장소](https://github.com/20260528-skn-family-ai-33/SKN33-Final-2Team) · [Qwen 실험 저장소](https://github.com/necknam/growpath-qwen-workbench)

## 사용한 기술

| 영역 | 기술과 활용 |
| --- | --- |
| 강화학습·시퀀스 모델링 | MATLAB, Decision Transformer, DQN으로 정책 구현과 실험 비교 |
| LLM | Ollama 응답 검증, Qwen LoRA 학습과 출력 평가, LangGraph 기반 팀 워크플로 점검 |
| 서비스 개발 | Python·FastAPI로 생성 요청과 응답 처리, PostgreSQL·SQL로 생성 작업 상태 관리, React·TypeScript로 진행 상태 표시 |

## 포트폴리오 자료

- [발표용 포트폴리오와 논문 자료](https://github.com/SKN-Project/Portfolio)
- [SKN AI 캠프 실습·팀 프로젝트](https://github.com/orgs/SKN-Project/repositories)
