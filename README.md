## Kang HyoSeung | 강효승

**Cloud · Backend · Data Engineering · AI Engineering**

클라우드·백엔드·데이터·AI 시스템을 코드 레벨 가드레일, 교차 검증, 자동화 테스트, 운영 관측성으로 신뢰할 수 있게 구축하는 엔지니어입니다.

### Certifications & Language

[![AWS SAA](https://img.shields.io/badge/AWS-Solutions_Architect_Associate-FF9900?style=flat)](https://www.credly.com/badges/b484318d-4b08-4531-bf8d-eac19bab4a79/public_url)
[![Azure Databricks DP-750](https://img.shields.io/badge/Microsoft-Azure_Databricks_Data_Engineer_Associate-0078D4?style=flat)](https://learn.microsoft.com/en-us/users/27106296/credentials/4f3221bf6985a64f)

| 구분 | 자격 / 어학 | 취득일 |
| :--- | :--- | :--- |
| Cloud | **AWS Certified Solutions Architect – Associate** | 2026.08 |
| Data | **Microsoft Certified: Azure Databricks Data Engineer Associate** · DP-750 | 2026.09 |
| CS / Data | **정보처리기사** (2024.12) · **SQLD** (2024.09) · **ADsP** (2023.11) | — |
| Language | **OPIc (English)** · Intermediate High (IH) | 2026.09 |

### Projects

#### [Kukie](https://github.com/durokukie/agent) — Kubernetes 운영 지원 AI Agent & 앱 호스팅 플랫폼
- **Agent 가드레일·검증**: 변경 작업에 실행 계획(Action Plan)·dry-run·사용자 승인 절차를 적용하고, 명령 실행 결과와 기록 실패를 분리([`77f6661`](https://github.com/durokukie/agent/commit/77f6661f37e6769acdce43f146fb9ed206d10ab5))해 원래 출력·종료 코드를 보존하며 `kind` 클러스터 E2E·회귀 테스트로 검증
- **호스팅 개밥먹기·공개 운영**: 공개 전 AI 에이전트 기반 배포 검증으로 결함 **7건 수정 · 5회 운영 반영**, 가입 허용 목록·네트워크 egress 제한·악용 자동 정지·알림·대시보드 등 공개 운영 관측/차단 체계 구성
- **멀티클라우드 연결**: ServiceAccount 토큰 기반 `sa-token-v1` 방식으로 **AWS EKS**와 **OCI OKE** 클러스터 연결·조회 검증

#### [치지직 실시간 채팅 파이프라인](https://github.com/Recklehs/chzzk-chat-pipeline) — 실시간 수집 · 스트리밍 · Medallion 파이프라인
- **Azure 1단계 (Microsoft Data School)**: WebSocket 수집 → Event Hubs · Stream Analytics 실시간 처리 → Blob Storage · Databricks 배치 분석 연결. 원본 JSON **281만 건 · 15.4GB**를 메시지 유형별 Parquet으로 저장해 Bronze 용량을 **원본의 약 11.9%** 수준으로 축소
- **Medallion 확장**: FastAPI Collector → **Kafka → Apache Spark → Delta Lake(Bronze / Silver / Gold)** 구조로 확장하여 원본 보존, 이벤트 정제·검증, 방송 회차별 증분 집계를 분리 구성

#### [Oracle Agent](https://github.com/Recklehs/oracle_agent) — Prediction Market `YES / NO / ESCALATED` 판정 Agent
- **정답·과제 설계 검증**: 오판 최소화를 최우선 기준으로 FIFA·기상청·공식 문서 등 1차 출처로 수동 시나리오 기대값을 재검증하고 과제 설계 원칙 5종 정립, `SearchTrace` 안전 gate 구현 및 단위·통합 테스트 **110건**(CI 통과)
- **검색·본문 추출 벤치마크**: 검색 백엔드 4종 선정 비교(Exa·Gemini·OpenAI·Tavily) 및 56 URL 대상 본문 추출(`trafilatura`) vs 리랭커(`FlashRank`) 후보 실측 비교(토큰 절감률 중앙값 **90.7% vs 74.3%**, 핵심 문구 유실 **3건 vs 24건**, URL당 **0.011초 vs 2.937초**, 영어 기반 리랭커의 한국어 유실 원인 규명)

#### [Techblog RAG](https://github.com/Recklehs/techblog-rag) — 한·영 기술 블로그 RAG & 이중 LLM-as-a-Judge 평가 체계
- **교차 채점·편향 통제**: Claude·GPT 블라인드 교차 채점(**1,278쌍**, 1차 완전 일치 **62.4%**, 불일치 480건 중 **451건**의 GPT 관대 편향 확인), 기준 보정·합의 라운드로 미해결 비율을 **25% → 12%**로 줄이고 상·하한 민감도 분석으로 모델 순위 일관성 검증(최종 `qrels v4.4` 7,814쌍)
- **검색 개선·의사결정 실험**: 116문항·100,407청크 대상 임베딩·청킹·벡터 DB·리랭커·`doc2query` 비교 실험 및 아키텍처 의사결정 로그(D-001~D-013) 정리, `doc2query` + 리랭커 조합의 nDCG@10 개선(**+0.017**, 95% CI `+0.006~+0.029`) 검증
- **[GCP 멀티에이전트 배포 (techblog-rag-gcp-agent)](https://github.com/Recklehs/techblog-rag-gcp-agent)**: GCP Cloud Run 4개·Terraform·Vertex AI RAG Engine·Google ADK/MCP/A2A 기반 근거 검증기 구축(20문항 실측 근거 일치율 **`0.975 → 1.000`**, 허위 링크 **`0.000`**) 및 동일 `qrels v4.4` 평가셋으로 자체 RAG 기준선 정량 비교

### Tech Stack

| 분야 | 사용 기술 |
| :--- | :--- |
| Cloud / Infra | AWS · Azure · GCP · OCI · Kubernetes · Terraform · ArgoCD · Docker |
| Backend | Python · FastAPI · Java · Spring Boot |
| Data | SQL · Apache Spark · Delta Lake · Kafka · Databricks · Parquet |
| AI / Eval | Pydantic AI · LLM Tool Calling · LLM-as-a-Judge / Eval |

### Experience

- **소프트웨어 마에스트로 17기** · `2026.07 ~ 2026.12 (수료)`  
  Duro 팀에서 Kubernetes 운영 지원 AI Agent 및 호스팅 플랫폼 **Kukie** 개발·운영
- **Microsoft Data School 2기** · `2025.09 ~ 2026.02 (수료)`  
  Python · SQL · Azure Databricks · Stream Analytics 학습 및 치지직 실시간 채팅 분석 파이프라인 구축
- **경상국립대학교 정보과학연구실 학부연구생** · `2022.06 ~ 2024.06`  
  자연어처리 기반 의료 질의응답(QA) 데이터 수집·전처리·번역 연구, Java/Spring 기반 의약품 사용 검토(DUR) 인터페이스 서버(`N0100` 코드 매핑) 구현 및 JUnit 검증

### Awards

- **대상** · USG 코딩오픈메타캠퍼스 플랫폼비즈니스 2기 2차 경진대회 (유엔진솔루션즈, `2025.02`)  
  Dumlink Java/Spring 키워드 서버 개발 — Llama 호출 2초 내 미응답·오류 시 Gemini 폴백 및 JSON 형식 검증 구현
- **최우수상** · 제4차 USG AI 데이터 문제해결 제조혁신 경진대회 (경남대학교총장, `2024.02`)  
  제조 현장 LED 숫자 이미지 분류 CNN 모델 학습 및 K-fold 교차검증 적용
- **최우수상** · 지식재산-빅데이터 경진대회 (빅데이터기술-IP융합인재양성사업단, `2023.06`)  
  LLM 기반 자동 URL 분류·정리 서비스 Dumlink 기획·구현

### Education

- **경상국립대학교** 컴퓨터공학과(주전공) · 스마트제조ICT(복수전공) 졸업 · `2025.02`
