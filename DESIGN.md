# Design System - StudyMate

## Product Context
- **What this is:** 스터디/독서모임의 전 과정(모집, 일정, 출석, 과제, 벌금정산)을 하나의 플랫폼에서 관리하는 올인원 도구
- **Who it's for:** 대학생, 취준생 (스터디 리더 + 참가자)
- **Space/industry:** 교육/학습 커뮤니티, 스터디 관리
- **Project type:** 모바일 앱 (Flutter, Android/iOS) + Web + 관리자 대시보드
- **Memorable thing:** "진지한 소프트웨어. 장난감이 아니다."

## Aesthetic Direction
- **Direction:** Structured Academic
- **Decoration level:** Minimal
- **Mood:** 학술적 진지함. 노트북과 수첩 같은 정돈함. 데이터가 전면에 나오고, 색상은 의미 있는 곳에만 쓰인다. 파스텔 교육앱과 정반대.
- **Differentiation:** 교육 앱 시장이 보라/초록/파스텔로 수렴할 때, StudyMate는 Ink Blue 단일 액센트 + 데이터 중심 UI로 즉시 구별된다.

## Typography
- **Display/Hero:** Pretendard Variable (700) - 한글 네이티브 지원, 깔끔한 지오메트릭 산세리프
- **Body:** Pretendard Variable (400) - 가독성 높은 본문
- **UI/Labels:** Pretendard Variable (500/600) - 인터페이스 요소
- **Data/Tables:** Geist Mono (tabular-nums) - 숫자, 금액, 비율, 시간 표시
- **Code:** Geist Mono - 기술적 데이터
- **Loading:** Pretendard: cdn.jsdelivr.net (variable subset), Geist Mono: Google Fonts
- **Scale:**
  - Display: 48px / 700 / -1px tracking
  - H1: 28px / 600 / -0.5px tracking
  - H2: 22px / 600
  - H3: 18px / 600
  - Body: 16px / 400 / 1.7 line-height
  - Caption: 13px / 400
  - Label: 12px / 500 / uppercase tracking 1.5px (섹션 타이틀)
  - Data: Geist Mono / 14-32px / tabular-nums

## Color
- **Approach:** Restrained (단일 액센트 + 뉴트럴)
- **Primary:** `#1B4965` (Ink Blue) - 잉크 블루. 공식 노트북의 잉크 같은 진한 남색. 인터랙티브 요소, 핵심 데이터 강조에만 사용.
- **Primary Light:** `#2D6A8F` - 호버/포커스 상태
- **Primary Faint:** `#E8F0F5` - 배지, 선택 상태 배경
- **Neutrals:** Cool gray 계열
  - `#FFFFFF` - Background
  - `#F8F9FA` - Surface
  - `#F1F3F5` - Surface 2
  - `#E9ECEF` - Border
  - `#9CA3AF` - Muted text
  - `#6B7280` - Secondary text
  - `#1A1A2E` - Primary text
- **Semantic:**
  - Success: `#059669` (출석 완료, 정산 완료)
  - Warning: `#D97706` (지각, 마감 임박)
  - Error: `#DC2626` (결석, 미정산, GPS 범위 초과)
  - Info: `#1B4965` (정보 알림)
- **Dark mode strategy:**
  - Background: `#0F1117`
  - Surface: `#1A1D27`
  - Primary text: `#E0E2E8` (off-white, 순백 아님)
  - Ink Blue desaturated: `#4A9CC7`
  - CSS `color-scheme: dark` 적용

## Spacing
- **Base unit:** 8px
- **Density:** Comfortable
- **Scale:**
  - 2xs: 2px
  - xs: 4px
  - sm: 8px
  - md: 16px
  - lg: 24px
  - xl: 32px
  - 2xl: 48px
  - 3xl: 64px

## Layout
- **Approach:** Grid-disciplined
- **Grid:** Mobile 4col / Tablet 8col / Desktop 12col
- **Max content width:** 1200px
- **Border radius:**
  - sm: 6px (버튼, 인풋)
  - md: 10px (카드, 드롭다운)
  - lg: 14px (모달, 다이얼로그)
  - full: 9999px (배지, 태그)
- **Touch targets:** 최소 44px (모바일 필수)
- **Bottom nav:** 5탭 (홈/검색/생성/알림/MY)

## Motion
- **Approach:** Minimal-functional
- **Easing:**
  - Enter: ease-out (요소 등장)
  - Exit: ease-in (요소 퇴장)
  - Move: ease-in-out (위치 이동)
- **Duration:**
  - Micro: 50-100ms (버튼 active)
  - Short: 150-250ms (호버, 토글)
  - Medium: 250-400ms (카드 확장, 모달)
  - Long: 400-700ms (페이지 전환)
- **Animated properties:** transform, opacity만 (layout property 금지)
- **prefers-reduced-motion 준수**
- **핵심 애니메이션:**
  - 출석 확인: 체크 아이콘 스케일 애니메이션 (0.8 -> 1.0, 200ms)
  - 벌금 부과: 금액 카운트업 (300ms)
  - QR 갱신: 페이드 전환 (150ms)

## Decisions Log
| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-05-01 | 디자인 시스템 생성 | /design-consultation으로 생성. Structured Academic 방향, Ink Blue 단일 액센트. 경쟁 앱(뜨끔, 스터디모아, 스프)의 파스텔 톤과 차별화. StockPilot(Deep Green), DevPath(Cobalt Blue)와도 의도적 구분. |
| 2026-05-01 | Pretendard Variable 선택 | 한글 네이티브 지원 필수. Pretendard는 한국에서 널리 쓰이지만, 데이터 중심 UI + Ink Blue 조합으로 독자적 느낌 확보. |
| 2026-05-01 | 데이터 중심 UI | 출석률, 벌금, 신뢰점수 등 수치가 전면에 나오는 디자인. '사람 중심'이 아닌 '수치 중심'. 운영자가 대시보드만 보고 상황 파악 가능. |
