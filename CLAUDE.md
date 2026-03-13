# CLAUDE.md - GATE10 협찬관리 앱

## 프로젝트 개요

**GATE10 협찬관리**는 연예인 협찬 물류를 관리하는 모바일 전용 PWA(Progressive Web App)입니다. 주요 기능은 다음과 같습니다:

- 협찬 픽업 등록 (연예인, 담당자, 제품 정보)
- AI 기반 사진 인식으로 제품 자동 식별 및 카카오톡 캡처 텍스트 추출
- 협찬 중/반납 완료 상태 추적
- 브랜드별 실시간 재고 현황 관리
- 반납 예정일 모니터링

**UI 언어:** 한국어

## 기술 스택

| 구분 | 내용 |
|------|------|
| 구조 | 단일 파일 (`index.html`, ~858줄) |
| 프런트엔드 | 순수 HTML5 / CSS3 / Vanilla JavaScript |
| 프레임워크 | 없음 (프레임워크 미사용) |
| 빌드 도구 | 없음 (빌드 과정 불필요, 정적 파일 그대로 서빙) |
| 패키지 매니저 | 없음 (`package.json` 없음) |
| 외부 의존성 | Google Fonts CDN (Bebas Neue, Noto Sans KR) |
| AI API | Anthropic Claude API (`claude-sonnet-4-20250514` 모델, Vision 기능) |
| PWA | 인라인 Web Manifest, 설치 배너 (Android/iOS 지원) |

## 파일 구조

```
gate10/
├── CLAUDE.md          # 이 문서
└── index.html         # 전체 애플리케이션 (HTML + CSS + JS 단일 파일)
```

별도의 디렉토리나 모듈 분리 없이 `index.html` 하나로 모든 기능이 동작합니다.

## 코드 구조 (index.html 내부)

### HTML 섹션 (1~442줄)

```
<head>
├── 메타 태그 (PWA, 모바일 최적화)
├── <style> (CSS 변수, 레이아웃, 컴포넌트 스타일)
└── <script> (PWA Manifest 인라인 생성)

<body>
├── #installBanner     — PWA 설치 안내 배너
├── #app               — 앱 셸
│   ├── .header        — 로고 + 날짜
│   ├── .content       — 스크롤 영역
│   │   ├── #sec-home  — 홈 (통계 + 오늘 픽업)
│   │   ├── #sec-scan  — 사진 등록 (카메라 + AI 분석 + 등록 폼)
│   │   ├── #sec-list  — 협찬 리스트 (검색 + 전체 목록)
│   │   └── #sec-inv   — 재고 현황
│   └── <nav>          — 하단 네비게이션 (4탭)
├── #returnModal       — 반납 확인 모달
└── #toast             — 토스트 알림
```

### JavaScript 섹션 (446~856줄)

#### 데이터 저장소 (448~480줄)
- `INVENTORY` — 브랜드별 제품 카탈로그 (DAPHNE.LAB 8개, CRANK 9개)
- `pickups` — 협찬 기록 배열 (상태: `"out"` / `"returned"`)
- `nextId` — 자동 증가 ID
- `pendingReturnId` — 반납 모달 대상 ID
- `scannedProduct` — AI 선택 후보

#### 주요 함수

| 함수명 | 위치 | 역할 |
|--------|------|------|
| `setDate()` | 489줄 | 헤더 날짜 표시 |
| `showSection(id, btn)` | 497줄 | 탭 네비게이션 전환 |
| `renderHome()` | 508줄 | 홈 통계 + 오늘 픽업 렌더링 |
| `pickupCardHTML(p)` | 527줄 | 픽업 카드 HTML 생성 |
| `renderList()` | 555줄 | 검색/필터 적용 전체 리스트 |
| `renderInventory()` | 576줄 | 브랜드별 재고 현황 표시 |
| `handlePhoto(input)` | 599줄 | 파일 입력 → base64 변환 |
| `analyzePhoto(base64)` | 613줄 | Claude API로 이미지 분석 요청 |
| `showCandidates(r)` | 661줄 | AI 후보 결과 표시 (최대 3개) |
| `selectCandidate(idx)` | 700줄 | 후보 선택 → 폼 자동완성 |
| `savePickup()` | 734줄 | 픽업 기록 저장 |
| `openReturnModal(id)` | 773줄 | 반납 확인 모달 열기 |
| `confirmReturn()` | 792줄 | 반납 처리 (상태 → `"returned"`) |
| `showToast(msg, isError)` | 805줄 | 토스트 알림 표시 |

#### PWA 설치 로직 (814~856줄)
- `beforeinstallprompt` 이벤트로 Android 설치 프롬프트 캐치
- iOS 감지 후 수동 설치 안내 표시

## 데이터 모델

### 재고 아이템 (INVENTORY)
```javascript
{
  code: "DP46",        // 품번
  name: "버클 롱부츠",  // 제품명
  color: "블랙",       // 색상
  size: "240",         // 사이즈
  total: 2             // 전체 수량
}
```

### 픽업 기록 (pickups)
```javascript
{
  id: 1,                        // 고유 ID
  date: "2026-03-12",           // 날짜 (ISO)
  time: "10:52",                // 시간 (HH:MM)
  celebrity: "정채연",           // 연예인
  manager: "김진솔 실장님",      // 담당자
  phone: "9540-1991",           // 연락처
  schedule: "서든어택 광고",     // 스케줄/용도
  product: "버클 롱부츠 (240)", // 제품 설명
  code: "DP46",                 // 품번
  size: "240",                  // 사이즈
  returnDate: "17일",           // 반납 예정일
  status: "out"                 // 상태: "out" | "returned"
}
```

## AI API 연동

Claude Vision API를 사용하여 두 가지 유형의 이미지를 분석합니다:

1. **제품 사진** → 재고 목록과 비교하여 후보 제품 매칭 (최대 3개)
2. **카카오톡 캡처** → 텍스트 추출 (연예인, 담당자, 연락처, 스케줄, 반납일, 사이즈)

**API 엔드포인트:** `POST https://api.anthropic.com/v1/messages`
**모델:** `claude-sonnet-4-20250514`
**응답 형식:** 구조화된 JSON (type, extracted, description, candidates)

## CSS 디자인 시스템

### 색상 변수 (CSS Custom Properties)
```css
--bg: #0a0a0a          /* 배경 */
--surface: #141414     /* 카드 배경 */
--surface2: #1e1e1e    /* 내부 요소 배경 */
--border: #2a2a2a      /* 테두리 */
--accent: #ff2d55      /* 주요 강조색 (빨간/핑크) */
--text: #f0f0f0        /* 기본 텍스트 */
--text-muted: #666     /* 보조 텍스트 */
--green: #30d158       /* 반납 완료 / 재고 충분 */
--orange: #ff9f0a      /* 반납 임박 / 재고 부족 */
--blue: #0a84ff        /* 통계 강조 */
```

### 디자인 특징
- **다크 모드 전용** (밝은 테마 없음)
- **최대 너비 430px** (모바일 타겟)
- **100dvh** (동적 뷰포트 높이)
- 폰트: Bebas Neue (제목/숫자), Noto Sans KR (본문)

## 개발 시 주의사항

### 아키텍처
- 단일 HTML 파일 구조를 유지해주세요. 별도 파일 분리는 의도된 것이 아닙니다.
- 모든 상태는 전역 변수로 관리됩니다 (메모리 내 저장, 새로고침 시 초기화).
- DOM 렌더링은 innerHTML 기반 문자열 템플릿 패턴을 따릅니다.

### 코딩 컨벤션
- 함수명은 camelCase를 사용합니다.
- HTML ID는 `kebab-case` (예: `sec-home`, `today-list`) 또는 `camelCase` (예: `pickupForm`, `aiResult`)가 혼용됩니다.
- 폼 필드 ID는 `f-` 접두사를 사용합니다 (예: `f-celebrity`, `f-manager`).
- 한국어 주석을 사용합니다.
- 세미콜론을 사용합니다.
- 들여쓰기는 스페이스 2칸입니다.

### 보안 참고
- API 키가 클라이언트 코드에 노출될 수 있으므로 주의가 필요합니다.
- 사용자 입력에 대한 별도 검증/새니타이징이 없습니다 (innerHTML 사용).

### 테스트
- 테스트 프레임워크나 자동화된 테스트가 없습니다.
- 변경 후 브라우저에서 직접 확인이 필요합니다.

### 배포
- 정적 파일 호스팅으로 `index.html`을 그대로 서빙합니다.
- 빌드 과정이 필요 없습니다.
