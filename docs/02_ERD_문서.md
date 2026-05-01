# 2. ERD 문서

> **프로젝트명**: StudyMate — 스터디 독서 모임 관리 도구
> **버전**: v2.1
> **작성일**: 2026-04-30
> **기술 스택**: Spring Boot 4 · Flutter · MySQL · Redis · Kafka

---

## 목차

1. [데이터베이스 개요](#1-데이터베이스-개요)
2. [도메인별 테이블 정의](#2-도메인별-테이블-정의)
3. [관계 트리](#3-관계-트리)
4. [Mermaid ER 다이어그램](#4-mermaid-er-다이어그램)

---

## 1. 데이터베이스 개요

### 1.1 논리 스키마 분리

StudyMate는 모놀리식 아키텍처 내에서 **접두어 기반 논리적 스키마 분리**를 채택한다.
물리적으로는 단일 MySQL 인스턴스를 사용하되, 테이블 접두어로 도메인 경계를 명확히 한다.

| 접두어 | 도메인 | 테이블 수 | 설명 |
|--------|--------|-----------|------|
| `auth_` | 인증/사용자 | 6 | 사용자, 점수, 지갑, 디바이스, 토큰, 탈퇴 요청 |
| `study_` | 스터디 | 12 | 스터디, 멤버, 일정, 출석, 과제, 제출, 커리큘럼 등 |
| `penalty_` | 벌금/정산 | 5 | 벌금 규칙, 벌금 로그, 정산, 정산 상세 |
| `score_` | 신뢰 점수 | 1 | 사용자 점수 (집계 뷰) |
| `noti_` | 알림 | 1 | 알림 이력 |
| `admin_` | 관리자 | 3 | 공지, 게시판, 신고 |

### 1.2 공통 컬럼 규칙

모든 테이블에 아래 공통 컬럼이 포함된다.

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| `id` | `BIGINT AUTO_INCREMENT` | 기본 키 |
| `created_at` | `DATETIME(6)` | 생성 시각 (UTC) |
| `updated_at` | `DATETIME(6)` | 수정 시각 (UTC) |

일부 테이블은 `deleted_at` (소프트 삭제) 또는 `version` (Optimistic Lock) 컬럼을 추가로 포함한다.

---

## 2. 도메인별 테이블 정의

### 2.1 사용자 도메인 (auth_)

#### auth_user (User)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | 사용자 ID |
| email | VARCHAR(255) | NO | 이메일 (UNIQUE) |
| nickname | VARCHAR(50) | NO | 닉네임 |
| profile_image_url | VARCHAR(500) | YES | 프로필 이미지 URL |
| oauth_provider | ENUM('KAKAO','GOOGLE','APPLE') | NO | OAuth 제공자 |
| oauth_id | VARCHAR(255) | NO | OAuth 고유 ID |
| platform_role | ENUM('USER','ADMIN','SUPER_ADMIN') | NO | 플랫폼 역할 (기본값: USER) |
| status | ENUM('ACTIVE','SUSPENDED','DELETED') | NO | 계정 상태 |
| last_login_at | DATETIME | YES | 마지막 로그인 |
| created_at | DATETIME(6) | NO | 생성 시각 |
| updated_at | DATETIME(6) | NO | 수정 시각 |

#### auth_user_score (UserScore)

> 신뢰 점수 항목/가중치/등급 기준 → **07_요구사항_정의서.md FR-SCORE-001 참조 (Single Source of Truth)**

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| user_id | BIGINT FK | NO | → auth_user.id |
| attendance_rate | DECIMAL(5,2) | NO | 출석률 (0~100) |
| assignment_rate | DECIMAL(5,2) | NO | 과제 제출률 |
| late_rate | DECIMAL(5,2) | NO | 지각률 |
| withdrawal_count | INT | NO | 탈퇴 이력 횟수 |
| penalty_payment_rate | DECIMAL(5,2) | NO | 벌금 납부율 (0~100) |
| active_days | INT | NO | 활동 기간 (일수) |
| total_score | DECIMAL(5,2) | NO | 종합 신뢰 점수 (0~100) |
| grade | ENUM('S','A','B','C','D') | NO | 등급 (S:90~100, A:80~89, B:70~79, C:60~69, D:59이하) |
| calculated_at | DATETIME | NO | 마지막 산출 시각 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

#### auth_user_wallet (UserWallet)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| user_id | BIGINT FK | NO | → auth_user.id (UNIQUE) |
| balance | DECIMAL(12,2) | NO | 현재 잔액 (기본값: 0) |
| total_penalty | DECIMAL(12,2) | NO | 누적 벌금 총액 |
| total_paid | DECIMAL(12,2) | NO | 누적 정산 완료 금액 |
| version | INT | NO | Optimistic Lock 버전 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

#### auth_wallet_transaction (WalletTransaction)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| wallet_id | BIGINT FK | NO | → auth_user_wallet.id |
| type | ENUM('PENALTY','SETTLEMENT','REFUND') | NO | 거래 유형 |
| amount | DECIMAL(12,2) | NO | 금액 |
| balance_after | DECIMAL(12,2) | NO | 거래 후 잔액 |
| reference_id | BIGINT | YES | 관련 엔티티 ID |
| reference_type | VARCHAR(50) | YES | 관련 엔티티 타입 |
| description | VARCHAR(500) | YES | 거래 설명 |
| created_at | DATETIME(6) | NO | |

#### auth_device_info (DeviceInfo)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| user_id | BIGINT FK | NO | → auth_user.id |
| device_fingerprint | VARCHAR(255) | NO | 디바이스 고유 식별자 |
| device_model | VARCHAR(100) | YES | 기기 모델명 |
| os_type | ENUM('ANDROID','IOS','WEB') | NO | OS 종류 |
| os_version | VARCHAR(50) | YES | OS 버전 |
| app_version | VARCHAR(20) | YES | 앱 버전 |
| is_mock_location_enabled | BOOLEAN | NO | Mock Location 탐지 결과 |
| last_used_at | DATETIME | NO | 마지막 사용 시각 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

#### auth_notification_token (NotificationToken)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| user_id | BIGINT FK | NO | → auth_user.id |
| token | VARCHAR(500) | NO | FCM 토큰 |
| device_type | ENUM('ANDROID','IOS','WEB') | NO | 디바이스 타입 |
| is_active | BOOLEAN | NO | 활성 여부 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

#### auth_user_deletion_request (UserDeletionRequest)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| user_id | BIGINT FK | NO | → auth_user.id |
| reason | TEXT | YES | 탈퇴 사유 |
| status | ENUM('REQUESTED','PROCESSING','COMPLETED','CANCELED') | NO | 처리 상태 |
| requested_at | DATETIME | NO | 요청 시각 |
| scheduled_delete_at | DATETIME | NO | 예정 삭제 시각 (요청 + 30일) |
| completed_at | DATETIME | YES | 완료 시각 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

### 2.2 스터디 도메인 (study_)

#### study_study (Study)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | 스터디 ID |
| owner_id | BIGINT FK | NO | → auth_user.id (생성자) |
| title | VARCHAR(100) | NO | 스터디명 |
| description | TEXT | YES | 스터디 설명 |
| category | VARCHAR(50) | NO | 카테고리 |
| max_members | INT | NO | 최대 인원 |
| current_members | INT | NO | 현재 인원 |
| is_public | BOOLEAN | NO | 공개 여부 |
| invite_code | VARCHAR(8) | YES | 초대 코드 (UNIQUE) |
| invite_code_expires_at | DATETIME | YES | 초대 코드 만료 (7일) |
| status | ENUM('RECRUITING','ACTIVE','COMPLETED','ARCHIVED','CANCELED') | NO | 상태 |
| location_name | VARCHAR(200) | YES | 모임 장소명 |
| latitude | DECIMAL(10,8) | YES | 위도 |
| longitude | DECIMAL(11,8) | YES | 경도 |
| start_date | DATE | YES | 시작일 |
| end_date | DATE | YES | 종료일 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |
| deleted_at | DATETIME | YES | 소프트 삭제 |

#### study_study_member (StudyMember)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| study_id | BIGINT FK | NO | → study_study.id |
| user_id | BIGINT FK | NO | → auth_user.id |
| role | ENUM('OWNER','MANAGER','MEMBER') | NO | 역할 |
| status | ENUM('PENDING','ACTIVE','LEFT','KICKED','BANNED','REJECTED') | NO | 멤버 상태 |
| banned_until | DATETIME | YES | 차단 만료 시각 |
| joined_at | DATETIME | YES | 가입 승인 시각 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

#### study_member_status_log (MemberStatusLog)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| member_id | BIGINT FK | NO | → study_study_member.id |
| previous_status | VARCHAR(20) | YES | 이전 상태 |
| new_status | VARCHAR(20) | NO | 변경 상태 |
| changed_by | BIGINT FK | YES | → auth_user.id (변경자) |
| reason | VARCHAR(500) | YES | 변경 사유 |
| created_at | DATETIME(6) | NO | |

#### study_curriculum (Curriculum)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| study_id | BIGINT FK | NO | → study_study.id (UNIQUE) |
| title | VARCHAR(200) | NO | 커리큘럼 제목 |
| description | TEXT | YES | 설명 |
| total_weeks | INT | NO | 총 주차 수 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

#### study_curriculum_week (CurriculumWeek)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| curriculum_id | BIGINT FK | NO | → study_curriculum.id |
| week_number | INT | NO | 주차 번호 |
| title | VARCHAR(200) | NO | 주차 제목 |
| description | TEXT | YES | 주차 설명 |
| start_date | DATE | YES | 시작일 |
| end_date | DATE | YES | 종료일 |
| is_completed | BOOLEAN | NO | 완료 여부 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

#### study_session (Session)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| study_id | BIGINT FK | NO | → study_study.id |
| curriculum_week_id | BIGINT FK | YES | → study_curriculum_week.id |
| title | VARCHAR(200) | NO | 세션 제목 |
| description | TEXT | YES | 설명 |
| session_date | DATE | NO | 일정 날짜 |
| start_time | TIME | NO | 시작 시각 |
| end_time | TIME | NO | 종료 시각 |
| location_name | VARCHAR(200) | YES | 장소명 |
| latitude | DECIMAL(10,8) | YES | 위도 |
| longitude | DECIMAL(11,8) | YES | 경도 |
| recurrence_type | ENUM('NONE','DAILY','WEEKLY','BIWEEKLY','MONTHLY') | NO | 반복 유형 |
| recurrence_end_date | DATE | YES | 반복 종료일 |
| parent_session_id | BIGINT FK | YES | 원본 세션 ID (반복 생성 시) |
| qr_secret | VARCHAR(100) | YES | QR 시크릿 키 |
| status | ENUM('SCHEDULED','IN_PROGRESS','COMPLETED','CANCELED') | NO | 상태 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

#### study_attendance (Attendance)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| session_id | BIGINT FK | NO | → study_session.id |
| user_id | BIGINT FK | NO | → auth_user.id |
| status | ENUM('PRESENT','LATE','EARLY_LEAVE','ABSENT','NO_SHOW','EXCUSED') | NO | 출석 상태 |
| checked_at | DATETIME | YES | 출석 시각 |
| latitude | DECIMAL(10,8) | YES | 출석 위치 위도 |
| longitude | DECIMAL(11,8) | YES | 출석 위치 경도 |
| distance_meters | DECIMAL(8,2) | YES | 스터디 장소와의 거리(m) |
| device_fingerprint | VARCHAR(255) | YES | 출석 디바이스 |
| is_mock_location | BOOLEAN | YES | Mock Location 여부 |
| excuse_reason | TEXT | YES | 공결 사유 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

#### study_assignment (Assignment)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| study_id | BIGINT FK | NO | → study_study.id |
| session_id | BIGINT FK | YES | → study_session.id |
| created_by | BIGINT FK | NO | → auth_user.id |
| title | VARCHAR(200) | NO | 과제 제목 |
| description | TEXT | YES | 과제 설명 |
| type | ENUM('TEXT','FILE','PHOTO','LINK') | NO | 과제 유형 |
| due_date | DATETIME | NO | 제출 기한 |
| max_file_size | BIGINT | YES | 최대 파일 크기(bytes) |
| allowed_extensions | VARCHAR(500) | YES | 허용 확장자 |
| is_active | BOOLEAN | NO | 활성 여부 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

#### study_submission (Submission)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| assignment_id | BIGINT FK | NO | → study_assignment.id |
| user_id | BIGINT FK | NO | → auth_user.id |
| content | TEXT | YES | 텍스트 내용 |
| file_url | VARCHAR(500) | YES | 파일 URL (S3/MinIO) |
| file_name | VARCHAR(255) | YES | 원본 파일명 |
| file_size | BIGINT | YES | 파일 크기 |
| link_url | VARCHAR(500) | YES | 링크 URL |
| is_excellent | BOOLEAN | NO | 우수 과제 여부 |
| scan_status | ENUM('PENDING','CLEAN','INFECTED','ERROR') | YES | ClamAV 스캔 상태 |
| submitted_at | DATETIME | NO | 제출 시각 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

#### study_submission_comment (SubmissionComment)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| submission_id | BIGINT FK | NO | → study_submission.id |
| user_id | BIGINT FK | NO | → auth_user.id |
| content | TEXT | NO | 댓글 내용 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

#### study_submission_reaction (SubmissionReaction)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| submission_id | BIGINT FK | NO | → study_submission.id |
| user_id | BIGINT FK | NO | → auth_user.id |
| reaction_type | VARCHAR(20) | NO | 리액션 종류 (LIKE, FIRE 등) |
| created_at | DATETIME(6) | NO | |

### 2.3 벌금/정산 도메인 (penalty_)

#### penalty_penalty_rule (PenaltyRule)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| study_id | BIGINT FK | NO | → study_study.id |
| name | VARCHAR(100) | NO | 규칙명 |
| description | VARCHAR(500) | YES | 규칙 설명 |
| trigger_type | ENUM('LATE','ABSENT','NO_SHOW','ASSIGNMENT_MISS','CUSTOM') | NO | 트리거 유형 |
| amount | DECIMAL(10,2) | NO | 벌금액 |
| is_auto | BOOLEAN | NO | 자동 부과 여부 |
| is_active | BOOLEAN | NO | 활성 여부 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

#### penalty_penalty_rule_log (PenaltyRuleLog)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| rule_id | BIGINT FK | NO | → penalty_penalty_rule.id |
| changed_by | BIGINT FK | NO | → auth_user.id |
| change_type | ENUM('CREATED','UPDATED','DEACTIVATED') | NO | 변경 유형 |
| previous_value | JSON | YES | 이전 값 |
| new_value | JSON | YES | 변경 값 |
| created_at | DATETIME(6) | NO | |

#### penalty_penalty_log (PenaltyLog) — 불변 감사 로그 (INSERT-only)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| study_id | BIGINT FK | NO | → study_study.id |
| user_id | BIGINT FK | NO | → auth_user.id |
| rule_id | BIGINT FK | YES | → penalty_penalty_rule.id |
| session_id | BIGINT FK | YES | → study_session.id |
| event_type | ENUM('IMPOSED','CANCELED','EXEMPTED') | NO | 이벤트 유형 |
| amount | DECIMAL(10,2) | NO | 금액 |
| reason | VARCHAR(500) | YES | 사유 |
| imposed_by | BIGINT FK | NO | → auth_user.id (부과자) |
| created_at | DATETIME(6) | NO | **불변 — UPDATE/DELETE 금지** |

> **설계 원칙**: `PenaltyLog`는 INSERT-only 불변 감사 로그 패턴을 적용한다.
> 한번 기록된 로그는 수정이나 삭제가 불가하며,
> 취소나 면제 시 새로운 `CANCELED` 또는 `EXEMPTED` 로그를 추가한다.
> 현재 잔액은 SUM 쿼리로 산출한다. (이벤트 리플레이 불필요)

#### penalty_settlement (Settlement)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| study_id | BIGINT FK | NO | → study_study.id |
| created_by | BIGINT FK | NO | → auth_user.id (정산 생성자) |
| title | VARCHAR(200) | NO | 정산 제목 |
| total_amount | DECIMAL(12,2) | NO | 총 정산 금액 |
| status | ENUM('CREATED','REQUESTED','COMPLETED') | NO | 정산 상태 |
| payment_method | VARCHAR(50) | YES | 결제 수단 (KAKAO_PAY, TOSS) |
| deep_link_url | VARCHAR(500) | YES | 딥링크 URL |
| requested_at | DATETIME | YES | 정산 요청 시각 |
| completed_at | DATETIME | YES | 정산 완료 시각 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

#### penalty_settlement_detail (SettlementDetail)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| settlement_id | BIGINT FK | NO | → penalty_settlement.id |
| user_id | BIGINT FK | NO | → auth_user.id |
| amount | DECIMAL(10,2) | NO | 개인 정산 금액 |
| status | ENUM('PENDING','PAID','OVERDUE') | NO | 개인 정산 상태 |
| paid_at | DATETIME | YES | 납부 시각 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

### 2.4 알림 도메인 (noti_)

#### noti_notification (Notification)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| user_id | BIGINT FK | NO | → auth_user.id |
| type | ENUM('ATTENDANCE','ASSIGNMENT','PENALTY','SETTLEMENT','STUDY','SYSTEM') | NO | 알림 유형 |
| title | VARCHAR(200) | NO | 알림 제목 |
| body | TEXT | NO | 알림 내용 |
| data | JSON | YES | 추가 데이터 (딥링크 등) |
| channel | ENUM('FCM','WEB','IN_APP') | NO | 발송 채널 |
| is_read | BOOLEAN | NO | 읽음 여부 |
| read_at | DATETIME | YES | 읽은 시각 |
| sent_at | DATETIME | YES | 발송 시각 |
| created_at | DATETIME(6) | NO | |

### 2.5 관리자 도메인 (admin_)

#### admin_notice (Notice)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| study_id | BIGINT FK | NO | → study_study.id |
| author_id | BIGINT FK | NO | → auth_user.id |
| title | VARCHAR(200) | NO | 공지 제목 |
| content | TEXT | NO | 공지 내용 |
| is_pinned | BOOLEAN | NO | 상단 고정 여부 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

#### admin_post (Post)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| study_id | BIGINT FK | NO | → study_study.id |
| author_id | BIGINT FK | NO | → auth_user.id |
| title | VARCHAR(200) | NO | 게시글 제목 |
| content | TEXT | NO | 게시글 내용 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |
| deleted_at | DATETIME | YES | 소프트 삭제 |

#### admin_comment (Comment)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| post_id | BIGINT FK | NO | → admin_post.id |
| author_id | BIGINT FK | NO | → auth_user.id |
| content | TEXT | NO | 댓글 내용 |
| parent_id | BIGINT FK | YES | → admin_comment.id (대댓글) |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |
| deleted_at | DATETIME | YES | 소프트 삭제 |

#### admin_report (Report)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| reporter_id | BIGINT FK | NO | → auth_user.id (신고자) |
| reported_user_id | BIGINT FK | NO | → auth_user.id (피신고자) |
| study_id | BIGINT FK | YES | → study_study.id |
| type | ENUM('USER','POST','COMMENT','STUDY') | NO | 신고 대상 유형 |
| target_id | BIGINT | NO | 신고 대상 ID |
| reason | ENUM('SPAM','HARASSMENT','FRAUD','INAPPROPRIATE','OTHER') | NO | 신고 사유 |
| description | TEXT | YES | 상세 설명 |
| status | ENUM('PENDING','REVIEWING','RESOLVED','DISMISSED') | NO | 처리 상태 |
| resolved_by | BIGINT FK | YES | → auth_user.id (처리자) |
| resolution_note | TEXT | YES | 처리 내용 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

### 2.6 일정 투표 (study_)

#### study_schedule_vote (ScheduleVote)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| study_id | BIGINT FK | NO | → study_study.id |
| created_by | BIGINT FK | NO | → auth_user.id |
| title | VARCHAR(200) | NO | 투표 제목 |
| description | TEXT | YES | 설명 |
| candidate_dates | JSON | NO | 후보 날짜/시간 목록 |
| deadline | DATETIME | NO | 투표 마감 시각 |
| status | ENUM('OPEN','CLOSED','CONFIRMED') | NO | 투표 상태 |
| confirmed_date | DATETIME | YES | 확정된 일시 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

#### study_vote_response (VoteResponse)

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| id | BIGINT PK | NO | ID |
| vote_id | BIGINT FK | NO | → study_schedule_vote.id |
| user_id | BIGINT FK | NO | → auth_user.id |
| selected_slots | JSON | NO | 선택한 시간대 목록 |
| created_at | DATETIME(6) | NO | |
| updated_at | DATETIME(6) | NO | |

---

## 3. 관계 트리

```
auth_user (사용자)
├── auth_user_score (1:1) — 신뢰 점수
├── auth_user_wallet (1:1) — 지갑
│   └── auth_wallet_transaction (1:N) — 거래 이력
├── auth_device_info (1:N) — 디바이스 정보
├── auth_notification_token (1:N) — 푸시 토큰
├── auth_user_deletion_request (1:N) — 탈퇴 요청
├── study_study (1:N, owner_id) — 소유 스터디
├── study_study_member (1:N) — 스터디 참여
│   └── study_member_status_log (1:N) — 상태 변경 이력
├── study_attendance (1:N) — 출석 기록
├── study_submission (1:N) — 과제 제출
├── penalty_penalty_log (1:N) — 벌금 이력
├── penalty_settlement_detail (1:N) — 정산 상세
├── noti_notification (1:N) — 알림
├── admin_report (1:N, reporter) — 신고 (신고자)
└── admin_report (1:N, reported) — 신고 (피신고자)

study_study (스터디)
├── study_study_member (1:N) — 멤버
├── study_curriculum (1:1) — 커리큘럼
│   └── study_curriculum_week (1:N) — 주차
├── study_session (1:N) — 일정/세션
│   ├── study_attendance (1:N) — 출석
│   └── study_assignment (1:N) — 과제 (선택적)
├── study_assignment (1:N) — 과제
│   └── study_submission (1:N) — 제출물
│       ├── study_submission_comment (1:N) — 댓글
│       └── study_submission_reaction (1:N) — 리액션
├── study_schedule_vote (1:N) — 일정 투표
│   └── study_vote_response (1:N) — 투표 응답
├── penalty_penalty_rule (1:N) — 벌금 규칙
│   └── penalty_penalty_rule_log (1:N) — 규칙 변경 이력
├── penalty_penalty_log (1:N) — 벌금 이벤트
├── penalty_settlement (1:N) — 정산
│   └── penalty_settlement_detail (1:N) — 정산 상세
├── admin_notice (1:N) — 공지
├── admin_post (1:N) — 게시글
│   └── admin_comment (1:N) — 댓글
└── admin_report (1:N) — 신고
```

---

## 4. Mermaid ER 다이어그램

### 4.1 사용자 도메인

```mermaid
erDiagram
    auth_user {
        BIGINT id PK
        VARCHAR email UK
        VARCHAR nickname
        VARCHAR profile_image_url
        ENUM oauth_provider
        VARCHAR oauth_id
        ENUM platform_role
        ENUM status
        DATETIME last_login_at
    }

    auth_user_score {
        BIGINT id PK
        BIGINT user_id FK
        DECIMAL attendance_rate
        DECIMAL assignment_rate
        DECIMAL late_rate
        INT withdrawal_count
        DECIMAL penalty_payment_rate
        INT active_days
        DECIMAL total_score
        ENUM grade
    }

    auth_user_wallet {
        BIGINT id PK
        BIGINT user_id FK
        DECIMAL balance
        DECIMAL total_penalty
        DECIMAL total_paid
        INT version
    }

    auth_wallet_transaction {
        BIGINT id PK
        BIGINT wallet_id FK
        ENUM type
        DECIMAL amount
        DECIMAL balance_after
        VARCHAR description
    }

    auth_device_info {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR device_fingerprint
        ENUM os_type
        BOOLEAN is_mock_location_enabled
    }

    auth_notification_token {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR token
        ENUM device_type
        BOOLEAN is_active
    }

    auth_user_deletion_request {
        BIGINT id PK
        BIGINT user_id FK
        ENUM status
        DATETIME scheduled_delete_at
    }

    auth_user ||--o| auth_user_score : "has"
    auth_user ||--o| auth_user_wallet : "has"
    auth_user ||--o{ auth_device_info : "uses"
    auth_user ||--o{ auth_notification_token : "registers"
    auth_user ||--o{ auth_user_deletion_request : "requests"
    auth_user_wallet ||--o{ auth_wallet_transaction : "records"
```

### 4.2 스터디 도메인

```mermaid
erDiagram
    study_study {
        BIGINT id PK
        BIGINT owner_id FK
        VARCHAR title
        ENUM status
        VARCHAR invite_code UK
        BOOLEAN is_public
        INT max_members
    }

    study_study_member {
        BIGINT id PK
        BIGINT study_id FK
        BIGINT user_id FK
        ENUM role
        ENUM status
        DATETIME banned_until
    }

    study_member_status_log {
        BIGINT id PK
        BIGINT member_id FK
        VARCHAR previous_status
        VARCHAR new_status
        BIGINT changed_by FK
    }

    study_curriculum {
        BIGINT id PK
        BIGINT study_id FK
        VARCHAR title
        INT total_weeks
    }

    study_curriculum_week {
        BIGINT id PK
        BIGINT curriculum_id FK
        INT week_number
        VARCHAR title
        BOOLEAN is_completed
    }

    study_session {
        BIGINT id PK
        BIGINT study_id FK
        BIGINT curriculum_week_id FK
        DATE session_date
        TIME start_time
        TIME end_time
        ENUM recurrence_type
        ENUM status
    }

    study_attendance {
        BIGINT id PK
        BIGINT session_id FK
        BIGINT user_id FK
        ENUM status
        DATETIME checked_at
        DECIMAL distance_meters
        BOOLEAN is_mock_location
    }

    study_assignment {
        BIGINT id PK
        BIGINT study_id FK
        BIGINT session_id FK
        VARCHAR title
        ENUM type
        DATETIME due_date
    }

    study_submission {
        BIGINT id PK
        BIGINT assignment_id FK
        BIGINT user_id FK
        TEXT content
        VARCHAR file_url
        BOOLEAN is_excellent
        ENUM scan_status
    }

    study_submission_comment {
        BIGINT id PK
        BIGINT submission_id FK
        BIGINT user_id FK
        TEXT content
    }

    study_submission_reaction {
        BIGINT id PK
        BIGINT submission_id FK
        BIGINT user_id FK
        VARCHAR reaction_type
    }

    study_schedule_vote {
        BIGINT id PK
        BIGINT study_id FK
        VARCHAR title
        ENUM status
        DATETIME deadline
    }

    study_vote_response {
        BIGINT id PK
        BIGINT vote_id FK
        BIGINT user_id FK
        JSON selected_slots
    }

    auth_user ||--o{ study_study : "owns"
    study_study ||--o{ study_study_member : "has"
    auth_user ||--o{ study_study_member : "joins"
    study_study_member ||--o{ study_member_status_log : "logs"
    study_study ||--o| study_curriculum : "has"
    study_curriculum ||--o{ study_curriculum_week : "contains"
    study_study ||--o{ study_session : "schedules"
    study_curriculum_week ||--o{ study_session : "linked"
    study_session ||--o{ study_attendance : "records"
    study_study ||--o{ study_assignment : "assigns"
    study_session ||--o{ study_assignment : "related"
    study_assignment ||--o{ study_submission : "receives"
    study_submission ||--o{ study_submission_comment : "has"
    study_submission ||--o{ study_submission_reaction : "has"
    study_study ||--o{ study_schedule_vote : "creates"
    study_schedule_vote ||--o{ study_vote_response : "collects"
```

### 4.3 벌금/정산 도메인

```mermaid
erDiagram
    penalty_penalty_rule {
        BIGINT id PK
        BIGINT study_id FK
        VARCHAR name
        ENUM trigger_type
        DECIMAL amount
        BOOLEAN is_auto
        BOOLEAN is_active
    }

    penalty_penalty_rule_log {
        BIGINT id PK
        BIGINT rule_id FK
        BIGINT changed_by FK
        ENUM change_type
        JSON previous_value
        JSON new_value
    }

    penalty_penalty_log {
        BIGINT id PK
        BIGINT study_id FK
        BIGINT user_id FK
        BIGINT rule_id FK
        BIGINT session_id FK
        ENUM event_type
        DECIMAL amount
        BIGINT imposed_by FK
    }

    penalty_settlement {
        BIGINT id PK
        BIGINT study_id FK
        BIGINT created_by FK
        DECIMAL total_amount
        ENUM status
        VARCHAR payment_method
    }

    penalty_settlement_detail {
        BIGINT id PK
        BIGINT settlement_id FK
        BIGINT user_id FK
        DECIMAL amount
        ENUM status
    }

    study_study ||--o{ penalty_penalty_rule : "defines"
    penalty_penalty_rule ||--o{ penalty_penalty_rule_log : "tracks"
    study_study ||--o{ penalty_penalty_log : "records"
    auth_user ||--o{ penalty_penalty_log : "receives"
    study_study ||--o{ penalty_settlement : "settles"
    penalty_settlement ||--o{ penalty_settlement_detail : "details"
    auth_user ||--o{ penalty_settlement_detail : "pays"
```

### 4.4 알림/관리자 도메인

```mermaid
erDiagram
    noti_notification {
        BIGINT id PK
        BIGINT user_id FK
        ENUM type
        VARCHAR title
        TEXT body
        ENUM channel
        BOOLEAN is_read
    }

    admin_notice {
        BIGINT id PK
        BIGINT study_id FK
        BIGINT author_id FK
        VARCHAR title
        BOOLEAN is_pinned
    }

    admin_post {
        BIGINT id PK
        BIGINT study_id FK
        BIGINT author_id FK
        VARCHAR title
        TEXT content
    }

    admin_comment {
        BIGINT id PK
        BIGINT post_id FK
        BIGINT author_id FK
        TEXT content
        BIGINT parent_id FK
    }

    admin_report {
        BIGINT id PK
        BIGINT reporter_id FK
        BIGINT reported_user_id FK
        BIGINT study_id FK
        ENUM type
        ENUM reason
        ENUM status
    }

    auth_user ||--o{ noti_notification : "receives"
    study_study ||--o{ admin_notice : "posts"
    study_study ||--o{ admin_post : "has"
    admin_post ||--o{ admin_comment : "has"
    admin_comment ||--o{ admin_comment : "replies"
    auth_user ||--o{ admin_report : "reports"
    auth_user ||--o{ admin_report : "reported"
```

---

## 5. 인덱스 설계

### 5.1 주요 인덱스 목록

| 테이블 | 인덱스명 | 컬럼 | 유형 | 근거 |
|--------|---------|------|------|------|
| auth_user | uk_user_email | email | UNIQUE | 이메일 중복 방지, 로그인 조회 |
| auth_user | uk_user_oauth | oauth_provider, oauth_id | UNIQUE | OAuth 사용자 식별 |
| auth_user | idx_user_status | status | INDEX | 활성 사용자 필터링 |
| study_study | idx_study_category_status | category, status | COMPOSITE | 스터디 검색/필터링 (P0 API) |
| study_study | idx_study_owner | owner_id | INDEX | 내 스터디 목록 조회 |
| study_study_member | uk_member_study_user | study_id, user_id | UNIQUE | 중복 가입 방지 |
| study_study_member | idx_member_user_status | user_id, status | COMPOSITE | 사용자별 참여 스터디 조회 |
| study_session | idx_session_study_date | study_id, session_date | COMPOSITE | 일정 조회 (날짜 범위) |
| study_attendance | uk_attendance_session_user | session_id, user_id | UNIQUE | 중복 출석 방지 |
| study_assignment | idx_assignment_study | study_id | INDEX | 스터디별 과제 조회 |
| study_submission | idx_submission_assignment_user | assignment_id, user_id | COMPOSITE | 제출 여부 확인 |
| penalty_penalty_log | idx_penalty_study_user | study_id, user_id, created_at | COMPOSITE | 벌금 이력 조회 |
| penalty_settlement_detail | idx_settlement_detail_user | user_id, status | COMPOSITE | 사용자별 미정산 조회 |
| noti_notification | idx_noti_user_read | user_id, is_read, created_at | COMPOSITE | 미읽음 알림 조회 |
| admin_report | idx_report_status | status, created_at | COMPOSITE | 대기 중 신고 조회 |

### 5.2 인덱스 설계 원칙

- FK 컬럼에는 기본적으로 인덱스가 생성되므로 별도 정의하지 않음 (JPA/Hibernate 자동 생성)
- UNIQUE 제약은 비즈니스 규칙을 DB 레벨에서 강제하기 위해 적용
- COMPOSITE 인덱스는 카디널리티가 높은 컬럼을 앞에 배치
- 성능 목표: API p95 < 300ms, QR 출석 p95 < 100ms (Redis 기반)

---

> **관련 문서**
> - → 01_프로젝트_계획서.md: 프로젝트 범위 및 도메인 개요
> - → 03_프로젝트_아키텍처_정의서.md: DB 논리 분리 및 서비스 구조
> - → 04_API_명세서.md: 각 엔티티에 대응하는 API 엔드포인트
