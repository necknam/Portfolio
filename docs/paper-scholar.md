# Paper Scholar에서 맡은 검색, 에이전트와 배포

[포트폴리오 홈](../README.md) · [PR과 이슈 인덱스](contributions.md#paper-scholar)

Paper Scholar는 arXiv 논문을 검색해 저장한 뒤, 본문을 읽고 요약·번역하거나 질문에 답하는 팀 프로젝트입니다. 3차 프로젝트에서는 **PM과 논문 검색 기능**, 4차 웹 서비스에서는 **PM과 배포·인프라**를 맡았습니다. [3차 역할 분담](https://github.com/SKN-Project/Project_3) · [4차 역할 분담](https://github.com/SKN-Project/Project_4)

## arXiv 검색과 저장을 에이전트에 연결

arXiv 검색, 논문 메타데이터 저장, PDF 다운로드 기능을 맡았습니다. 처음 검색 모듈은 터미널에 직접 결과를 찍는 형태였습니다. 검색 시작·성공·실패와 저장을 구분해 구조화 로그를 남기고, 검색 및 저장 흐름을 서비스에서 호출할 수 있도록 정리했습니다. [검색·저장 서비스와 로그 PR #15](https://github.com/SKN33-3rdProject-Team2/AcademicPaper_RAG_Chatbot/pull/15)

Deep Search에서 챗봇과 검색 도구를 분리하고, LangGraph로 대화의 상태를 전달했습니다. 논문 검색에는 Chroma 벡터 검색을 연결했습니다. 에이전트가 arXiv 검색을 호출할 때는 Pydantic으로 도구 입력의 구조를 정의하고, 검색과 저장의 결과를 다음 단계에서 읽을 수 있게 반환했습니다. [챗봇·도구 분리 PR #23](https://github.com/SKN33-3rdProject-Team2/AcademicPaper_RAG_Chatbot/pull/23) · [arXiv 검색 도구 PR #24](https://github.com/SKN33-3rdProject-Team2/AcademicPaper_RAG_Chatbot/pull/24)

번역 흐름도 보완했습니다. 초록만 번역되는 경우를 고치기 위해 입력 파서와 본문 청크 분할을 손봤습니다. 검색하지 않은 논문을 지정한 경우에는 먼저 검색·다운로드 단계로 갈 수 있도록 안내했습니다. [번역·저장 리팩터링 PR #17](https://github.com/SKN33-3rdProject-Team2/AcademicPaper_RAG_Chatbot/pull/17)

## Docker 이미지 빌드와 AWS 배포

웹 서비스에서는 GitHub Actions가 이미지를 빌드해 Docker Hub에 올리고, SSH로 배포 서버에서 새 이미지를 가져오도록 구성했습니다. Docker 빌드에서 일반 의존성과 충돌하던 패키지를 정리하고, 배포 이미지에서 필요한 Django 의존성과 설정을 맞췄습니다. [배포 흐름 PR #9](https://github.com/SKN33-4thProject-Team2/Paper_Scholar/pull/9) · [의존성 충돌 PR #18](https://github.com/SKN33-4thProject-Team2/Paper_Scholar/pull/18) · [배포 워크플로 PR #25](https://github.com/SKN33-4thProject-Team2/Paper_Scholar/pull/25)

일반 의존성이 바뀌어도 CPU용 PyTorch 설치 계층을 재사용할 수 있도록 Dockerfile의 설치 순서를 바꿨습니다. 빌드와 배포에 쓰는 파일의 범위도 정리했습니다. [증분 빌드 PR #40](https://github.com/SKN33-4thProject-Team2/Paper_Scholar/pull/40) · [PyTorch 캐시 PR #41](https://github.com/SKN33-4thProject-Team2/Paper_Scholar/pull/41)

## 요약·번역 API에서 원격 모델 사용

Django에서 RunPod의 Ollama 엔드포인트를 설정할 수 있게 연결하고, 요약과 번역에서 공통 설정을 사용하도록 했습니다. 별도로 API의 URL 슬래시 처리와 Supervisor 요청 경로를 맞췄습니다. [API 라우팅 PR #42](https://github.com/SKN33-4thProject-Team2/Paper_Scholar/pull/42) · [RunPod 요약·번역 PR #58](https://github.com/SKN33-4thProject-Team2/Paper_Scholar/pull/58)
