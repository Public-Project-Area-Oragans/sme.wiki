# 09. Git 규칙 정의서

> **프로젝트명**: StudyMate — 스터디 독서 모임 관리 도구
> **버전**: v2.1
> **작성일**: 2026-04-30
> **기술 스택**: Spring Boot 4 · Flutter · MySQL · Redis · Kafka

---

## 1. 문서 개요

본 문서는 StudyMate 프로젝트의 Git 브랜치 전략, 커밋 컨벤션, PR 규칙, 릴리즈/태깅 정책을 정의한다.
모든 팀원은 본 규칙을 준수하여 코드 이력의 일관성과 추적 가능성을 확보한다.

→ 12_코드_리뷰_규칙.md PR 리뷰 프로세스 참조

---

## 2. 브랜치 전략

### 2.1 GitHub Flow

StudyMate는 **GitHub Flow** 전략을 채택한다. `main` 브랜치는 항상 배포 가능한 상태를 유지한다.

```
main (항상 배포 가능)
 ├── feature/ATT-001-qr-attendance
 ├── bugfix/STUDY-042-search-filter-error
 ├── hotfix/AUTH-099-token-refresh-crash
 └── release/v2.1.0
```

### 2.2 브랜치 명명 규칙

| 접두사 | 용도 | 예시 |
|--------|------|------|
| `feature/` | 새로운 기능 개발 | `feature/ATT-001-qr-attendance` |
| `bugfix/` | 버그 수정 | `bugfix/STUDY-042-search-filter` |
| `hotfix/` | 운영 긴급 수정 | `hotfix/AUTH-099-token-crash` |
| `release/` | 릴리즈 준비 | `release/v2.1.0` |

**명명 규칙**: `{접두사}/{이슈번호}-{간결한-설명}`

- 영문 소문자와 하이픈(`-`)만 사용
- 이슈 번호는 GitHub Issue 또는 Jira 티켓 번호
- 설명은 2~4단어로 간결하게 작성

### 2.3 브랜치 생명주기

1. `main`에서 새 브랜치를 생성한다
2. 기능을 개발하고 커밋한다
3. PR을 생성하고 리뷰를 받는다
4. CI 통과 + 1명 이상 승인 후 `main`에 머지한다
5. 머지된 브랜치는 삭제한다

### 2.4 보호 규칙

| 규칙 | 설정 |
|------|------|
| `main` 직접 push 금지 | 활성화 |
| PR 필수 | 활성화 |
| CI 통과 필수 | 활성화 |
| 최소 리뷰어 승인 수 | 1명 |
| 강제 push 금지 | 활성화 |
| 브랜치 삭제 (머지 후) | 자동 |

---

## 3. 커밋 컨벤션

### 3.1 Conventional Commits

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### 3.2 Type 목록

| Type | 용도 | 예시 |
|------|------|------|
| `feat` | 새로운 기능 추가 | `feat(auth): add Kakao OAuth login` |
| `fix` | 버그 수정 | `fix(att): resolve QR expiration timing issue` |
| `docs` | 문서 수정 | `docs: update API specification` |
| `refactor` | 리팩토링 (기능 변경 없음) | `refactor(study): extract search logic to service` |
| `test` | 테스트 추가/수정 | `test(penalty): add unit tests for fee calculation` |
| `chore` | 빌드/설정 변경 | `chore: update Gradle dependencies` |
| `style` | 코드 스타일 (포맷팅 등) | `style: apply Checkstyle rules` |
| `perf` | 성능 개선 | `perf(study): add index for search query` |

### 3.3 Scope

Scope는 영역 약어를 사용한다: `auth`, `study`, `sched`, `att`, `assign`, `penalty`, `score`, `curr`, `comm`, `noti`, `admin`, `infra`, `ci`

### 3.4 커밋 메시지 규칙

| 규칙 | 내용 |
|------|------|
| 제목 길이 | 최대 72자 |
| 제목 시제 | 명령형 현재 시제 (Add, Fix, Update) |
| 제목 끝 마침표 | 금지 |
| 본문 | 72자 줄 바꿈, "왜"에 집중 |
| Footer | `Closes #123`, `BREAKING CHANGE:` 등 |

### 3.5 커밋 메시지 예시

```
feat(att): add QR code generation with 30s TTL

Redis를 사용하여 30초마다 갱신되는 QR 코드를 생성한다.
캡처 공유를 통한 대리 출석을 방지하기 위함이다.

Closes #45
```

```
fix(penalty): correct fee calculation for partial attendance

지각 시 벌금이 결석 금액으로 잘못 계산되던 문제를 수정한다.
Event Sourcing 이벤트 타입 매핑 오류가 원인이었다.

Closes #78
```

---

## 4. PR(Pull Request) 규칙

### 4.1 PR 제목

```
[{Type}] {간결한 설명} (#{이슈번호})
```

예: `[feat] QR 출석 체크 기능 구현 (#45)`

### 4.2 PR 본문 템플릿

```markdown
## 변경 사항
- 변경 내용을 간결하게 기술

## 관련 이슈
- Closes #{이슈번호}

## 변경 유형
- [ ] 새로운 기능 (feat)
- [ ] 버그 수정 (fix)
- [ ] 리팩토링 (refactor)
- [ ] 기타: ___

## 테스트
- [ ] 단위 테스트 추가/수정
- [ ] 통합 테스트 추가/수정
- [ ] 수동 테스트 완료

## 체크리스트
- [ ] 코드 스타일 가이드 준수
- [ ] 자체 코드 리뷰 완료
- [ ] 문서 업데이트 (필요 시)
- [ ] 마이그레이션 스크립트 포함 (필요 시)
```

### 4.3 머지 조건

| 조건 | 필수 여부 |
|------|----------|
| CI 파이프라인 통과 | 필수 |
| 최소 1명 리뷰어 승인 (Approve) | 필수 |
| 모든 리뷰 코멘트 해결 (Resolved) | 필수 |
| 충돌 해결 | 필수 |
| 커버리지 기준 충족 | 필수 (→ 11_테스트_전략서.md 참조) |

### 4.4 머지 전략

- **Squash and Merge**: feature/bugfix 브랜치 → main
- **Merge Commit**: release 브랜치 → main (이력 보존)

### 4.5 PR 크기 가이드

| 크기 | 변경 라인 수 | 권장 |
|------|-------------|------|
| S | ~100 lines | 적극 권장 |
| M | ~300 lines | 권장 |
| L | ~500 lines | 분할 검토 |
| XL | 500+ lines | 반드시 분할 |

---

## 5. 릴리즈 및 태깅

### 5.1 Semantic Versioning

```
v{MAJOR}.{MINOR}.{PATCH}
```

| 구분 | 변경 기준 | 예시 |
|------|----------|------|
| MAJOR | 하위 호환성 깨지는 변경 | v2.0.0 → v3.0.0 |
| MINOR | 하위 호환 가능한 기능 추가 | v2.1.0 → v2.2.0 |
| PATCH | 버그 수정 | v2.1.0 → v2.1.1 |

### 5.2 릴리즈 프로세스

1. `release/v{버전}` 브랜치를 `main`에서 생성한다
2. 버전 번호를 업데이트한다 (build.gradle, pubspec.yaml)
3. CHANGELOG.md를 작성한다
4. QA 테스트를 수행한다
5. `main`에 머지한다
6. Git 태그를 생성한다: `git tag -a v{버전} -m "Release v{버전}"`
7. GitHub Release를 생성한다 (CHANGELOG 내용 포함)

### 5.3 CHANGELOG 형식

```markdown
## [v2.1.0] - 2026-04-30

### Added
- QR 출석 체크 기능 (#45)
- 신뢰 점수 산출 로직 (#52)

### Fixed
- 스터디 검색 필터 오류 (#42)

### Changed
- 벌금 정산 UI 개선 (#60)
```

---

## 6. Git Hooks

| Hook | 동작 | 도구 |
|------|------|------|
| `pre-commit` | 코드 포맷팅, Lint 검사 | Checkstyle, ktlint |
| `commit-msg` | 커밋 메시지 형식 검증 | commitlint |
| `pre-push` | 단위 테스트 실행 | JUnit 5 |

Git Hook 관리는 **Husky** (Flutter) 또는 **pre-commit framework** (Spring Boot)를 사용한다.

---

## 7. .gitignore 필수 항목

```gitignore
# IDE
.idea/
.vscode/
*.iml

# Build
build/
target/
.gradle/

# Environment
.env
.env.*
!.env.example

# OS
.DS_Store
Thumbs.db

# Flutter
.dart_tool/
.packages

# Generated
*.g.dart
*.freezed.dart
```

---

## 8. 변경 이력

| 버전 | 날짜 | 작성자 | 변경 내용 |
|------|------|--------|----------|
| v2.1 | 2026-04-30 | StudyMate 팀 | 초기 작성 |
