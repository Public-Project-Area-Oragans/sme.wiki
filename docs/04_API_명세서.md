# 4. API 명세서

> **프로젝트명**: StudyMate — 스터디 독서 모임 관리 도구
> **버전**: v2.1
> **작성일**: 2026-04-30
> **기술 스택**: Spring Boot 4 · Flutter · MySQL · Redis · Kafka

---

## 목차

1. [공통 규약](#1-공통-규약)
2. [인증 API](#2-인증-api)
3. [스터디 API](#3-스터디-api)
4. [일정 API](#4-일정-api)
5. [출석 API](#5-출석-api)
6. [디바이스 API](#6-디바이스-api)
7. [과제 API](#7-과제-api)
8. [벌금/정산 API](#8-벌금정산-api)
9. [신뢰 점수 API](#9-신뢰-점수-api)
10. [신고/관리자 API](#10-신고관리자-api)
11. [탈퇴 API](#11-탈퇴-api)
12. [푸시 토큰 API](#12-푸시-토큰-api)
13. [미정산 검증 API](#13-미정산-검증-api)

---

## 1. 공통 규약

### 1.1 Base URL

| 환경 | URL |
|------|-----|
| 개발 | `https://dev-api.studymate.kr/api/v1` |
| 스테이징 | `https://staging-api.studymate.kr/api/v1` |
| 운영 | `https://api.studymate.kr/api/v1` |

### 1.2 인증 방식

- **JWT Bearer Token**: `Authorization: Bearer {accessToken}`
- Access Token 유효기간: 1시간
- Refresh Token 유효기간: 14일
- 토큰 갱신: `POST /auth/refresh`

### 1.3 공통 응답 형식

**성공 응답**:
```json
{
  "success": true,
  "data": { ... },
  "message": null,
  "timestamp": "2026-04-30T12:00:00Z"
}
```

**페이지네이션 응답**:
```json
{
  "success": true,
  "data": {
    "content": [ ... ],
    "page": 0,
    "size": 20,
    "totalElements": 150,
    "totalPages": 8
  },
  "timestamp": "2026-04-30T12:00:00Z"
}
```

**에러 응답**:
```json
{
  "success": false,
  "data": null,
  "message": "에러 메시지",
  "errorCode": "STUDY_NOT_FOUND",
  "timestamp": "2026-04-30T12:00:00Z"
}
```

### 1.4 HTTP 상태 코드

| 코드 | 의미 | 사용처 |
|------|------|--------|
| 200 | OK | 조회, 수정 성공 |
| 201 | Created | 생성 성공 |
| 204 | No Content | 삭제 성공 |
| 400 | Bad Request | 요청 파라미터 오류 |
| 401 | Unauthorized | 인증 실패 / 토큰 만료 |
| 403 | Forbidden | 권한 없음 |
| 404 | Not Found | 리소스 없음 |
| 409 | Conflict | 중복/충돌 |
| 422 | Unprocessable Entity | 비즈니스 규칙 위반 |
| 429 | Too Many Requests | Rate Limit 초과 |
| 500 | Internal Server Error | 서버 오류 |

### 1.5 권한 역할 (Authorization)

| 약어 | 역할 | 설명 |
|------|------|------|
| `PUBLIC` | 비인증 | 로그인 불필요 |
| `USER` | 인증 사용자 | 로그인 필요 |
| `MEMBER` | 스터디 멤버 | 해당 스터디의 ACTIVE 멤버 |
| `MANAGER+` | 관리자 이상 | MANAGER 또는 OWNER |
| `OWNER` | 소유자 | 스터디 생성자 |
| `ADMIN` | 플랫폼 관리자 | 플랫폼 ADMIN 이상 |
| `SUPER_ADMIN` | 최고 관리자 | 플랫폼 SUPER_ADMIN |

### 1.6 공통 에러 코드

| 에러 코드 | HTTP | 설명 |
|-----------|------|------|
| `AUTH_TOKEN_EXPIRED` | 401 | 토큰 만료 |
| `AUTH_TOKEN_INVALID` | 401 | 유효하지 않은 토큰 |
| `AUTH_FORBIDDEN` | 403 | 권한 부족 |
| `RESOURCE_NOT_FOUND` | 404 | 리소스 미발견 |
| `VALIDATION_ERROR` | 400 | 입력값 검증 실패 |
| `RATE_LIMIT_EXCEEDED` | 429 | 요청 제한 초과 |
| `INTERNAL_ERROR` | 500 | 서버 내부 오류 |

---

## 2. 인증 API

| # | Method | Endpoint | 권한 | 설명 |
|---|--------|----------|------|------|
| A01 | POST | `/auth/login` | PUBLIC | 소셜 로그인 |
| A02 | POST | `/auth/refresh` | USER | 토큰 갱신 |
| A03 | POST | `/auth/logout` | USER | 로그아웃 |
| A04 | GET | `/auth/me` | USER | 내 정보 조회 |
| A05 | PUT | `/auth/me` | USER | 내 정보 수정 |
| A06 | PUT | `/auth/me/profile-image` | USER | 프로필 이미지 수정 |

### A01. 소셜 로그인

- **POST** `/auth/login`
- **권한**: PUBLIC

**Request Body**:
```json
{
  "provider": "KAKAO",
  "authorizationCode": "string",
  "idToken": "string (Apple 전용, 선택)"
}
```

**Response** (200):
```json
{
  "accessToken": "eyJ...",
  "refreshToken": "eyJ...",
  "expiresIn": 3600,
  "isNewUser": false,
  "user": {
    "id": 1,
    "email": "user@example.com",
    "nickname": "홍길동",
    "profileImageUrl": "https://...",
    "platformRole": "USER"
  }
}
```

### A02. 토큰 갱신

- **POST** `/auth/refresh`
- **권한**: USER

**Request Body**:
```json
{
  "refreshToken": "eyJ..."
}
```

**Response** (200):
```json
{
  "accessToken": "eyJ...",
  "refreshToken": "eyJ...",
  "expiresIn": 3600
}
```

---

## 3. 스터디 API

| # | Method | Endpoint | 권한 | 설명 |
|---|--------|----------|------|------|
| S01 | POST | `/studies` | USER | 스터디 생성 |
| S02 | GET | `/studies` | PUBLIC | 스터디 목록 조회 (검색) |
| S03 | GET | `/studies/{studyId}` | PUBLIC | 스터디 상세 조회 |
| S04 | PUT | `/studies/{studyId}` | OWNER | 스터디 수정 |
| S05 | DELETE | `/studies/{studyId}` | OWNER | 스터디 삭제 |
| S06 | POST | `/studies/{studyId}/join` | USER | 스터디 가입 신청 |
| S07 | POST | `/studies/{studyId}/join/invite` | USER | 초대 코드로 가입 |
| S08 | POST | `/studies/{studyId}/invite-code` | MANAGER+ | 초대 코드 생성 |
| S09 | GET | `/studies/{studyId}/members` | MEMBER | 멤버 목록 조회 |
| S10 | PUT | `/studies/{studyId}/members/{memberId}/role` | OWNER | 멤버 역할 변경 |
| S11 | PUT | `/studies/{studyId}/members/{memberId}/status` | MANAGER+ | 멤버 상태 변경 (승인/강퇴/차단) |
| S12 | DELETE | `/studies/{studyId}/members/me` | MEMBER | 스터디 탈퇴 |
| S13 | GET | `/studies/my` | USER | 내 스터디 목록 |
| S14 | PUT | `/studies/{studyId}/status` | OWNER | 스터디 상태 변경 |

### S01. 스터디 생성

- **POST** `/studies`
- **권한**: USER

**Request Body**:
```json
{
  "title": "알고리즘 스터디",
  "description": "매주 백준 5문제 풀기",
  "category": "ALGORITHM",
  "maxMembers": 8,
  "isPublic": true,
  "locationName": "강남역 스타벅스",
  "latitude": 37.4979,
  "longitude": 127.0276,
  "startDate": "2026-05-01",
  "endDate": "2026-07-31"
}
```

**Response** (201):
```json
{
  "id": 1,
  "title": "알고리즘 스터디",
  "status": "RECRUITING",
  "inviteCode": "A3B7K9M2",
  "inviteCodeExpiresAt": "2026-05-07T00:00:00Z"
}
```

### S07. 초대 코드로 가입

- **POST** `/studies/{studyId}/join/invite`
- **권한**: USER

**Request Body**:
```json
{
  "inviteCode": "A3B7K9M2"
}
```

**에러 코드**:

| 에러 코드 | 설명 |
|-----------|------|
| `INVITE_CODE_EXPIRED` | 초대 코드 만료 (7일 초과) |
| `INVITE_CODE_INVALID` | 유효하지 않은 초대 코드 |
| `STUDY_MEMBER_FULL` | 최대 인원 초과 |
| `ALREADY_MEMBER` | 이미 가입된 멤버 |
| `MEMBER_BANNED` | 차단된 사용자 |

---

## 4. 일정 API

| # | Method | Endpoint | 권한 | 설명 |
|---|--------|----------|------|------|
| SC01 | POST | `/studies/{studyId}/sessions` | MANAGER+ | 세션 생성 |
| SC02 | GET | `/studies/{studyId}/sessions` | MEMBER | 세션 목록 조회 |
| SC03 | GET | `/studies/{studyId}/sessions/{sessionId}` | MEMBER | 세션 상세 조회 |
| SC04 | PUT | `/studies/{studyId}/sessions/{sessionId}` | MANAGER+ | 세션 수정 |
| SC05 | DELETE | `/studies/{studyId}/sessions/{sessionId}` | MANAGER+ | 세션 삭제 |
| SC06 | POST | `/studies/{studyId}/schedule-votes` | MANAGER+ | 일정 투표 생성 |
| SC07 | GET | `/studies/{studyId}/schedule-votes` | MEMBER | 투표 목록 |
| SC08 | POST | `/studies/{studyId}/schedule-votes/{voteId}/respond` | MEMBER | 투표 응답 |
| SC09 | PUT | `/studies/{studyId}/schedule-votes/{voteId}/confirm` | MANAGER+ | 투표 확정 |
| SC10 | GET | `/studies/{studyId}/curriculum` | MEMBER | 커리큘럼 조회 |
| SC11 | POST | `/studies/{studyId}/curriculum` | MANAGER+ | 커리큘럼 생성 |
| SC12 | PUT | `/studies/{studyId}/curriculum/weeks/{weekId}` | MANAGER+ | 주차 수정 |

---

## 5. 출석 API

| # | Method | Endpoint | 권한 | 설명 |
|---|--------|----------|------|------|
| AT01 | POST | `/studies/{studyId}/sessions/{sessionId}/attendance/qr` | MANAGER+ | QR 코드 생성 |
| AT02 | GET | `/studies/{studyId}/sessions/{sessionId}/attendance/qr` | MANAGER+ | 현재 QR 조회 |
| AT03 | POST | `/studies/{studyId}/sessions/{sessionId}/attendance/check` | MEMBER | 출석 체크 (QR 스캔) |
| AT04 | GET | `/studies/{studyId}/sessions/{sessionId}/attendance` | MEMBER | 세션 출석 현황 |
| AT05 | PUT | `/studies/{studyId}/sessions/{sessionId}/attendance/{attendanceId}` | MANAGER+ | 출석 상태 수동 변경 |
| AT06 | GET | `/studies/{studyId}/attendance/summary` | MEMBER | 출석 통계 요약 |
| AT07 | GET | `/studies/{studyId}/attendance/sse` | MEMBER | SSE 구독 (실시간 출석) |
| AT08 | POST | `/studies/{studyId}/sessions/{sessionId}/attendance/excuse` | MEMBER | 사전 불참 신고 |

### AT03. 출석 체크 (QR 스캔)

- **POST** `/studies/{studyId}/sessions/{sessionId}/attendance/check`
- **권한**: MEMBER
- **응답 시간 목표**: < 100ms (Redis 검증)

**Request Body**:
```json
{
  "qrData": "encrypted-qr-payload",
  "latitude": 37.4979,
  "longitude": 127.0276,
  "deviceFingerprint": "device-unique-id",
  "isMockLocation": false
}
```

**Response** (200):
```json
{
  "attendanceId": 1,
  "status": "PRESENT",
  "checkedAt": "2026-04-30T14:00:05Z",
  "distanceMeters": 45.2,
  "isOptimistic": true
}
```

**에러 코드**:

| 에러 코드 | 설명 |
|-----------|------|
| `QR_EXPIRED` | QR 코드 만료 (30초 초과) |
| `QR_INVALID` | 유효하지 않은 QR 데이터 |
| `GPS_OUT_OF_RANGE` | GPS 범위 초과 (200m) |
| `MOCK_LOCATION_DETECTED` | GPS 조작 탐지 |
| `DEVICE_MISMATCH` | 등록되지 않은 디바이스 |
| `ALREADY_CHECKED` | 이미 출석 완료 |
| `SESSION_NOT_ACTIVE` | 세션 미시작/종료 |

→ 03_프로젝트_아키텍처_정의서.md Optimistic UI 설계 참조

---

## 6. 디바이스 API

| # | Method | Endpoint | 권한 | 설명 |
|---|--------|----------|------|------|
| D01 | POST | `/devices` | USER | 디바이스 등록 |
| D02 | GET | `/devices` | USER | 내 디바이스 목록 |
| D03 | DELETE | `/devices/{deviceId}` | USER | 디바이스 삭제 |
| D04 | PUT | `/devices/{deviceId}` | USER | 디바이스 정보 수정 |

### D01. 디바이스 등록

- **POST** `/devices`
- **권한**: USER

**Request Body**:
```json
{
  "deviceFingerprint": "device-unique-id",
  "deviceModel": "Galaxy S24",
  "osType": "ANDROID",
  "osVersion": "15.0",
  "appVersion": "2.1.0"
}
```

→ 02_ERD_문서.md `auth_device_info` 테이블 참조

---

## 7. 과제 API

| # | Method | Endpoint | 권한 | 설명 |
|---|--------|----------|------|------|
| AS01 | POST | `/studies/{studyId}/assignments` | MANAGER+ | 과제 생성 |
| AS02 | GET | `/studies/{studyId}/assignments` | MEMBER | 과제 목록 |
| AS03 | GET | `/studies/{studyId}/assignments/{assignmentId}` | MEMBER | 과제 상세 |
| AS04 | PUT | `/studies/{studyId}/assignments/{assignmentId}` | MANAGER+ | 과제 수정 |
| AS05 | DELETE | `/studies/{studyId}/assignments/{assignmentId}` | MANAGER+ | 과제 삭제 |
| AS06 | POST | `/studies/{studyId}/assignments/{assignmentId}/submissions` | MEMBER | 과제 제출 |
| AS07 | GET | `/studies/{studyId}/assignments/{assignmentId}/submissions` | MEMBER | 제출물 목록 |
| AS08 | GET | `/studies/{studyId}/assignments/{assignmentId}/submissions/{submissionId}` | MEMBER | 제출물 상세 |
| AS09 | PUT | `/studies/{studyId}/assignments/{assignmentId}/submissions/{submissionId}/excellent` | MANAGER+ | 우수 과제 선정 |
| AS10 | POST | `/studies/{studyId}/assignments/{assignmentId}/submissions/{submissionId}/comments` | MEMBER | 피드백 댓글 |
| AS11 | POST | `/studies/{studyId}/assignments/{assignmentId}/submissions/{submissionId}/reactions` | MEMBER | 리액션 |
| AS12 | POST | `/studies/{studyId}/assignments/{assignmentId}/upload-url` | MEMBER | Presigned URL 요청 |

### AS06. 과제 제출

- **POST** `/studies/{studyId}/assignments/{assignmentId}/submissions`
- **권한**: MEMBER

**Request Body** (TEXT 타입):
```json
{
  "content": "과제 답안 텍스트..."
}
```

**Request Body** (FILE 타입):
```json
{
  "fileUrl": "https://storage.studymate.kr/...",
  "fileName": "report.pdf",
  "fileSize": 1048576
}
```

**Request Body** (LINK 타입):
```json
{
  "linkUrl": "https://github.com/user/repo"
}
```

### AS12. Presigned URL 요청

- **POST** `/studies/{studyId}/assignments/{assignmentId}/upload-url`
- **권한**: MEMBER

**Request Body**:
```json
{
  "fileName": "report.pdf",
  "contentType": "application/pdf",
  "fileSize": 1048576
}
```

**Response** (200):
```json
{
  "uploadUrl": "https://storage.studymate.kr/...?X-Amz-Signature=...",
  "fileKey": "assignments/1/submissions/uuid/report.pdf",
  "expiresIn": 3600
}
```

→ 03_프로젝트_아키텍처_정의서.md ClamAV 연동 참조

---

## 8. 벌금/정산 API

| # | Method | Endpoint | 권한 | 설명 |
|---|--------|----------|------|------|
| P01 | POST | `/studies/{studyId}/penalty-rules` | MANAGER+ | 벌금 규칙 생성 |
| P02 | GET | `/studies/{studyId}/penalty-rules` | MEMBER | 벌금 규칙 목록 |
| P03 | PUT | `/studies/{studyId}/penalty-rules/{ruleId}` | MANAGER+ | 벌금 규칙 수정 |
| P04 | DELETE | `/studies/{studyId}/penalty-rules/{ruleId}` | MANAGER+ | 벌금 규칙 비활성화 |
| P05 | POST | `/studies/{studyId}/penalties` | MANAGER+ | 수동 벌금 부과 |
| P06 | GET | `/studies/{studyId}/penalties` | MEMBER | 벌금 이력 조회 |
| P07 | GET | `/studies/{studyId}/penalties/me` | MEMBER | 내 벌금 이력 |
| P08 | POST | `/studies/{studyId}/penalties/{penaltyId}/cancel` | MANAGER+ | 벌금 취소 |
| P09 | POST | `/studies/{studyId}/penalties/{penaltyId}/exempt` | MANAGER+ | 벌금 면제 |
| P10 | GET | `/studies/{studyId}/penalties/summary` | MEMBER | 벌금 통계 요약 |
| P11 | GET | `/studies/{studyId}/penalties/sse` | MEMBER | SSE 구독 (실시간 벌금) |
| P12 | POST | `/studies/{studyId}/settlements` | MANAGER+ | 정산 생성 |
| P13 | GET | `/studies/{studyId}/settlements` | MEMBER | 정산 목록 |
| P14 | GET | `/studies/{studyId}/settlements/{settlementId}` | MEMBER | 정산 상세 |
| P15 | PUT | `/studies/{studyId}/settlements/{settlementId}/request` | MANAGER+ | 정산 요청 |
| P16 | PUT | `/studies/{studyId}/settlements/{settlementId}/details/{detailId}/pay` | MEMBER | 개인 정산 완료 |
| P17 | GET | `/studies/{studyId}/settlements/sse` | MEMBER | SSE 구독 (실시간 정산) |

### P05. 수동 벌금 부과

- **POST** `/studies/{studyId}/penalties`
- **권한**: MANAGER+
- **Event Sourcing**: PenaltyLog에 IMPOSED 이벤트 불변 기록

**Request Body**:
```json
{
  "userId": 5,
  "ruleId": 3,
  "sessionId": 10,
  "amount": 5000,
  "reason": "2회 연속 지각"
}
```

**Response** (201):
```json
{
  "id": 42,
  "eventType": "IMPOSED",
  "amount": 5000,
  "userId": 5,
  "imposedBy": 1,
  "createdAt": "2026-04-30T14:30:00Z"
}
```

### P15. 정산 요청

- **PUT** `/studies/{studyId}/settlements/{settlementId}/request`
- **권한**: MANAGER+
- **동작**: CREATED → REQUESTED 상태 전이, 딥링크 생성, 알림 발송

**Request Body**:
```json
{
  "paymentMethod": "KAKAO_PAY",
  "message": "4월 벌금 정산 요청합니다."
}
```

---

## 9. 신뢰 점수 API

| # | Method | Endpoint | 권한 | 설명 |
|---|--------|----------|------|------|
| TR01 | GET | `/users/{userId}/trust-score` | USER | 사용자 신뢰 점수 조회 |
| TR02 | GET | `/users/me/trust-score` | USER | 내 신뢰 점수 조회 |
| TR03 | GET | `/users/me/trust-score/history` | USER | 점수 변동 이력 |
| TR04 | GET | `/studies/{studyId}/members/trust-scores` | MEMBER | 스터디 멤버 점수 목록 |
| TR05 | POST | `/admin/trust-scores/recalculate` | ADMIN | 전체 점수 재산출 (관리자) |

### TR01. 사용자 신뢰 점수 조회

- **GET** `/users/{userId}/trust-score`
- **권한**: USER

**Response** (200):
```json
{
  "userId": 1,
  "totalScore": 87.5,
  "grade": "A",
  "breakdown": {
    "attendanceRate": 92.0,
    "assignmentRate": 85.0,
    "lateRate": 8.0,
    "excellentCount": 3,
    "noShowCount": 1,
    "unpaidAmount": 0
  },
  "calculatedAt": "2026-04-30T00:00:00Z"
}
```

→ 01_프로젝트_계획서.md 신뢰 점수 가중치 참조

---

## 10. 신고/관리자 API

| # | Method | Endpoint | 권한 | 설명 |
|---|--------|----------|------|------|
| R01 | POST | `/reports` | USER | 신고 접수 |
| R02 | GET | `/reports/my` | USER | 내 신고 목록 |
| R03 | GET | `/admin/reports` | ADMIN | 전체 신고 목록 |
| R04 | GET | `/admin/reports/{reportId}` | ADMIN | 신고 상세 |
| R05 | PUT | `/admin/reports/{reportId}/resolve` | ADMIN | 신고 처리 |
| R06 | PUT | `/admin/reports/{reportId}/dismiss` | ADMIN | 신고 기각 |
| R07 | GET | `/admin/users` | ADMIN | 사용자 목록 (관리자) |
| R08 | PUT | `/admin/users/{userId}/suspend` | ADMIN | 사용자 정지 |
| R09 | PUT | `/admin/users/{userId}/unsuspend` | ADMIN | 사용자 정지 해제 |
| R10 | GET | `/admin/statistics` | ADMIN | 통계 대시보드 |
| R11 | GET | `/admin/studies` | ADMIN | 전체 스터디 목록 (관리자) |

### R01. 신고 접수

- **POST** `/reports`
- **권한**: USER

**Request Body**:
```json
{
  "reportedUserId": 10,
  "studyId": 5,
  "type": "USER",
  "targetId": 10,
  "reason": "HARASSMENT",
  "description": "반복적인 비방 메시지..."
}
```

---

## 11. 탈퇴 API

| # | Method | Endpoint | 권한 | 설명 |
|---|--------|----------|------|------|
| W01 | POST | `/auth/withdrawal` | USER | 탈퇴 요청 |
| W02 | GET | `/auth/withdrawal/status` | USER | 탈퇴 요청 상태 조회 |
| W03 | POST | `/auth/withdrawal/cancel` | USER | 탈퇴 요청 취소 |

### W01. 탈퇴 요청

- **POST** `/auth/withdrawal`
- **권한**: USER
- **선행 조건**: 미정산 금액 0원 (→ 13. 미정산 검증 API)

**Request Body**:
```json
{
  "reason": "더 이상 사용하지 않음"
}
```

**Response** (200):
```json
{
  "requestId": 1,
  "status": "REQUESTED",
  "scheduledDeleteAt": "2026-05-30T00:00:00Z"
}
```

**에러 코드**:

| 에러 코드 | 설명 |
|-----------|------|
| `UNPAID_BALANCE_EXISTS` | 미정산 금액 존재 |
| `ACTIVE_STUDY_OWNER` | 운영 중인 스터디 소유자 |

---

## 12. 푸시 토큰 API

| # | Method | Endpoint | 권한 | 설명 |
|---|--------|----------|------|------|
| PT01 | POST | `/push-tokens` | USER | 푸시 토큰 등록 |
| PT02 | DELETE | `/push-tokens/{tokenId}` | USER | 푸시 토큰 삭제 |
| PT03 | PUT | `/push-tokens/{tokenId}/activate` | USER | 푸시 토큰 활성화 |
| PT04 | PUT | `/push-tokens/{tokenId}/deactivate` | USER | 푸시 토큰 비활성화 |
| PT05 | GET | `/users/me/notification-settings` | USER | 알림 설정 조회 |
| PT06 | PUT | `/users/me/notification-settings` | USER | 알림 설정 수정 |

### PT06. 알림 설정 수정

- **PUT** `/users/me/notification-settings`
- **권한**: USER

**Request Body**:
```json
{
  "attendanceAlert": true,
  "assignmentAlert": true,
  "penaltyAlert": true,
  "settlementAlert": true,
  "studyNotice": true,
  "digestMode": false,
  "doNotDisturbStart": "23:00",
  "doNotDisturbEnd": "07:00"
}
```

---

## 13. 미정산 검증 API

| # | Method | Endpoint | 권한 | 설명 |
|---|--------|----------|------|------|
| UV01 | GET | `/users/me/unpaid-check` | USER | 내 미정산 금액 확인 |
| UV02 | GET | `/studies/{studyId}/members/{userId}/unpaid-check` | MANAGER+ | 멤버 미정산 확인 |
| UV03 | POST | `/studies/{studyId}/leave-check` | MEMBER | 탈퇴 전 미정산 검증 |

### UV01. 내 미정산 금액 확인

- **GET** `/users/me/unpaid-check`
- **권한**: USER

**Response** (200):
```json
{
  "totalUnpaidAmount": 15000,
  "studies": [
    {
      "studyId": 1,
      "studyTitle": "알고리즘 스터디",
      "unpaidAmount": 10000,
      "pendingSettlements": 2
    },
    {
      "studyId": 3,
      "studyTitle": "영어 스터디",
      "unpaidAmount": 5000,
      "pendingSettlements": 1
    }
  ],
  "canWithdraw": false
}
```

### UV03. 탈퇴 전 미정산 검증

- **POST** `/studies/{studyId}/leave-check`
- **권한**: MEMBER
- **용도**: 스터디 탈퇴 또는 계정 탈퇴 전 미정산 금액 검증

**Response** (200):
```json
{
  "canLeave": false,
  "unpaidAmount": 10000,
  "pendingSettlements": [
    {
      "settlementId": 5,
      "title": "4월 벌금 정산",
      "amount": 5000,
      "status": "REQUESTED"
    }
  ],
  "message": "미정산 금액이 있어 탈퇴할 수 없습니다."
}
```

---

## API 총 개수 요약

| 도메인 | API 수 |
|--------|--------|
| 인증 | 6 |
| 스터디 | 14 |
| 일정 | 12 |
| 출석 | 8 |
| 디바이스 | 4 |
| 과제 | 12 |
| 벌금/정산 | 17 |
| 신뢰 점수 | 5 |
| 신고/관리자 | 11 |
| 탈퇴 | 3 |
| 푸시 토큰 | 6 |
| 미정산 검증 | 3 |
| **합계** | **101** |

---

> **관련 문서**
> - → 01_프로젝트_계획서.md: 프로젝트 범위 및 도메인 개요
> - → 02_ERD_문서.md: 각 API가 접근하는 엔티티 정의
> - → 03_프로젝트_아키텍처_정의서.md: 인증 체계 및 시스템 구조
> - → 05_화면_흐름_시퀀스_다이어그램.md: API 호출을 포함한 유저 플로우
> - → 06_화면_기능_정의서.md: 각 화면에서 호출하는 API 매핑
