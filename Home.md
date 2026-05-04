# StudyMate Wiki

> **StudyMate** - 스터디 독서 모임 관리 플랫폼
> Spring Boot 4 (Java 21) + Flutter 3.x + MySQL + Redis + Kafka

---

## 프로젝트 개요

StudyMate는 대학생/취준생을 위한 올인원 스터디 관리 플랫폼입니다.
스터디 운영의 전 과정(모집 → 일정 → 출석 → 과제 → 정산)을 하나의 플랫폼에서 통합 관리합니다.

### 핵심 가치

| # | 가치 | 설명 |
|---|------|------|
| 1 | **운영 자동화** | QR 출석, 벌금 자동 부과, 정산 요청 자동화 |
| 2 | **공정성 확보** | QR + GPS + Device Fingerprint 다중 검증 |
| 3 | **투명한 정산** | INSERT-only 불변 감사 로그 기반 벌금 이력 |
| 4 | **신뢰 기반 매칭** | Trust Score 시스템으로 양질의 스터디원 매칭 |

---

## 문서 목록

### 기획/설계

| # | 문서 | 설명 |
|---|------|------|
| 01 | [프로젝트 계획서](docs/01_프로젝트_계획서) | 배경, 목표, 대상 사용자, 범위, KPI |
| 02 | [ERD 문서](docs/02_ERD_문서) | 28개 테이블, Mermaid ER 다이어그램, 인덱스 설계 |
| 03 | [프로젝트 아키텍처 정의서](docs/03_프로젝트_아키텍처_정의서) | Spring Modulith, Kafka, Redis, SSE 설계 |
| 04 | [API 명세서](docs/04_API_명세서) | REST API 전체 엔드포인트, 공통 규약 |
| 05 | [화면 흐름 시퀀스 다이어그램](docs/05_화면_흐름_시퀀스_다이어그램) | 8개 핵심 플로우 Mermaid 시퀀스 |
| 06 | [화면 기능 정의서](docs/06_화면_기능_정의서) | 34개 화면 정의, Interaction States, Responsive |
| 07 | [요구사항 정의서](docs/07_요구사항_정의서) | FR/NFR 전체 목록 (SSOT) |
| 08 | [스토리 보드](docs/08_스토리_보드) | 페르소나, Epic/Story/AC |

### 개발 규칙

| # | 문서 | 설명 |
|---|------|------|
| 09 | [Git 규칙 정의서](docs/09_Git_규칙_정의서) | GitHub Flow, 커밋 컨벤션, PR 규칙 |
| 10 | [환경 설정 템플릿](docs/10_환경_설정_템플릿) | 환경별 설정, .env 템플릿, Docker Compose |
| 11 | [테스트 전략서](docs/11_테스트_전략서) | 테스트 피라미드, 커버리지 목표, 도구 |
| 12 | [코드 리뷰 규칙](docs/12_코드_리뷰_규칙) | 역할, 프로세스, 체크리스트 |

### 운영/배포

| # | 문서 | 설명 |
|---|------|------|
| 13 | [테스트 보고서](docs/13_테스트_보고서) | 마일스톤별 테스트 결과 템플릿 |
| 14 | [배포 가이드](docs/14_배포_가이드) | 4단계 환경, Docker 기반 배포 절차 |
| 15 | [사용자 메뉴얼](docs/15_사용자_메뉴얼) | 앱 사용 가이드 (최종 사용자용) |
| 16 | [운영 메뉴얼](docs/16_운영_메뉴얼) | 모니터링, 알림, 장애 대응 |
| 17 | [스케줄](docs/17_스케줄) | Phase 1-4 로드맵, 마일스톤 |

### 디자인

| 문서 | 설명 |
|------|------|
| [DESIGN.md](DESIGN) | 디자인 시스템 (Structured Academic, Ink Blue, Pretendard) |

---

## 기술 스택

```
Backend:   Spring Boot 4 / Java 21 / Spring Modulith
Frontend:  Flutter 3.x (Mobile + Web + Admin)
Database:  MySQL 8.0 + Redis 7
Messaging: Apache Kafka
Storage:   MinIO / S3 + ClamAV
Auth:      OAuth 2.0 (Kakao, Google, Apple) + JWT
Infra:     Docker Compose / GitHub Actions
Monitor:   Prometheus + Grafana + ELK Stack
```

---

## 개발 Phase

| Phase | 기간 | 핵심 산출물 |
|-------|------|------------|
| **Phase 1: MVP** | 4주 | 인증, 스터디 CRUD, QR 출석, 벌금/정산, 알림, 관리자 |
| **Phase 2: 확장** | 3주 | 과제 관리, 커뮤니케이션, 커리큘럼 |
| **Phase 3: 고도화** | 3주 | 신뢰 점수, 정산 고도화, Digest 알림 |
| **Phase 4: 운영** | 지속 | 모니터링, 성능 최적화, 피드백 반영 |

---

## Quick Start

```bash
# 로컬 인프라 실행
docker compose up -d

# 백엔드
./gradlew bootRun

# 프론트엔드
cd frontend && flutter run
```

---

## 관련 링크

- Repository: [Public-Project-Area-Oragans/sme](https://github.com/Public-Project-Area-Oragans/sme)
- Design System: [DESIGN.md](DESIGN)
