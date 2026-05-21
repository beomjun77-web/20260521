# Multi-Agent Orchestration Dashboard

## TL;DR

> **Quick Summary**: 단일 `index.html` 파일로 에이전트 카드·작업 목록·로그·전략 체크리스트 4개 핵심 패널과 5개 보강 기능을 순수 HTML+CSS+JS 및 mock 데이터로 구현하는 워크샵 데모 대시보드.
>
> **Deliverables**:
> - `index.html` — 완성된 단일 파일 대시보드
> - Phase 1: 4개 핵심 패널 (에이전트 카드, 작업 목록, 로그/메모, 전략 체크리스트)
> - Phase 2: 5개 보강 기능 (다크모드, 성능 배지, 토폴로지 다이어그램, 타임라인, 단축키)
>
> **Estimated Effort**: Medium (Phase 1: ~2h / Phase 2: ~2h)
> **Parallel Execution**: YES — 패널별 독립 구현 후 통합
> **Critical Path**: T0(골격) → T1(mock데이터+CSS변수) → T2-T5(4패널) → T6(인터랙션통합) → P2(보강)

---

## Context

### Original Request
멀티 에이전트 오케스트레이션 관리 대시보드를 HTML+CSS+JS로 제작.
10~20분 단위로 잘게 나눠 소형 모델도 수행 가능한 구현 계획 필요.

### Interview Summary
**Key Discussions**:
- 파일 구성: 단일 `index.html` (file:// 프로토콜 직접 실행)
- 보강 기능: 모두 포함 (Phase 2로 분리)
- localStorage: 사용 안 함 — 새로고침 시 mock 데이터로 리셋 (워크샵 공용 PC 고려)
- Mock 데이터: `AGENTS.md` 의 8개 에이전트 활용

**Research Findings**:
- Greenfield — 기존 코드 없음, 외부 의존성 없음

### Metis Review
**Identified Gaps** (addressed):
- 파일 구성 미확정 → 단일 `index.html`로 결정
- 보강 후보 미선택 → 전체 선택 (Phase 2)
- localStorage 범위 → 비영속 데모 인터랙션으로 결정
- CRUD 범위 모호 → 추가+삭제만, 편집 제외, 새로고침 리셋

---

## Work Objectives

### Core Objective
단일 `index.html`로 워크샵 데모용 멀티 에이전트 오케스트레이션 대시보드를 mock 데이터 기반 순수 HTML+CSS+JS로 구현한다.

### Concrete Deliverables
- `index.html` (프로젝트 루트)

### Definition of Done
- [ ] `index.html` 을 `file://` 로 열면 4개 패널 모두 렌더링
- [ ] 브라우저 콘솔 에러 0개
- [ ] Phase 1 완료 후 T6 통합 테스트 통과
- [ ] Phase 2 완료 후 5개 보강 기능 동작 확인

### Must Have
- 외부 라이브러리/CDN 없이 순수 HTML+CSS+JS만 사용
- 각 태스크는 수정 구역(`<!-- SECTION -->` 주석)이 명시됨
- mock 데이터는 `<script>` 상단 `const MOCK_*` 블록에 집중
- 에이전트: planner, orchestrator, designer, developer, code-reviewer, verifier, security-auditor, observer (8개)
- 각 태스크 완료 기준: `file://index.html` → 콘솔 에러 0 → 지정 UI 요소 확인
- JS: `const`/`let` 사용, `var` 금지, `import`/`export` 금지

### Must NOT Have (Guardrails)
- 외부 CDN (Chart.js, D3.js, Bootstrap, Tailwind 등) 로드 금지
- `fetch`/`XHR` API 호출 코드 금지
- ES Module (`import`/`export`) 금지
- 모바일 반응형 레이아웃 금지 (데스크탑 전용)
- 작업 편집(인라인/모달) 금지 — 추가+삭제만
- localStorage 영속화 금지 — 새로고침 리셋
- 단일 태스크에서 HTML+CSS+JS 모두 80줄 초과 금지
- Phase 2 항목을 Phase 1 태스크에 섞어 구현 금지

---

## Verification Strategy

> **ZERO HUMAN INTERVENTION** — 모든 검증은 에이전트 실행. 브라우저 자동화(Playwright) 또는 파일 직접 열기로 검증.

### Test Decision
- **Infrastructure exists**: NO
- **Automated tests**: NONE
- **Framework**: 없음
- **Agent-Executed QA**: ALWAYS — `index.html` file:// 열기 → 콘솔 에러 0 → UI 요소 확인

### QA Policy
- 각 태스크: Playwright로 `file://` 열기 → 해당 섹션 DOM 요소 확인 → 스크린샷
- 증거: `.omo/evidence/task-{N}-{slug}.png`

---

## Execution Strategy

### Parallel Execution Waves

```
Wave 1 — 기반 (순차, T0→T1 필수):
└── T0: HTML 골격 + 레이아웃 CSS (4패널 그리드)
└── T1: CSS 변수 + mock 데이터 JS 블록

Wave 2 — 4개 패널 구현 (T0,T1 완료 후 병렬 가능):
├── T2: 에이전트 카드 패널 HTML+CSS+JS
├── T3: 작업 상태 목록 패널 HTML+CSS+JS
├── T4: 로그/메모 패널 HTML+CSS+JS
└── T5: 모델 전략 체크리스트 패널 HTML+CSS+JS

Wave 3 — 인터랙션 통합 (T2-T5 완료 후):
└── T6: 인터랙션 통합 (상태 토글, 작업 추가/삭제, 메모 입력/클리어, 전략 선택 하이라이트)

Wave 4 — Phase 2 보강 (T6 완료 후 병렬 가능):
├── T7: 다크/라이트 모드 토글
├── T8: 에이전트 성능 지표 배지
├── T9: 에이전트 토폴로지 다이어그램 (SVG)
├── T10: 작업 타임라인 뷰 (CSS Grid 간트)
└── T11: 키보드 단축키

Wave FINAL (T7-T11 완료 후 병렬):
├── F1: 계획 준수 감사 (oracle)
├── F2: 코드 품질 리뷰 (unspecified-high)
└── F3: 실제 QA (unspecified-high + playwright)
→ 결과 취합 → 사용자 승인

Critical Path: T0 → T1 → T2 → T6 → T7~T11 → F1-F3
Parallel Speedup: Wave 2는 4개 병렬, Wave 4는 5개 병렬
```

### Agent Dispatch Summary
- **Wave 1**: T0 → `quick`, T1 → `quick`
- **Wave 2**: T2-T5 → `quick` (4개 병렬)
- **Wave 3**: T6 → `unspecified-low`
- **Wave 4**: T7 → `quick`, T8 → `quick`, T9 → `unspecified-high`, T10 → `unspecified-high`, T11 → `quick`
- **FINAL**: F1 → `oracle`, F2 → `unspecified-high`, F3 → `unspecified-high`

---

## TODOs

- [ ] T0. HTML 골격 + 4패널 그리드 레이아웃

  **What to do**:
  - `index.html` 파일 신규 생성 (루트 디렉토리)
  - `<head>`: charset, viewport, title("Agent Orchestration Dashboard"), `<style>` 태그 자리
  - `<body>` 최상위 구조:
    ```
    <header>
      <h1>Agent Orchestration Dashboard</h1>
      <button id="theme-toggle">🌙 다크</button>   <!-- T7에서 이벤트 연결 -->
      <button id="shortcut-help-btn">? 도움말</button>  <!-- T11에서 이벤트 연결 -->
    </header>
    <div id="shortcut-help" style="display:none"><!-- T11에서 내용 채움 --></div>
    <main class="dashboard-grid">
      <section id="agent-cards">   <!-- AGENT CARDS SECTION -->
      <section id="task-list">     <!-- TASK LIST SECTION -->
      <section id="log-panel">     <!-- LOG PANEL SECTION -->
      <section id="strategy">      <!-- STRATEGY SECTION -->
    </main>
    ```
  - CSS: `dashboard-grid`를 CSS Grid 2열 2행으로 설정. 각 섹션에 테두리+패딩만.
  - 각 섹션 안에 `<h2>` 제목만 삽입 (내용은 이후 태스크에서 채움)

  **Must NOT do**:
  - 외부 CDN 로드 금지
  - 실제 에이전트 데이터 아직 넣지 말 것 (T1에서 담당)
  - 80줄 초과 금지

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: NO
  - **Parallel Group**: Wave 1 — 첫 번째 태스크 (다른 모든 태스크의 선행)
  - **Blocks**: T1, T2, T3, T4, T5
  - **Blocked By**: None (즉시 시작 가능)

  **References**:
  - CSS Grid 2열 레이아웃: `grid-template-columns: 1fr 1fr; grid-template-rows: auto auto;`

  **Acceptance Criteria**:

  QA Scenarios:
  ```
  Scenario: 4개 패널 골격 렌더링
    Tool: Playwright
    Steps:
      1. page.goto('file:///[프로젝트경로]/index.html')
      2. 콘솔 에러 리스너 설정
      3. page.locator('#agent-cards') 존재 확인
      4. page.locator('#task-list') 존재 확인
      5. page.locator('#log-panel') 존재 확인
      6. page.locator('#strategy') 존재 확인
      7. 콘솔 에러 0개 확인
    Expected Result: 4개 섹션 DOM 존재, 에러 0
    Evidence: .omo/evidence/task-T0-skeleton.png
  ```

  **Commit**: YES (Wave 1 완료 후 T1과 묶어)
  - Message: `feat(dashboard): scaffold layout and design tokens`

- [ ] T1. CSS 변수(디자인 토큰) + Mock 데이터 JS 블록

  **What to do**:
  - `index.html` `<style>` 태그 내 `:root` CSS 변수 정의:
    ```css
    --color-bg, --color-surface, --color-border,
    --color-text, --color-text-muted,
    --color-accent, --color-success, --color-error, --color-warning,
    --color-idle, --color-running, --color-done, --color-failed,
    --radius, --spacing-sm, --spacing-md, --spacing-lg,
    --font-size-sm, --font-size-base, --font-size-lg
    ```
  - `<script>` 태그 맨 위에 `const MOCK_AGENTS` 배열 (8개 에이전트 객체):
    ```js
    { id, name, role, status('idle'|'running'|'error'), lastRun, successRate, avgMs }
    ```
    에이전트 목록: planner, orchestrator, designer, developer, code-reviewer, verifier, security-auditor, observer
  - `const MOCK_TASKS` 배열 (6개 태스크 객체):
    ```js
    { id, title, status('pending'|'in-progress'|'done'|'failed'), agentId, startTime, endTime }
    ```
  - `const MOCK_LOGS` 배열 (초기 로그 5개):
    ```js
    { timestamp: new Date().toISOString(), agent: '...', message: '...' }
    ```
  - `const MOCK_STRATEGIES` 배열 (3개):
    ```js
    { id, name('위원회형'|'리더형'|'전문가 라우팅형'), description, selected: false }
    ```
  - 에이전트 토폴로지 엣지 정의:
    ```js
    const MOCK_TOPOLOGY = [ {from: 'planner', to: 'orchestrator'}, ... ]
    ```

  **Must NOT do**:
  - 실제 API 호출 금지
  - `var` 키워드 금지
  - localStorage 사용 금지

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: NO (T0 완료 후)
  - **Parallel Group**: Wave 1 — T0 다음
  - **Blocks**: T2, T3, T4, T5 (모두 이 데이터를 참조)
  - **Blocked By**: T0

  **References**:
  - `AGENTS.md` — 8개 에이전트 이름과 역할 목록

  **Acceptance Criteria**:

  QA Scenarios:
  ```
  Scenario: JS 변수 접근 가능
    Tool: Playwright
    Steps:
      1. page.goto('file:///[경로]/index.html')
      2. page.evaluate(() => MOCK_AGENTS.length) === 8 확인
      3. page.evaluate(() => MOCK_TASKS.length) >= 6 확인
      4. page.evaluate(() => MOCK_LOGS.length) >= 5 확인
      5. 콘솔 에러 0개 확인
    Expected Result: 모든 mock 데이터 접근 가능, 에러 0
    Evidence: .omo/evidence/task-T1-mockdata.png
  ```

  **Commit**: YES (T0과 묶어)
  - Message: `feat(dashboard): scaffold layout and design tokens`

- [ ] T2. 에이전트 카드 패널

  **What to do**:
  - `<!-- AGENT CARDS SECTION -->` 구역에 카드 그리드 추가
  - JS 함수 `renderAgentCards()`: `MOCK_AGENTS`를 순회하며 카드 HTML 생성 후 `#agent-cards`에 삽입
  - 각 카드 구성:
    ```html
    <div class="agent-card" data-agent-id="[id]">
      <div class="agent-card__header">
        <span class="agent-name">[name]</span>
        <span class="status-badge status--[status]">[status]</span>
      </div>
      <div class="agent-role">[role]</div>
      <div class="agent-last-run">마지막 실행: [lastRun]</div>
    </div>
    ```
  - CSS: `.agent-card` 카드 스타일, `.status-badge` 색상 (CSS 변수 `--color-idle/running/error` 사용)
  - `renderAgentCards()` 를 DOMContentLoaded에서 호출

  **Must NOT do**:
  - 인라인 `style=` 속성 사용 금지 (CSS 클래스로)
  - 성능 배지(T8) 미리 구현 금지 — Phase 2 항목
  - 클릭 이벤트 이미 붙이지 말 것 (T6에서 담당)

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (T3, T4, T5와 병렬)
  - **Parallel Group**: Wave 2
  - **Blocks**: T6
  - **Blocked By**: T0, T1

  **References**:
  - `T1`에서 정의한 `MOCK_AGENTS` 구조 참조

  **Acceptance Criteria**:

  QA Scenarios:
  ```
  Scenario: 에이전트 카드 8개 렌더링
    Tool: Playwright
    Steps:
      1. page.goto('file:///[경로]/index.html')
      2. page.locator('.agent-card').count() === 8 확인
      3. page.locator('.status-badge').first().textContent() 확인 (idle/running/error 중 하나)
      4. page.locator('.agent-name').first().textContent() truthy 확인
      5. 콘솔 에러 0개 확인
    Expected Result: 카드 8개, 각 카드에 이름+역할+상태 배지 표시
    Evidence: .omo/evidence/task-T2-agentcards.png

  Scenario: 긴 이름 처리 (엣지케이스)
    Tool: Playwright
    Steps:
      1. MOCK_AGENTS[0].name을 50자 문자열로 임시 변경 후 렌더링
      2. 카드 레이아웃 깨짐 없음 확인 (overflow hidden/ellipsis)
    Expected Result: 카드 너비 유지, 텍스트 잘림 처리
    Evidence: .omo/evidence/task-T2-longname.png
  ```

  **Commit**: NO (T3-T5와 묶어 Wave 2 완료 후)

- [ ] T3. 작업 상태 목록 패널

  **What to do**:
  - `<!-- TASK LIST SECTION -->` 구역에 추가 입력창 + 목록 추가
  - 상단: `<input id="task-input">` (작업 요약 입력) + `<select id="task-agent-select">` (에이전트 선택, MOCK_AGENTS 옵션) + `<button id="task-add">추가</button>`
  - JS 함수 `renderTaskList()`: `MOCK_TASKS`를 순회하여 행 생성
  - 각 행:
    ```html
    <div class="task-item" data-task-id="[id]">
      <span class="task-title">[title]</span>
      <span class="task-status status--[status]">[status]</span>
      <span class="task-agent">[agentId]</span>
      <button class="task-delete" data-task-id="[id]">×</button>
    </div>
    ```
  - Empty state: 목록이 비면 "등록된 작업이 없습니다" 텍스트 표시
  - CSS: 행 스타일, 상태별 색상 (CSS 변수 사용)
  - `renderTaskList()` DOMContentLoaded에서 호출

  **Must NOT do**:
  - 작업 편집(인라인/모달) 구현 금지
  - 추가/삭제 버튼 실제 동작 이벤트는 T6에서 붙일 것 — 이 태스크는 렌더링만

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (T2, T4, T5와 병렬)
  - **Parallel Group**: Wave 2
  - **Blocks**: T6
  - **Blocked By**: T0, T1

  **Acceptance Criteria**:

  QA Scenarios:
  ```
  Scenario: 작업 목록 렌더링
    Tool: Playwright
    Steps:
      1. page.goto('file:///[경로]/index.html')
      2. page.locator('.task-item').count() >= 6 확인
      3. page.locator('.task-delete').first() 존재 확인
      4. page.locator('input[placeholder]') 또는 입력창 존재 확인
      5. 콘솔 에러 0개 확인
    Expected Result: 6개 이상 작업 행, 삭제 버튼, 추가 입력창 표시
    Evidence: .omo/evidence/task-T3-tasklist.png

  Scenario: Empty state
    Tool: Playwright
    Steps:
      1. MOCK_TASKS를 [] 로 임시 설정 후 렌더링
      2. "등록된 작업이 없습니다" 텍스트 확인
    Expected Result: Empty state 메시지 표시
    Evidence: .omo/evidence/task-T3-emptystate.png
  ```

  **Commit**: NO (T2, T4, T5와 묶어 Wave 2 완료 후)
  - Message: `feat(dashboard): implement 4 core panels with mock data`

- [ ] T4. 로그/메모 패널

  **What to do**:
  - `<!-- LOG PANEL SECTION -->` 구역에 로그 목록 + 입력 영역 추가
  - 로그 목록:
    ```html
    <div id="log-list">
      <div class="log-entry">
        <span class="log-timestamp">[timestamp]</span>
        <span class="log-agent">[agent]</span>
        <span class="log-message">[message]</span>
      </div>
    </div>
    ```
  - 하단 입력 영역:
    ```html
    <div class="log-input-area">
      <input id="memo-input" placeholder="메모 입력 후 Enter 또는 추가 클릭">
      <button id="memo-add">추가</button>
      <button id="log-clear">클리어</button>
    </div>
    ```
  - JS 함수 `renderLogs()`: `MOCK_LOGS`를 순회하여 초기 로그 표시, 목록 하단 고정 스크롤
  - 로그 최대 100개 초과 시 가장 오래된 것부터 제거
  - CSS: 모노스페이스 폰트, 타임스탬프 흐린색, 스크롤 영역 고정 높이
  - `renderLogs()` DOMContentLoaded에서 호출

  **Must NOT do**:
  - 메모 추가/클리어 실제 이벤트는 T6에서 — 이 태스크는 렌더링만
  - 로그 검색/필터 구현 금지

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (T2, T3, T5와 병렬)
  - **Parallel Group**: Wave 2
  - **Blocks**: T6
  - **Blocked By**: T0, T1

  **Acceptance Criteria**:

  QA Scenarios:
  ```
  Scenario: 초기 로그 5개 렌더링
    Tool: Playwright
    Steps:
      1. page.goto('file:///[경로]/index.html')
      2. page.locator('.log-entry').count() >= 5 확인
      3. page.locator('.log-timestamp').first().textContent() ISO 형식 확인
      4. page.locator('#memo-input') 존재 확인
      5. page.locator('#log-clear') 존재 확인
      6. 콘솔 에러 0개 확인
    Expected Result: 로그 5개 이상, 입력창+버튼 존재
    Evidence: .omo/evidence/task-T4-logpanel.png
  ```

  **Commit**: NO (Wave 2 완료 후 묶어)

- [ ] T5. 모델 전략 체크리스트 패널

  **What to do**:
  - `<!-- STRATEGY SECTION -->` 구역에 전략 카드 목록 추가
  - JS 함수 `renderStrategies()`: `MOCK_STRATEGIES`를 순회하여 카드 생성
  - 각 전략 카드:
    ```html
    <div class="strategy-card" data-strategy-id="[id]">
      <label>
        <input type="radio" name="strategy" value="[id]">
        <span class="strategy-name">[name]</span>
      </label>
      <p class="strategy-desc">[description]</p>
    </div>
    ```
  - 전략 3개 설명 (mock 데이터에 포함):
    - 위원회형: "모든 에이전트가 동등하게 투표하여 결정"
    - 리더형: "오케스트레이터가 방향을 결정하고 하위 에이전트에 지시"
    - 전문가 라우팅형: "태스크 유형에 따라 적합한 전문 에이전트로 자동 라우팅"
  - CSS: 선택된 카드 강조 (`:checked` + 인접 선택자 또는 JS 클래스 토글)
  - `renderStrategies()` DOMContentLoaded에서 호출

  **Must NOT do**:
  - 전략 선택 시 다른 패널에 영향 주지 말 것 — 시각적 하이라이트만 (T6에서 이벤트 연결)
  - 전략 설명 모달 구현 금지

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (T2, T3, T4와 병렬)
  - **Parallel Group**: Wave 2
  - **Blocks**: T6
  - **Blocked By**: T0, T1

  **Acceptance Criteria**:

  QA Scenarios:
  ```
  Scenario: 전략 3개 렌더링 및 선택
    Tool: Playwright
    Steps:
      1. page.goto('file:///[경로]/index.html')
      2. page.locator('.strategy-card').count() === 3 확인
      3. page.locator('input[name="strategy"]').first().click()
      4. page.locator('.strategy-card.selected') 또는 :checked 상태 확인
      5. 콘솔 에러 0개 확인
    Expected Result: 3개 전략 카드, 라디오 클릭 시 하이라이트
    Evidence: .omo/evidence/task-T5-strategy.png
  ```

  **Commit**: NO (Wave 2 완료 후 T2-T5 묶어)
  - Message: `feat(dashboard): implement 4 core panels with mock data`

- [ ] T6. 인터랙션 통합

  **What to do**:
  - `<script>` 하단에 이벤트 리스너 블록 추가 (`<!-- INTERACTIONS -->` 주석 구분)

  **에이전트 상태 토글**:
  - `.agent-card` 클릭 → 해당 에이전트 `status` 순환 (idle→running→error→idle)
  - 카드의 `.status-badge` 클래스와 텍스트 업데이트

  **작업 추가**:
  - 추가 버튼 클릭 또는 `Enter` 키 → 입력값+선택된 에이전트로 새 task 객체 생성 → `MOCK_TASKS.push()` → `renderTaskList()` 재호출
  - 빈 입력 시: 입력창 테두리 빨간색으로 경고 후 추가 안 함

  **작업 삭제**:
  - `.task-delete` 클릭 → `MOCK_TASKS`에서 해당 id 제거 → `renderTaskList()` 재호출

  **메모 추가**:
  - 추가 버튼 클릭 또는 `Enter` → 현재 시각 ISO 타임스탬프 + "사용자 메모" 에이전트명으로 로그 항목 생성 → `MOCK_LOGS.push()` → `renderLogs()` 재호출 → 입력창 초기화

  **로그 클리어**:
  - 클리어 버튼 클릭 → `MOCK_LOGS.length = 0` → `renderLogs()` 재호출

  **전략 선택 하이라이트**:
  - `input[name="strategy"]` change 이벤트 → 모든 `.strategy-card` 에서 `.selected` 제거 → 선택된 카드에 `.selected` 추가

  **Must NOT do**:
  - localStorage 저장 금지
  - 이미 T2-T5에서 구현한 render 함수 재구현 금지 — 기존 함수 호출만

  **Recommended Agent Profile**:
  - **Category**: `unspecified-low`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: NO (T2-T5 모두 완료 후)
  - **Parallel Group**: Wave 3
  - **Blocks**: T7-T11 (Phase 2)
  - **Blocked By**: T2, T3, T4, T5

  **Acceptance Criteria**:

  QA Scenarios:
  ```
  Scenario: 에이전트 상태 토글
    Tool: Playwright
    Steps:
      1. page.goto('file:///[경로]/index.html')
      2. 첫 번째 .agent-card 의 초기 status 텍스트 기록
      3. page.locator('.agent-card').first().click()
      4. status 텍스트가 변경됐는지 확인 (idle→running 또는 다음 상태)
    Expected Result: 클릭 시 상태 변경
    Evidence: .omo/evidence/task-T6-toggle.png

  Scenario: 작업 추가/삭제
    Tool: Playwright
    Steps:
      1. 초기 .task-item 개수 기록 (N)
      2. #task-input 에 "테스트 작업" 입력, 추가 버튼 클릭
      3. .task-item 개수 N+1 확인
      4. 새로 추가된 행의 .task-delete 클릭
      5. .task-item 개수 N 복원 확인
    Expected Result: 추가/삭제 정상 동작
    Evidence: .omo/evidence/task-T6-taskcrud.png

  Scenario: 빈 입력 방지
    Tool: Playwright
    Steps:
      1. 입력창 비운 채 추가 버튼 클릭
      2. 작업 개수 변화 없음 확인
      3. 입력창 border 색상 변경 확인 (경고)
    Expected Result: 빈 입력 시 추가 안 됨, 경고 표시
    Evidence: .omo/evidence/task-T6-validation.png
  ```

  **Commit**: YES
  - Message: `feat(dashboard): add panel interactions`
  - Files: `index.html`

- [ ] T7. 다크/라이트 모드 토글

  **What to do**:
  - `<header>` 에 이미 있는 토글 버튼(`#theme-toggle`)에 이벤트 리스너 추가
  - `document.documentElement`에 `.dark` 클래스 토글
  - CSS: `.dark` 클래스 하에서 `:root` 변수 오버라이드:
    ```css
    .dark { --color-bg: #1a1a2e; --color-surface: #16213e; --color-text: #e0e0e0; ... }
    ```
  - 버튼 아이콘/텍스트: 라이트 모드 → "🌙 다크", 다크 모드 → "☀️ 라이트"
  - 초기 상태: 라이트 모드

  **Must NOT do**:
  - localStorage로 테마 저장 금지 (새로고침 리셋)
  - CSS 변수 외에 개별 요소 색상 직접 변경 금지

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (T8, T9, T10, T11과 병렬)
  - **Parallel Group**: Wave 4
  - **Blocked By**: T6

  **Acceptance Criteria**:

  QA Scenarios:
  ```
  Scenario: 다크모드 전환
    Tool: Playwright
    Steps:
      1. page.goto('file:///[경로]/index.html')
      2. 초기 배경색 기록
      3. page.locator('#theme-toggle').click()
      4. document.documentElement.classList.contains('dark') === true 확인
      5. 배경색 변경 확인
      6. 버튼 텍스트 "☀️ 라이트" 포함 확인
    Expected Result: 다크모드 전환, 버튼 텍스트 변경
    Evidence: .omo/evidence/task-T7-darkmode.png
  ```

  **Commit**: NO (T7-T11 묶어)

- [ ] T8. 에이전트 성능 지표 배지

  **What to do**:
  - `renderAgentCards()` 함수 수정: 각 카드에 성능 배지 추가
  - 배지 구성 (MOCK_AGENTS의 `successRate`, `avgMs` 사용):
    ```html
    <div class="agent-metrics">
      <span class="metric-badge metric--success">[successRate]%</span>
      <span class="metric-badge metric--speed">[avgMs]ms</span>
    </div>
    ```
  - CSS: 배지 색상 — 성공률 80% 이상: 초록, 50-80%: 노랑, 50% 미만: 빨강

  **Must NOT do**:
  - 그래프/차트 컴포넌트 구현 금지 (배지만)

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (T7, T9, T10, T11과 병렬)
  - **Parallel Group**: Wave 4
  - **Blocked By**: T6

  **Acceptance Criteria**:

  QA Scenarios:
  ```
  Scenario: 성능 배지 표시
    Tool: Playwright
    Steps:
      1. page.goto('file:///[경로]/index.html')
      2. page.locator('.metric-badge').count() >= 16 확인 (에이전트 8개 × 2개 배지)
      3. page.locator('.metric--success').first().textContent() "%" 포함 확인
    Expected Result: 모든 카드에 성공률+속도 배지 표시
    Evidence: .omo/evidence/task-T8-badges.png
  ```

  **Commit**: NO (T7-T11 묶어)

- [ ] T9. 에이전트 토폴로지 다이어그램 (SVG)

  **What to do**:
  - `<main>` 아래 또는 별도 `<section id="topology">` 에 SVG 다이어그램 추가
  - `MOCK_TOPOLOGY` 엣지 배열을 기반으로 SVG 동적 생성
  - 레이아웃: 에이전트 8개를 원형 또는 계층형으로 위치 계산 (순수 JS 수학 계산)
  - SVG 요소: 원(`<circle>`) + 이름(`<text>`) + 화살표 선(`<line>` + `<marker>`)
  - JS 함수 `renderTopology()`: SVG 생성 후 `#topology` 에 삽입
  - DOMContentLoaded에서 호출

  **Must NOT do**:
  - D3.js 등 외부 라이브러리 사용 금지 — 순수 SVG + JS
  - 드래그/줌 인터랙션 구현 금지 (정적 표시만)

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: SVG 좌표 계산 + 동적 DOM 생성으로 복잡도 높음
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (T7, T8, T10, T11과 병렬)
  - **Parallel Group**: Wave 4
  - **Blocked By**: T6

  **Acceptance Criteria**:

  QA Scenarios:
  ```
  Scenario: SVG 토폴로지 렌더링
    Tool: Playwright
    Steps:
      1. page.goto('file:///[경로]/index.html')
      2. page.locator('#topology svg') 존재 확인
      3. page.locator('#topology circle').count() === 8 확인
      4. page.locator('#topology line').count() >= 3 확인 (최소 3개 엣지)
      5. 콘솔 에러 0개 확인
    Expected Result: SVG에 원 8개+라인 존재, 에러 없음
    Evidence: .omo/evidence/task-T9-topology.png
  ```

  **Commit**: NO (T7-T11 묶어)

- [ ] T10. 작업 타임라인 뷰 (CSS Grid 간트)

  **What to do**:
  - `<section id="timeline">` 추가 (대시보드 아래 전체 너비)
  - `<h2>작업 타임라인</h2>` + CSS Grid 기반 간트 차트
  - JS 함수 `renderTimeline()`: `MOCK_TASKS`에서 `startTime`, `endTime` 읽어 relative width 계산
  - 각 행:
    ```html
    <div class="timeline-row">
      <span class="timeline-label">[title] ([agentId])</span>
      <div class="timeline-track">
        <div class="timeline-bar status--[status]" style="left:[%]; width:[%]"></div>
      </div>
    </div>
    ```
  - mock 데이터에 `startTime`/`endTime` 없는 경우: 상대적 위치 하드코딩 허용
  - CSS: `.timeline-bar` 색상은 CSS 변수 상태 색상 재사용

  **Must NOT do**:
  - 인터랙티브 줌/스크롤 구현 금지
  - 실제 시간 기반 애니메이션 금지

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: CSS Grid 비율 계산 + 동적 렌더링
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (T7, T8, T9, T11과 병렬)
  - **Parallel Group**: Wave 4
  - **Blocked By**: T6

  **Acceptance Criteria**:

  QA Scenarios:
  ```
  Scenario: 타임라인 렌더링
    Tool: Playwright
    Steps:
      1. page.goto('file:///[경로]/index.html')
      2. page.locator('#timeline') 존재 확인
      3. page.locator('.timeline-row').count() >= 6 확인
      4. page.locator('.timeline-bar').first() 너비 > 0 확인
    Expected Result: 6개 이상 행, 각 행에 바 표시
    Evidence: .omo/evidence/task-T10-timeline.png
  ```

  **Commit**: NO (T7-T11 묶어)

- [ ] T11. 키보드 단축키

  **What to do**:
  - `document.addEventListener('keydown', ...)` 단일 핸들러로 관리
  - 구현할 단축키 5개:
    | 단축키 | 동작 |
    |--------|------|
    | `Alt+D` | 다크/라이트 모드 토글 |
    | `Alt+C` | 로그 클리어 |
    | `Alt+M` | 메모 입력창 포커스 |
    | `Alt+T` | 작업 입력창 포커스 |
    | `?` (단독 키) | 단축키 도움말 오버레이 표시/숨기기 |
  - 도움말 오버레이: `<div id="shortcut-help">` — 기본 `display:none`, `?` 키로 토글
  - 우측 상단 `<header>` 에 "? 도움말" 버튼 추가

  **Must NOT do**:
  - `Ctrl+S` 저장 등 브라우저 기본 동작 오버라이드 금지
  - 10개 이상의 단축키 구현 금지 (5개만)

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (T7, T8, T9, T10과 병렬)
  - **Parallel Group**: Wave 4
  - **Blocked By**: T6

  **Acceptance Criteria**:

  QA Scenarios:
  ```
  Scenario: Alt+C 로그 클리어
    Tool: Playwright
    Steps:
      1. page.goto('file:///[경로]/index.html')
      2. .log-entry 초기 개수 >= 5 확인
      3. page.keyboard.press('Alt+c')
      4. .log-entry 개수 === 0 확인
    Expected Result: 단축키로 로그 클리어
    Evidence: .omo/evidence/task-T11-shortcut-clear.png

  Scenario: ? 도움말 오버레이
    Tool: Playwright
    Steps:
      1. page.keyboard.press('?')
      2. #shortcut-help display !== 'none' 확인
      3. page.keyboard.press('?')
      4. #shortcut-help display === 'none' 확인
    Expected Result: ? 키로 도움말 토글
    Evidence: .omo/evidence/task-T11-shortcut-help.png
  ```

  **Commit**: YES (T7-T11 묶어)
  - Message: `feat(dashboard): add enhancements (dark mode, badges, topology, timeline, shortcuts)`
  - Files: `index.html`

---

## Final Verification Wave

> 3개 리뷰 에이전트를 병렬 실행. 전원 APPROVE 후 사용자 최종 승인.
> **사용자 승인 없이 완료 선언 금지.**

- [ ] F1. **계획 준수 감사**

  **What to do**: `index.html`을 읽고 Must Have/Must NOT Have 각 항목을 실제 코드에서 확인. 외부 CDN `<script src>` 태그 검색, fetch/XHR 코드 검색, `var` 키워드 검색. 4개 패널 섹션 주석(`<!-- AGENT CARDS SECTION -->` 등) 존재 여부 확인. MOCK_AGENTS 8개, MOCK_TASKS 6개, MOCK_LOGS 5개 상수 존재 확인.

  **Recommended Agent Profile**:
  - **Category**: `oracle` (read-only verification)
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (F2, F3과 병렬)
  - **Parallel Group**: Wave FINAL
  - **Blocked By**: T7, T8, T9, T10, T11

  **Acceptance Criteria**:
  ```
  Scenario: Must Have/Must NOT Have 검증
    Tool: Bash (grep)
    Steps:
      1. grep -n "cdn\|cdnjs\|jsdelivr\|unpkg" index.html → 0건 확인
      2. grep -n "fetch\|XMLHttpRequest" index.html → 0건 확인
      3. grep -n "\bvar\b" index.html → 0건 확인
      4. grep -n "AGENT CARDS SECTION\|TASK LIST SECTION\|LOG PANEL SECTION\|STRATEGY SECTION" index.html → 4건 확인
      5. grep -n "MOCK_AGENTS\|MOCK_TASKS\|MOCK_LOGS\|MOCK_STRATEGIES" index.html → 4건 이상 확인
    Expected Result: Must Have [5/5] | Must NOT Have [3/3] | VERDICT: APPROVE
    Evidence: .omo/evidence/final-F1-audit.txt
  ```

  Output: `Must Have [N/N] | Must NOT Have [N/N] | VERDICT: APPROVE/REJECT`

- [ ] F2. **코드 품질 리뷰**

  **What to do**: `index.html` 전체 검토. `var` 사용 여부, 인라인 이벤트 핸들러(`onclick=`), 하드코딩 스타일(`style="color:..."` 등), 중복 CSS 규칙, 섹션 주석 누락 여부 점검. JS 함수 각각의 코드 줄 수 계산 — 단일 함수 80줄 초과 플래그.

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (F1, F3과 병렬)
  - **Parallel Group**: Wave FINAL
  - **Blocked By**: T7, T8, T9, T10, T11

  **Acceptance Criteria**:
  ```
  Scenario: 코드 품질 기준 통과
    Tool: Bash + Read
    Steps:
      1. index.html 전체 읽기
      2. `var ` 키워드 개수 확인 → 0
      3. `onclick=` 패턴 개수 확인 → 0
      4. `style="` 패턴 중 색상/크기 하드코딩 개수 확인 → 0 (레이아웃 style 제외)
      5. 각 render* 함수 줄 수 계산 → 80줄 이하 확인
    Expected Result: Issues [0] | VERDICT: APPROVE
    Evidence: .omo/evidence/final-F2-quality.txt
  ```

  Output: `Issues [N] | VERDICT: APPROVE/REJECT`

- [ ] F3. **실제 QA**

  **What to do**: Playwright로 `file://index.html` 열고 전체 시나리오 실행. 콘솔 에러 0 확인. 각 태스크(T2-T11)의 QA Scenario를 순서대로 재실행. 최종 통합 시나리오(모든 기능을 연속으로 사용하는 워크플로) 추가 실행.

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
  - **Skills**: [`playwright`]

  **Parallelization**:
  - **Can Run In Parallel**: YES (F1, F2와 병렬)
  - **Parallel Group**: Wave FINAL
  - **Blocked By**: T7, T8, T9, T10, T11

  **Acceptance Criteria**:
  ```
  Scenario: 전체 통합 워크플로
    Tool: Playwright
    Steps:
      1. page.goto('file:///[경로]/index.html') — 콘솔 에러 리스너 설정
      2. 4개 패널 섹션 DOM 존재 확인 (#agent-cards, #task-list, #log-panel, #strategy)
      3. .agent-card 개수 === 8 확인
      4. .agent-card 첫 번째 클릭 → status 변경 확인
      5. 작업 입력창에 "통합테스트" 입력 → 추가 버튼 클릭 → 행 추가 확인
      6. 추가된 행 삭제 버튼 클릭 → 행 제거 확인
      7. #memo-input 에 "테스트 메모" 입력 → Enter → log-entry 추가 확인
      8. strategy radio 첫 번째 클릭 → .selected 클래스 추가 확인
      9. #theme-toggle 클릭 → .dark 클래스 토글 확인
      10. Alt+C 입력 → log-entry 개수 === 0 확인
      11. #topology svg 존재 + circle 8개 확인
      12. #timeline .timeline-row 개수 >= 6 확인
      13. 콘솔 에러 최종 개수 === 0 확인
      14. 전체 스크린샷 저장
    Expected Result: Scenarios [13/13] | Console Errors [0] | VERDICT: APPROVE
    Evidence: .omo/evidence/final-F3-qa-full.png
  ```

  Output: `Scenarios [N/N] | Console Errors [0] | VERDICT: APPROVE/REJECT`

---

## Commit Strategy
- **T0-T1 완료 후**: `feat(dashboard): scaffold layout and design tokens`
- **T2-T5 완료 후**: `feat(dashboard): implement 4 core panels with mock data`
- **T6 완료 후**: `feat(dashboard): add panel interactions`
- **T7-T11 완료 후**: `feat(dashboard): add enhancements (dark mode, badges, topology, timeline, shortcuts)`

## Success Criteria
```bash
# 브라우저에서 파일 열기
open index.html   # Expected: 4개 패널 렌더링, 콘솔 에러 0
```

### Final Checklist
- [ ] 4개 핵심 패널 렌더링 (에이전트 카드 8개, 작업 ≥6, 로그 ≥5개, 전략 3개)
- [ ] 콘솔 에러 0개
- [ ] 외부 CDN 없음 (`grep -n "cdn\|cdnjs\|jsdelivr" index.html` → 0건)
- [ ] 에이전트 상태 토글 동작
- [ ] 작업 추가/삭제 동작
- [ ] 메모 입력+클리어 동작
- [ ] 전략 선택 하이라이트 동작
- [ ] 다크/라이트 모드 토글 동작
- [ ] 성능 배지 표시
- [ ] 토폴로지 SVG 렌더링
- [ ] 타임라인 뷰 렌더링
- [ ] 키보드 단축키 3개 동작
