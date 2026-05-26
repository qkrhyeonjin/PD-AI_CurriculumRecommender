# CourseFit — AI 기반 대학 커리큘럼 추천 시스템

> **직무 목표 기반 맞춤형 강의 추천 · 학습 로드맵 설계 · 수강 이력 관리**  
> 2026 © 김나영, 박현진, 왕희원, 진수빈

---

## 목차

1. [프로젝트 개요](#1-프로젝트-개요)
2. [주요 기능](#2-주요-기능)
3. [기술 스택 및 아키텍처](#3-기술-스택-및-아키텍처)
4. [데이터 구조 설계](#4-데이터-구조-설계)
5. [추천 알고리즘 설계](#5-추천-알고리즘-설계)
6. [UI/UX 페이지 흐름](#6-uiux-페이지-흐름)
7. [설명 가능한 AI (XAI)](#7-설명-가능한-ai-xai)
8. [파일 구조](#8-파일-구조)
9. [실행 방법](#9-실행-방법)
10. [개선 로드맵](#10-개선-로드맵)

---

## 1. 프로젝트 개요

CourseFit은 **컴퓨터공학과 학생이 목표 직무에 맞는 과목을 선택**할 수 있도록 돕는 AI 커리큘럼 추천 시스템입니다.

### 핵심 문제 정의

| 문제 | CourseFit의 해결 방식 |
|------|----------------------|
| 어떤 과목이 내 직무에 필요한지 모름 | 직무별 역량 벡터 기반 AI 매칭 점수 산출 |
| 수강 순서와 로드맵 설계가 어려움 | 학기별 시각화 로드맵 + 선수과목 정보 제공 |
| 추천 이유를 알 수 없어 신뢰도가 낮음 | 과목별 XAI 추천 근거 문장 제공 |
| 이수 이력 관리가 불편함 | 개인 수강 이력 등록 및 졸업요건 트래킹 |

### 지원 직무

```
데이터 엔지니어 | 백엔드 개발자 | AI 개발자 | 정보보안
```

---

## 2. 주요 기능

### 🎯 직무 맞춤 강의 추천 (`RecommendPage`)
- 선택한 직무의 역량 벡터와 각 과목 벡터 간 **가중 내적 유사도** 계산
- AI 매칭도 40~99% 범위로 정규화하여 시각적 도넛 차트로 표시
- 필터: 최소 매칭도 슬라이더 / 이수 구분(전공필수·선택) / 강의 특성(실습중심, 과제량 등)
- 정렬: AI 매칭도 높은 순 / 실무 연관성 높은 순 / 긍정 리뷰 많은 순

### 🗺️ 학습 로드맵 (`RoadmapPage`)
- 직무 추천 과목을 **학기별 타임라인**으로 시각화
- 이수 완료·로드맵 담기·미수강 상태를 색상으로 구분
- 졸업요건 대시보드: 교양·전공필수·전공선택·기타 학점 충족률 표시
- 내 로드맵 탭: 직접 담은 과목만 모아서 관리

### 📖 강의 상세 분석 (`CourseDetailPage`)
- XAI 추천 근거 (직무별 맞춤 설명)
- 실습 비중 / 직무 연관성 / 과제량 레이더 시각화
- 학생 리뷰 요약 (긍정/부정 키워드 태그)
- 선수과목 난이도 단계 정보

### 👤 마이페이지 (`MyPage`)
- 이수 과목 등록 (기존 과목 + 커스텀 과목명 입력)
- 취득 역량 스킬 태그 자동 집계
- 직무 변경 → 즉시 전체 매칭 점수 재계산

---

## 3. 기술 스택 및 아키텍처

```
Frontend Only (SPA, No Build Tool)
├── React 18         — UI 컴포넌트 (CDN, no JSX transpile)
├── ReactDOM         — DOM 렌더링
├── Vanilla JS       — 추천 알고리즘, 유틸리티
└── localStorage     — 사용자 상태 영속성
```

### 아키텍처 다이어그램

```
┌─────────────────────────────────────────────────────┐
│                    App.jsx (Router)                  │
│  page: main | login | signup | recommend | detail |  │
│        course-reviews | roadmap | mypage | professor │
│        | professor-courses                           │
└────────────────────┬────────────────────────────────┘
                     │ props
        ┌────────────┼────────────┐
        ▼            ▼            ▼
  MainPage    RecommendPage   RoadmapPage
  LoginPage   CourseDetailPage  MyPage
  SignupPage  CourseReviewsPage  ProfessorPage
        │            │            │
        └────────────┼────────────┘
                     ▼
              src/data/data.js
              (과목·추천·리뷰 유틸)
```

### 상태 관리

| 상태 | 저장 위치 | 설명 |
|------|----------|------|
| `user` | `localStorage` + React state | 로그인 유저 객체 (이수과목, 직무, 로드맵 등) |
| `page` | React state | 현재 페이지 라우팅 |
| `recommendJob` | React state | 추천 페이지에 전달할 직무 |
| `detailCourse` | React state | 상세 페이지 대상 과목 ID |
| `detailFrom` | React state | 상세 페이지 진입 경로 (back 버튼 제어) |

---

## 4. 데이터 구조 설계

### 4-1. 과목(Course) 스키마

```js
{
  id: 'cs301',                    // 고유 식별자
  name: '데이터베이스 시스템',      // 과목명
  code: 'CS3011',                 // 학수번호
  credits: 3,                     // 학점
  professor: '김철수',             // 담당 교수
  type: '전공필수',               // 전공필수 | 전공선택 | 교양
  semester: '3-1',               // 개설 학기 (학년-학기)

  // ── 역량 벡터 ──────────────────────────────────────
  vector: [4, 4, 0, 3, 0, 0],
  // 인덱스: [프로그래밍, 데이터, AI, 시스템, 하드웨어, UX]
  // 값 범위: 0 ~ 5

  // ── 자동 계산 필드 (data.js IIFE에서 생성) ──────────
  matchScores: {
    '데이터 엔지니어': 82,
    '백엔드 개발자': 74,
    'AI 개발자': 55,
    '정보보안': 61
  },

  // ── 과목 특성 지표 (1~5) ────────────────────────────
  practice: 4,       // 실습 비중
  assignment: 3,     // 과제 부담
  jobRelevance: 5,   // 직무 연관성
  prerequisite: 2,   // 선수과목 난이도

  // ── 태그 및 스킬 ────────────────────────────────────
  tags: ['#SQL실무', '#NoSQL', '#쿼리최적화'],
  skills: ['SQL', 'Query Optimization', 'NoSQL', 'ERD', 'MongoDB'],

  // ── XAI 추천 근거 (직무별 개별 텍스트) ───────────────
  xaiReasons: {
    '데이터 엔지니어': '데이터 파이프라인 구축에 필수적인...',
    '백엔드 개발자': '백엔드 시스템에서 필수적인...'
  },

  // ── 리뷰 데이터 ─────────────────────────────────────
  positiveKeywords: ['실무중심', '피드백확실', '포트폴리오'],
  negativeKeywords: ['팀플부담', '과제많음'],
  reviewSummary: '실습 비중이 높고 실제 프로젝트 경험...',
  reviews: [
    { type: '데이터 엔지니어 합격자', text: '...', tags: ['실무 연계'] }
  ]
}
```

### 4-2. 역량 벡터 차원 정의

| 인덱스 | 역량 | 설명 |
|--------|------|------|
| 0 | 프로그래밍 | 코딩 구현력, 알고리즘 능력 |
| 1 | 데이터 | 데이터 처리, 통계, SQL |
| 2 | AI | 머신러닝, 딥러닝, 수학 |
| 3 | 시스템 | OS, 네트워크, 아키텍처 |
| 4 | 하드웨어 | 임베디드, 회로, 저수준 |
| 5 | UX | 프론트엔드, 인터페이스 |

### 4-3. 직무 역량 벡터

```js
const JOB_VECTORS = {
  '데이터 엔지니어': [4, 5, 1, 4, 0, 1],
  '백엔드 개발자':   [5, 3, 1, 5, 0, 1],
  'AI 개발자':      [4, 4, 5, 3, 0, 1],
  '정보보안':       [3, 2, 1, 5, 1, 1],
};
```

### 4-4. 사용자(User) 스키마

```js
{
  name: '김다은',
  studentId: '20211234',
  loginId: 'coursefit01',
  password: '1234',              // 실 서비스에서는 해시 처리 필수
  department: '컴퓨터공학과',
  job: '데이터 엔지니어',         // 목표 직무

  completedIds: ['cs101', 'cs102', ...],    // 이수 과목 ID 배열
  completedCustomNames: [],                  // 커스텀 이수 과목명 배열
  roadmapIds: [],                            // 내 로드맵에 담은 과목 ID

  liberalCredits: 30,   // 교양 취득 학점
  otherCredits: 13      // 기타 취득 학점
}
```

---

## 5. 추천 알고리즘 설계

### 5-1. 현재 구현: 가중 내적 유사도

```js
function calcScore(jobVec, courseVec) {
  // 직무 벡터와 과목 벡터의 가중 내적
  const raw = jobVec.reduce(
    (sum, j, i) => sum + j * (courseVec[i] || 0), 0
  );
  // 직무 벡터 기준 최대 가능 점수로 정규화
  const maxPossible = jobVec.reduce((sum, j) => sum + j * 5, 0);
  // 40~99% 범위로 클램핑
  return Math.max(40, Math.min(99, Math.round((raw / maxPossible) * 100)));
}
```

**수식 요약:**

```
score = clamp(40, 99,  round( Σ(job[i] × course[i]) / Σ(job[i] × 5) × 100 ) )
```

### 5-2. 알고리즘 작동 예시

`데이터베이스 시스템` (cs301) vs `데이터 엔지니어`:

```
직무 벡터:  [4, 5, 1, 4, 0, 1]
과목 벡터:  [4, 4, 0, 3, 0, 0]

내적 = 4×4 + 5×4 + 1×0 + 4×3 + 0×0 + 1×0 = 16+20+0+12+0+0 = 48
최대 = 4×5 + 5×5 + 1×5 + 4×5 + 0×5 + 1×5 = 75

score = round(48/75 × 100) = 64%  → clamp → 64%
```

### 5-3. 추천 필터링 파이프라인

```
전체 과목 풀
    │
    ▼  [1단계] 최소 매칭도 필터 (슬라이더, default: 60%)
    │
    ▼  [2단계] 이수 구분 필터 (전공필수 / 전공선택 / 전체)
    │
    ▼  [3단계] 강의 특성 필터
    │         - 실습 중심: practice >= 4
    │         - 과제량 적음: assignment <= 2
    │         - 실무 연관성 높음: jobRelevance >= 4
    │         - 팀 프로젝트 있음: tags에 '팀' 포함
    │
    ▼  [4단계] 정렬
              - AI 매칭도 높은 순 (default)
              - 실무 연관성 높은 순
              - 긍정 리뷰 많은 순
```

### 5-4. 개선 가능한 알고리즘 고도화 방안

#### A. 이수 과목 반영 (갭 분석)

```js
// 사용자가 이미 이수한 과목의 역량을 합산하여
// 아직 부족한 역량 차이(gap)를 계산 후 우선 추천
function calcGapScore(user, jobVec, courseVec) {
  const acquiredVec = getUserAcquiredVector(user); // 이수 과목 벡터 합계
  const gap = jobVec.map((j, i) => Math.max(0, j - acquiredVec[i]));
  return calcScore(gap, courseVec);
}
```

#### B. 선수과목 조건 반영

```js
// 아직 선수과목을 이수하지 않은 과목은 추천 점수 페널티 부여
function applyPrerequisitePenalty(score, course, user) {
  const prereqSatisfied = checkPrerequisites(course, user.completedIds);
  return prereqSatisfied ? score : Math.round(score * 0.7);
}
```

#### C. 난이도 진행 필터링

```js
// 현재 학년 대비 너무 앞선 난이도 과목은 필터링
function isDifficultyAppropriate(course, userYear) {
  const courseYear = parseInt(course.semester.split('-')[0]);
  return courseYear <= userYear + 1; // 최대 1학년 앞선 과목까지 허용
}
```

#### D. 협업 필터링 (향후 확장)

```
동일 직무를 목표로 한 선배 수강 이력을 수집하여
"데이터 엔지니어 합격자들이 많이 수강한 과목" 시그널을 추가 가중치로 활용
```

---

## 6. UI/UX 페이지 흐름

### 전체 페이지 네비게이션

```
메인(MainPage)
  ├─[직무 선택]──→  추천 결과(RecommendPage)
  │                    ├─[상세 분석]──→  강의 상세(CourseDetailPage)
  │                    │                    └─[뒤로]──→ 추천 결과
  │                    └─[+ 로드맵 담기]──→ 로드맵(RoadmapPage)
  │
  ├─[로드맵]──→  로드맵(RoadmapPage)
  │                    └─[과목 클릭]──→  강의 상세(CourseDetailPage)
  │
  └─[마이페이지]──→  MyPage
                       ├─[직무 변경]──→  추천 결과(RecommendPage)
                       └─[과목 클릭]──→  강의 상세(CourseDetailPage)
```

### 페이지별 데이터 흐름

#### 추천 결과 페이지 (`RecommendPage`)

```
입력: recommendJob (직무명)
  │
  ▼
CF_DATA.courses.map(c => ({
  ...c,
  score: c.matchScores[job]   ← 사전 계산된 matchScores 활용
}))
  │
  ▼  필터 + 정렬
  │
  ▼
과목 카드 렌더링
  - 도넛 SVG (매칭도 %)
  - XAI 근거 텍스트 (xaiReasons[job])
  - 실습/연관성/과제 바 차트
  - 상세 분석 버튼 → CourseDetailPage
  - 로드맵 담기 버튼 → user.roadmapIds 업데이트
```

#### 로드맵 페이지 (`RoadmapPage`)

```
입력: user (로그인 유저)
  │
  ▼
1. 졸업요건 대시보드
   completed 과목 → 학점 집계 → 진행률 계산

2. 직무 로드맵 탭
   CF_DATA.courses
     .filter(matchScores[user.job] >= 50)
     .sort(by matchScore DESC)
     .groupBy(semester)
   → 학기별 타임라인 렌더링
   → 각 카드: 이수완료 / 로드맵담김 / 미수강 상태 표시

3. 내 로드맵 탭
   user.roadmapIds → 과목 객체 조회 → 카드 렌더링
```

#### 강의 상세 페이지 (`CourseDetailPage`)

```
입력: courseId (과목 ID)
  │
  ▼
CF_DATA.courses.find(c => c.id === courseId)
  │
  ▼
- XAI 추천 근거 (모든 직무별 표시)
- 역량 지표 시각화 (practice, jobRelevance, assignment, prerequisite)
- 태그 & 습득 스킬 목록
- 수강 리뷰 목록
- 이수완료 토글 → user.completedIds 업데이트
- 로드맵 담기 → user.roadmapIds 업데이트
```

---

## 7. 설명 가능한 AI (XAI)

CourseFit은 추천 결과에 대해 **"왜 이 과목이 추천되었는가"** 를 사용자에게 명시적으로 설명합니다.

### 설명 구성 요소

| 구성 요소 | 표시 위치 | 내용 |
|-----------|----------|------|
| `xaiReasons[job]` | 추천 카드 + 상세 페이지 | 직무별 맞춤 추천 근거 텍스트 |
| `matchScores[job]` | 도넛 차트 % 수치 | 벡터 유사도 기반 수치적 근거 |
| `tags`, `skills` | 과목 태그 | 과목에서 습득 가능한 기술 명시 |
| `positiveKeywords` | 리뷰 섹션 | 동료 학생의 긍정적 평가 요소 |
| `jobRelevance` | 바 차트 | 직무 연관성 정량 지표 |

### XAI 텍스트 예시

```
직무: 데이터 엔지니어 | 과목: 데이터베이스 시스템

"데이터 파이프라인 구축에 필수적인 SQL 및 NoSQL 기술을 실습 중심으로 다루며,
 실제 업무에서 즉시 활용 가능한 쿼리 최적화 스킬을 제공합니다."
```

### XAI 설명 생성 원칙

1. **직무 특정성**: 동일 과목이라도 직무에 따라 다른 관점의 설명 제공
2. **구체성**: 과목에서 배우는 기술 스택을 명시적으로 언급
3. **실용성**: "실무에서 어떻게 활용되는가"를 중심으로 서술
4. **증거 기반**: 수강생 리뷰의 실제 피드백을 근거로 활용

---

## 8. 파일 구조

> 트리 끝의 `// …` 는 해당 파일·폴더 역할(어떤 화면·기능인지)을 짧게 적어 둔 주석입니다.

```
frontend/
├── index.html                 // 브라우저 진입점 — 폰트·FontAwesome·cf-ui.css 로드 후
│                              //   React / ReactDOM / Babel(CDN) → data.js → 컴포넌트·페이지 JSX → App.jsx 순으로 스크립트 연결
├── package.json               // npm 스크립트: `npm start` → `serve`로 정적 서빙(기본 포트 5173)
├── package-lock.json        // npm 의존성 잠금
├── start.bat                  // Windows에서 로컬 서버 실행 편의 스크립트
│
├── img/                       // 정적 이미지(로고 등) — 경로는 컴포넌트에서 참조
│   └── Logo.png               // CourseFit 로고(사용하는 화면이 있으면 여기 경로)
│
└── src/
    ├── App.jsx                // 루트 컴포넌트 + 단일 page state 라우터
    │                          //   page 키: main | login | signup | mypage | recommend | detail |
    │                          //            course-reviews | roadmap | professor | professor-courses
    │                          //   NavBar + 조건부 페이지 마운트, user는 localStorage 동기화
    │
    ├── components/
    │   ├── NavBar.jsx         // 상단 내비 — 홈·강의 추천·로드맵·마이페이지·교수/학생 메뉴·로그인 상태
    │   └── CustomSelect.jsx   // 커스텀 드롭다운 셀렉트 — 폼·필터 등 공통 입력 UI
    │
    ├── pages/
    │   ├── MainPage.jsx       // 메인 랜딩 — 서비스 소개·직무 선택 후 추천/로그인 등 진입
    │   ├── LoginPage.jsx      // 로그인 — 계정 검증 후 user를 state·localStorage에 저장
    │   ├── SignupPage.jsx     // 회원가입 — 학생/교수 등 역할·프로필 초기값 등록
    │   ├── RecommendPage.jsx  // 직무 맞춤 강의 추천 — 목록·필터·정렬·강의 상세(detail)로 이동
    │   ├── CourseDetailPage.jsx // 강의 상세 — AI 매칭도·핵심 지표·XAI 설명·리뷰 미리보기·리뷰 페이지 이동
    │   ├── CourseReviewsPage.jsx // 수강생 리뷰 전체 — 목록 열람·(리뷰 작성 모달·로그인 학생 한 과목 1회 제한)
    │   ├── RoadmapPage.jsx    // 학습 로드맵 — 학기 타임라인·로드맵 담기·졸업요건 요약
    │   ├── MyPage.jsx         // 마이페이지 — 이수 과목·커스텀 과목·직무·스킬·상세 진입 연동
    │   └── ProfessorPage.jsx  // 교수 화면 — mode에 따라 수강생 관리(students) / 개설 과목(courses) 탭
    │
    ├── data/
    │   ├── data.js            // ★ 핵심 데이터·로직 — window.CF_DATA(과목·직무·졸업요건·기본 유저 등),
    │   │                      //   리뷰 병합·정렬 유틸(CF_getCourseReviewsForDisplay 등),
    │   │                      //   로드 시 과목 matchScores 자동 계산 IIFE
    │   └── ds.js              // 디자인 시스템 토큰 — window.DS(색·간격·스타일 객체, 일부 UI에서 참조)
    │
    └── styles/
        └── cf-ui.css          // 전역 스타일 — CSS 변수, 공통 클래스(.cf-*), 페이지 베이스 톤
```

---

## 9. 실행 방법

### 요구사항

- 모던 웹 브라우저 (Chrome 90+, Firefox 88+, Safari 14+)
- Node.js 설치 불필요 — `npx`가 자동으로 `serve` 패키지를 다운로드
- 별도 빌드 도구 불필요 (Babel Standalone CDN 기반 JSX 변환)

### 로컬 실행

**Windows (권장)**
```
start.bat 더블클릭
→ http://localhost:5173 자동 실행
```

**터미널 (공통)**
```bash
# 1. 저장소 클론
git clone https://github.com/your-org/coursefit.git
cd coursefit/frontend

# 2. 서버 실행
npm start
# 내부적으로: npx --yes serve . -l 5173

# 3. 브라우저에서 접속
open http://localhost:5173
```

> **주의**: `index.html`을 파일 시스템에서 직접 열면(`file://`) CORS 오류가 발생합니다.  
> 반드시 로컬 서버(`npm start` 또는 `start.bat`)를 통해 접속하세요.

### 테스트 계정

```
아이디: coursefit01
비밀번호: 1234
```

### 주요 흐름 체험

1. 메인 페이지에서 직무 선택 → 추천 결과 확인
2. 추천 과목의 **상세 분석** 버튼 → XAI 근거 확인
3. **로드맵 담기** → 로드맵 페이지에서 학기별 계획 확인
4. 로그인 후 마이페이지에서 이수과목 추가 → 졸업요건 트래킹

---

## 10. 개선 로드맵

### Phase 1 — 데이터 확장 (단기)

- [ ] 과목 데이터 실제 학사정보 시스템 연동
- [ ] 선수과목 관계 명시적 그래프 구조로 분리
- [ ] 직무 확장: 프론트엔드, 임베디드, 클라우드 엔지니어 추가

### Phase 2 — 알고리즘 고도화 (중기)

- [ ] **갭 분석 기반 추천**: 이수 이력을 반영한 부족 역량 우선 추천
- [ ] **선수과목 패널티**: 미이수 선수과목이 있는 과목 점수 조정
- [ ] **난이도 적합성 필터**: 현재 학년 대비 적정 난이도 필터링
- [ ] **협업 필터링**: 동일 직무 취업자의 수강 이력 데이터 활용

### Phase 3 — 서비스 성숙 (장기)

- [ ] 백엔드 API 분리 (Node.js/Python) + 실제 DB (PostgreSQL/MongoDB)
- [ ] 졸업생 취업 결과 데이터로 추천 가중치 검증 및 개선
- [ ] LLM 기반 XAI 텍스트 자동 생성 (과목 실라버스 + 직무 JD 기반)
- [ ] 모바일 반응형 최적화

---

## 라이선스

본 프로젝트는 학술 목적으로 제작되었습니다.

```
© 2026 김나영, 박현진, 왕희원, 진수빈. All Rights Reserved.
```
