[README.md](https://github.com/user-attachments/files/29255330/README.md)
# gkrwnvm# 
🕐 Universe — 하루 타임라인 계획 & 성찰 앱

> "무엇을 할지"를 넘어, "하루를 어떻게 사용했는지" 시각적으로 성찰하는 도구

---

## 📌 프로젝트 개요

| 구분 | 내용 |
|------|------|
| 타겟 사용자 | 하루 시간 관리를 원하는 학생 |
| 핵심 차별점 | 계획(Plan) vs 실행(Actual) 이중 타임라인 + 일치도 분석 |
| 시간 단위 | 10분 블록 × 144개 = 24시간 |
| 프론트엔드 | React (Figma Dev Mode 연동) |
| 백엔드 | Java Spring Boot |

---

## 🗂️ 프로젝트 구조

```
universe/
├── frontend/                        # React (Vite) — Figma 디자인 시스템 연동
│   ├── src/
│   │   ├── components/
│   │   │   ├── Timeline/
│   │   │   │   ├── TimelineGrid.jsx       # 144블록 타임라인 렌더링
│   │   │   │   ├── TimelineBlock.jsx      # 개별 10분 블록 컴포넌트
│   │   │   │   ├── DragController.jsx     # 드래그 입력 처리
│   │   │   │   └── TimeLabel.jsx          # 시간 레이블 (00:00 ~ 23:50)
│   │   │   ├── Category/
│   │   │   │   ├── CategoryPanel.jsx      # 카테고리 목록 & 색상 선택
│   │   │   │   └── CategoryBadge.jsx      # 카테고리 색상 뱃지
│   │   │   ├── Analysis/
│   │   │   │   ├── MatchRateChart.jsx     # 계획 달성률 차트
│   │   │   │   ├── WasteTimeChart.jsx     # 시간 낭비 구간 시각화
│   │   │   │   └── SummaryCard.jsx        # 오늘의 요약 카드
│   │   │   └── Layout/
│   │   │       ├── Header.jsx
│   │   │       ├── ModeToggle.jsx         # Plan / Actual 모드 전환
│   │   │       └── DatePicker.jsx
│   │   ├── pages/
│   │   │   ├── PlanPage.jsx               # 계획 타임라인 (아침)
│   │   │   ├── ActualPage.jsx             # 실행 타임라인 (저녁)
│   │   │   └── AnalysisPage.jsx           # 분석 리포트
│   │   ├── hooks/
│   │   │   ├── useTimeline.js             # 타임라인 상태 관리
│   │   │   ├── useDrag.js                 # 드래그 인터랙션 로직
│   │   │   └── useAnalysis.js             # 계획 vs 실행 비교 계산
│   │   ├── store/
│   │   │   ├── timelineStore.js           # Zustand 전역 상태 (블록 배열)
│   │   │   └── categoryStore.js           # 카테고리 & 색상 전역 상태
│   │   ├── styles/
│   │   │   ├── tokens.css                 # ✅ Figma Variables → CSS 변수 자동 연동
│   │   │   └── global.css
│   │   ├── utils/
│   │   │   ├── timeUtils.js               # 인덱스 ↔ 시간 변환
│   │   │   └── analysisUtils.js           # 일치도 계산 알고리즘
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
└── backend/                         # Java 17 + Spring Boot 3
    ├── src/
    │   └── main/
    │       ├── java/com/universe/
    │       │   ├── UniverseApplication.java
    │       │   ├── controller/
    │       │   │   ├── TimelineController.java
    │       │   │   ├── CategoryController.java
    │       │   │   └── AnalysisController.java
    │       │   ├── service/
    │       │   │   ├── TimelineService.java
    │       │   │   ├── CategoryService.java
    │       │   │   └── AnalysisService.java
    │       │   ├── repository/
    │       │   │   ├── TimelineRepository.java
    │       │   │   └── CategoryRepository.java
    │       │   ├── domain/              # JPA 엔티티
    │       │   │   ├── Timeline.java
    │       │   │   ├── Category.java
    │       │   │   └── User.java
    │       │   ├── dto/                 # 요청/응답 객체
    │       │   │   ├── TimelineRequestDto.java
    │       │   │   ├── TimelineResponseDto.java
    │       │   │   └── AnalysisResponseDto.java
    │       │   └── config/
    │       │       ├── SecurityConfig.java
    │       │       └── CorsConfig.java
    │       └── resources/
    │           └── application.yml      # DB, JWT 설정
    ├── build.gradle
    └── settings.gradle
```

---

## 🎨 프론트엔드 (React + Figma 연동)

### 왜 React인가 — Figma 호환성

Figma와 가장 호환성이 좋은 프론트엔드 스택은 **React**입니다.

| 연동 방식 | 설명 |
|-----------|------|
| **Figma Dev Mode** | Figma 디자인 요소를 React 코드로 자동 변환 (`Inspect` 탭에서 CSS/React 코드 복사) |
| **Figma Variables → CSS 변수** | Figma에서 정의한 Color/Typography 변수를 `tokens.css`에 그대로 옮겨 디자인 일관성 유지 |
| **Figma to Code 플러그인** | `Anima`, `Locofy`, `Builder.io` 플러그인으로 Figma 프레임 → React 컴포넌트 자동 생성 |
| **Storybook 연동** | 컴포넌트 단위 개발 후 Figma와 1:1 매핑 확인 가능 |

### Figma → 코드 워크플로우

```
[Figma 디자인]
    ↓ Figma Dev Mode (Inspect 탭)
[CSS 변수 / 컴포넌트 스펙 추출]
    ↓ tokens.css 에 붙여넣기
[React 컴포넌트 구현]
    ↓ 스타일 일치 여부 확인
[브라우저 렌더링]
```

### 기술 스택

| 항목 | 선택 |
|------|------|
| 프레임워크 | React 18 (Vite) |
| 상태 관리 | Zustand |
| 스타일링 | CSS Modules + Figma Variables 기반 `tokens.css` |
| 차트 | Recharts |
| HTTP 통신 | Axios |
| 날짜 처리 | Day.js |

### 핵심 데이터 구조

```javascript
// 타임라인 블록 배열 (144개)
// 인덱스 0 = 00:00, 인덱스 1 = 00:10, ..., 인덱스 143 = 23:50
const planTimeline   = Array(144).fill(null);
const actualTimeline = Array(144).fill(null);

// 블록에 값이 있을 때: categoryId 문자열
// planTimeline[6] = "study"   → 01:00 ~ 01:10 구간에 '공부' 카테고리

// 카테고리 구조
const category = {
  id: "study",
  name: "공부",
  color: "#4F86F7"   // Figma Color Variable과 동일한 HEX 사용
};
```

### 인덱스 ↔ 시간 변환

```javascript
// utils/timeUtils.js
export const indexToTime = (index) => {
  const totalMinutes = index * 10;
  const hh = String(Math.floor(totalMinutes / 60)).padStart(2, "0");
  const mm = String(totalMinutes % 60).padStart(2, "0");
  return `${hh}:${mm}`;
};
// indexToTime(6)  → "01:00"
// indexToTime(143) → "23:50"

export const timeToIndex = (hh, mm) => (hh * 60 + mm) / 10;
```

### 드래그 입력 흐름

```
사용자가 카테고리 선택 → 타임라인 블록 위에서 드래그

mousedown  → 시작 인덱스 저장 + 드래그 모드 ON
mousemove  → 시작 ~ 현재 인덱스 범위 블록에 카테고리 임시 적용 (시각 피드백)
mouseup    → 범위 확정 → Zustand store 업데이트
```

---

## 🖥️ 백엔드 (Java 17 + Spring Boot 3)

### 기술 스택

| 항목 | 선택 | 이유 |
|------|------|------|
| 언어 | Java 17 | LTS 버전, Record 타입으로 DTO 간결화 |
| 프레임워크 | Spring Boot 3 | 빠른 REST API 구성, 생태계 풍부 |
| ORM | Spring Data JPA + Hibernate | 객체-DB 매핑, 쿼리 자동 생성 |
| DB | PostgreSQL | JSON 배열 저장에 안정적 |
| 인증 | Spring Security + JWT | 사용자별 데이터 분리 |
| 빌드 | Gradle | 빠른 빌드 속도 |
| 배포 | Railway / Render | 무료 플랜 PostgreSQL 지원 |

### JPA 엔티티 설계

```java
// domain/Timeline.java
@Entity
@Table(name = "timelines")
public class Timeline {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private User user;

    private LocalDate date;

    @Enumerated(EnumType.STRING)
    private TimelineType type;   // PLAN | ACTUAL

    // 144개 블록: null 또는 categoryId 문자열
    // PostgreSQL JSON 컬럼으로 저장
    @Column(columnDefinition = "jsonb")
    @Convert(converter = BlocksJsonConverter.class)
    private String[] blocks;     // 길이 144

    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
}

// domain/Category.java
@Entity
@Table(name = "categories")
public class Category {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private User user;

    private String name;
    private String color;   // HEX 코드 (#4F86F7)
}
```

### REST API 설계

#### 타임라인 API

| Method | Endpoint | 설명 |
|--------|----------|------|
| `GET` | `/api/timelines?date=2025-06-23` | 특정 날짜의 plan + actual 조회 |
| `POST` | `/api/timelines` | 타임라인 저장 |
| `PUT` | `/api/timelines/{id}` | 타임라인 수정 |
| `DELETE` | `/api/timelines/{id}` | 타임라인 삭제 |

#### 카테고리 API

| Method | Endpoint | 설명 |
|--------|----------|------|
| `GET` | `/api/categories` | 카테고리 목록 조회 |
| `POST` | `/api/categories` | 카테고리 생성 |
| `PUT` | `/api/categories/{id}` | 카테고리 수정 |
| `DELETE` | `/api/categories/{id}` | 카테고리 삭제 |

#### 분석 API

| Method | Endpoint | 설명 |
|--------|----------|------|
| `GET` | `/api/analysis?date=2025-06-23` | 특정 날짜 분석 결과 |
| `GET` | `/api/analysis/weekly` | 최근 7일 주간 통계 |

### 요청/응답 DTO 예시

```java
// dto/TimelineRequestDto.java
public record TimelineRequestDto(
    LocalDate date,
    TimelineType type,    // PLAN or ACTUAL
    String[] blocks       // 길이 144 배열
) {}

// dto/AnalysisResponseDto.java
public record AnalysisResponseDto(
    double matchRate,          // 달성률 (%)
    int planBlocks,            // 계획된 블록 수
    int actualBlocks,          // 실행된 블록 수
    int matchedBlocks,         // 일치 블록 수
    List<WasteSegment> wasteSegments,        // 낭비 구간
    Map<String, CategoryStat> categoryBreakdown  // 카테고리별 통계
) {
    public record WasteSegment(int start, int end, String startTime, String endTime) {}
    public record CategoryStat(int planned, int actual) {}
}
```

### 분석 서비스 핵심 로직

```java
// service/AnalysisService.java
@Service
public class AnalysisService {

    public AnalysisResponseDto analyze(String[] plan, String[] actual) {
        int planFilled = 0, matched = 0;

        for (int i = 0; i < 144; i++) {
            if (plan[i] != null) planFilled++;
            if (plan[i] != null && plan[i].equals(actual[i])) matched++;
        }

        double matchRate = planFilled == 0 ? 0 : (double) matched / planFilled * 100;
        List<WasteSegment> waste = findWasteSegments(plan, actual);

        return new AnalysisResponseDto(matchRate, planFilled, /* ... */ waste, /* ... */);
    }

    private List<WasteSegment> findWasteSegments(String[] plan, String[] actual) {
        List<WasteSegment> segments = new ArrayList<>();
        Integer start = null;

        for (int i = 0; i < 144; i++) {
            boolean isWaste = plan[i] != null && !plan[i].equals(actual[i]);
            if (isWaste && start == null) start = i;
            if (!isWaste && start != null) {
                segments.add(new WasteSegment(start, i - 1,
                    indexToTime(start), indexToTime(i - 1)));
                start = null;
            }
        }
        return segments;
    }

    private String indexToTime(int index) {
        int totalMin = index * 10;
        return String.format("%02d:%02d", totalMin / 60, totalMin % 60);
    }
}
```

### application.yml

```yaml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
  jpa:
    hibernate:
      ddl-auto: validate        # 운영: validate / 개발: create-drop
    show-sql: true
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect

jwt:
  secret: ${JWT_SECRET}
  expiration: 86400000          # 24시간 (ms)

server:
  port: 8080
```

---

## 🔗 프론트-백엔드 통신 흐름

```
[React]                          [Spring Boot]
  │                                   │
  │── POST /api/timelines ──────────► │  TimelineController
  │   { date, type, blocks[] }        │      ↓
  │                                   │  TimelineService
  │◄── 200 OK { id, ... } ───────────│      ↓
  │                                   │  TimelineRepository (JPA)
  │                                   │      ↓
  │── GET /api/analysis?date=... ──►  │  PostgreSQL (blocks jsonb)
  │                                   │
  │◄── { matchRate, waste, ... } ─── │
```

---

## 🚀 개발 시작 방법

```bash
# 레포 클론
git clone https://github.com/cosmos1002/universe.git
cd universe

# ── 프론트엔드 ──────────────────────
cd frontend
npm install
npm run dev          # http://localhost:5173

# ── 백엔드 ─────────────────────────
cd ../backend
# .env 또는 application.yml에 DB_URL, JWT_SECRET 설정 후
./gradlew bootRun    # http://localhost:8080
```

---

## 🗓️ 개발 로드맵

| 단계 | 내용 |
|------|------|
| **Phase 1** | Figma 디자인 시스템 구성 (Color Variable, 컴포넌트 라이브러리) |
| **Phase 2** | React 타임라인 UI + 드래그 입력 구현 (Figma Dev Mode 연동) |
| **Phase 3** | Spring Boot REST API + PostgreSQL 연동 |
| **Phase 4** | JWT 인증 + React-Spring Boot 연결 |
| **Phase 5** | 분석 리포트 페이지 + 주간 통계 |
| **Phase 6** | 반응형 모바일 최적화 |

---

## 📄 라이선스

MIT License
