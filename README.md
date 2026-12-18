<!-- 프로필 헤더 -->
<h1 align="center">Taeyeon Hwang</h1>
<p align="center">
  <b>Backend &amp; AI Engineer</b><br/>
  <sub>Spring Boot · FastAPI · JPA · PostgreSQL · MySQL · Python</sub>
</p>
<p align="center">
  <a href="https://www.notion.so/2603b5fcf02d80658959e741ae086dba">Portfolio</a> •
  <a href="https://github.com/hwangtae123">Github</a> •
  <a href="mailto:ty5321@naver.com">Email</a>
</p>

---

## About

> 사소한 것도 그냥 넘어가지 않고 끝까지 파고드는 개발자입니다.
> 모르는 개념이 생기면 반드시 직접 찾아 정리하는 습관으로,
> 학업과 프로젝트 모두에서 단단한 기반을 쌓아왔습니다.

- 🎓 경기대학교 AI컴퓨터공학부 컴퓨터공학과
- 🔭 지금 하는 것: 모델 학습부터 서빙까지 이어지는 파이프라인 설계
- 🌱 배우는 것: MLOps
- 🎯 관심: 백엔드 아키텍처 설계, AI 서비스 서빙
- 🔍 강점: 왜 그 구조여야 하는지 근거를 남기며 설계하는 것

---

## Tech Stack

**Languages**

![Java](https://img.shields.io/badge/Java-000?style=flat&logo=openjdk)
![Python](https://img.shields.io/badge/Python-000?style=flat&logo=python)

**Frameworks**

![Spring](https://img.shields.io/badge/Spring_Boot-000?style=flat&logo=spring)
![FastAPI](https://img.shields.io/badge/FastAPI-000?style=flat&logo=fastapi)
![PyTorch](https://img.shields.io/badge/PyTorch-000?style=flat&logo=pytorch)

**Database**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-000?style=flat&logo=postgresql)
![MySQL](https://img.shields.io/badge/MySQL-000?style=flat&logo=mysql)
![Neo4j](https://img.shields.io/badge/Neo4j-000?style=flat&logo=neo4j)

**Cloud & Infra**

![GCP](https://img.shields.io/badge/Google_Cloud-000?style=flat&logo=googlecloud)
![AWS Bedrock](https://img.shields.io/badge/AWS_Bedrock-000?style=flat)
![Docker](https://img.shields.io/badge/Docker-000?style=flat&logo=docker)
![Linux](https://img.shields.io/badge/Linux-000?style=flat&logo=linux)
![Git](https://img.shields.io/badge/Git-000?style=flat&logo=git)

---

## Experience

### ☁️ Bespin Global — 일경험 인턴
`2026.09.28 - 2026.11.12`

- 보험 약관 RAG 파이프라인 설계 · 구현 (파싱 · 청킹 · 하이브리드 검색 · Neo4j 온톨로지)
- 상담 질문 도메인 분류 프롬프트 설계

<sub>Python · pdfplumber · AWS Bedrock · Qwen · Chroma · Neo4j · Streamlit</sub>

---

## Projects

### 🗺️ GuideON — RAG 기반 AI 마스코트 키오스크 안내 시스템
`2026.01 - 2026.06` · 심화캡스톤 우수상 · 한국정보기술학회 우수논문상

BFF와 Core를 분리한 백엔드 아키텍처를 설계하고, JWT · Device Token 이중 인증과
`site_id` 기반 멀티테넌시, WebSocket 토큰 단위 스트리밍 응답 구조를 구현했습니다.

[`guideon-backend`](https://github.com/Project-Guideon/guideon-backend) ·
[`guideon-AI`](https://github.com/Project-Guideon/guideon-AI) ·
[`guideon-kiosk`](https://github.com/Project-Guideon/guideon-kiosk) ·
[`guideon-frontend`](https://github.com/Project-Guideon/guideon-frontend)

<sub>Spring Boot · FastAPI · LangGraph · PostgreSQL + pgvector · WebSocket · Unity</sub>

<br/>

### 🥑 D-avocado — 아보카도 숙성 단계 분류 · 잔여 일수 예측
`2026.06 - 2026.07` · UC San Diego Qualcomm Institute · 7팀 중 2위 · **Tech Lead**

사진 한 장으로 숙성 단계(1–5)를 분류하고 목표 시점까지 남은 일수를 예측합니다.
백엔드 개발과 숙성도 분류 모델 개발, GCP 인프라 구성 및 서버 배포를 담당했습니다.
개체 단위 그룹 분할로 데이터 누수를 차단했고, ResNet-18 기준 QWK 0.946 / within-1-stage 0.995를 기록했습니다.

[`d-avocado`](https://github.com/QI-26SUMMER/d-avocado) (문서) ·
[`davocado-backend`](https://github.com/QI-26SUMMER/davocado-backend) ·
[`d-avocado-ripeness-mlops`](https://github.com/QI-26SUMMER/d-avocado-ripeness-mlops) ·
[`davocado-frontend`](https://github.com/QI-26SUMMER/davocado-frontend)

<sub>Spring Boot · FastAPI · PyTorch (ResNet-18) · Vertex AI · Cloud Run · Cloud SQL</sub>

<br/>

### 🎤 Bloom Us — AI 기반 협업 · 발표 워크스페이스
`2025.06 - 2025.08` · KSEB 4기 부트캠프

도메인 · ERD 설계와 Spring Security + JWT 인증을 담당하고,
음성 · 표정 · 자세 세 축을 분석해 하나의 리포트로 통합하는 파이프라인을 구현했습니다.

<sub>Spring Boot · Whisper · DeepFace · YOLOv8 · MediaPipe · MySQL</sub>

<br/>

### 🚌 EasyGo — 교통약자를 위한 MCP 기반 대중교통 챗봇
`2025.03 - 2025.06` · 기초캡스톤 은상 · 한국인공지능융합기술학회 우수 발표 논문상

사용자 의도에 따라 도구를 자동 호출하는 챗봇 구조를 설계하고,
시각장애인용 TTS 친화적 응답 분기를 별도로 구현했습니다.

<sub>MCP · FastAPI · TTS</sub>

---

## Awards & Certifications

**Awards**

| 상훈 | 수여기관 | 일자 |
|---|---|---|
| AI Entrepreneurship Program 2위 | UC San Diego Qualcomm Institute | 2026.07 |
| 심화캡스톤디자인 우수상 | 경기대학교 SW중심대학사업단 | 2026.07 |
| 우수논문상 | 한국정보기술학회 | 2026.06 |
| 기초캡스톤디자인 은상 | 경기대학교 SW중심대학사업단 | 2025.07 |
| 우수 발표 논문상 | 한국인공지능융합기술학회 | 2025.05 |

**Certifications**

| 자격증 | 발급기관 | 일자 |
|---|---|---|
| 빅데이터분석기사 | 한국데이터산업진흥원 | 2026.12 |
| TOPCIT 수준 4 (720점) | 정보통신기획평가원 | 2026.10 |
| Google Cloud Professional Machine Learning Engineer | Google Cloud | 2026.08 |
| 정보처리기사 | 한국산업인력공단 | 2026.06 |
| 리눅스마스터 2급 | 한국정보통신진흥협회 | 2025.10 |
| SQL개발자 (SQLD) | 한국데이터산업진흥원 | 2024.09 |

**Language** TOEIC 785 (2026.02) · TOEIC Speaking IH (2026.09)

---

## Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=hwangtae123&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github&include_all_commits=true" height="165"/>
</p>
<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=hwangtae123&theme=tokyo-night&hide_border=true" width="100%"/>
</p>

---

## Contact

📧 hty601@gmail.com
