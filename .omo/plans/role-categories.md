# oh-my-openagent 역할 카드 커스텀 카테고리 추가

## TL;DR

> **목표**: `role-card.md`의 5개 역할을 `oh-my-openagent.json` `categories` 섹션에 추가한다.
>
> **Deliverables**:
> - `~/.config/opencode/oh-my-openagent.json` — `categories` 블록에 5개 항목 추가
>
> **Estimated Effort**: Quick  
> **Parallel Execution**: NO — 단일 파일, 단일 태스크  
> **Critical Path**: Task 1 → F1

---

## Context

### Original Request
`role-card.md`의 5개 역할(기획자·디자이너·개발자·코드 리뷰어·검증자)을 oh-my-openagent 프로젝트 설정 형식의 커스텀 카테고리로 추가해 달라는 요청.

### 역할 → 카테고리 매핑 설계

| role-card 역할 | 카테고리 slug | 모델 선택 근거 |
|---|---|---|
| 적극적인 기획자 | `planner` | 리서치·문서 작성 → claude-sonnet (writing 계열) |
| 디자이너 | `designer` | UI/UX 시각화 → claude-sonnet (visual-engineering 계열) |
| 유능한 개발자 | `developer` | 코드 생성·아키텍처 → gpt-5.3-codex medium (build agent 동일) |
| 코드 리뷰어 | `code-reviewer` | 비판적 분석, 읽기 전용 → gpt-5.5 high (oracle 계열) |
| 검증자 | `verifier` | E2E/QA 테스트, Playwright → claude-sonnet |

### 파일 위치
- **대상**: `/Users/beomjun/.config/opencode/oh-my-openagent.json`
- **삽입 위치**: 기존 `"writing"` 카테고리 블록 **바로 뒤**

---

## Work Objectives

### Core Objective
`oh-my-openagent.json`의 `categories` 객체에 5개의 커스텀 카테고리를 추가한다.

### Concrete Deliverables
- `/Users/beomjun/.config/opencode/oh-my-openagent.json` 수정 완료 (카테고리 5개 추가)

### Must Have
- 5개 카테고리 모두 추가: `planner`, `designer`, `developer`, `code-reviewer`, `verifier`
- 각 카테고리에 `model` 및 `fallback_models` 포함
- 기존 카테고리 및 `agents` 블록은 **변경 없음**
- JSON 문법 유효성 유지

### Must NOT Have
- 기존 카테고리(`visual-engineering`, `ultrabrain`, `deep` 등) 삭제·변경 금지
- `agents` 섹션 수정 금지
- 주석 추가 금지 (JSON 표준 위반)

---

## TODOs

- [x] 1. `oh-my-openagent.json`에 5개 커스텀 카테고리 추가

  **What to do**:

  `/Users/beomjun/.config/opencode/oh-my-openagent.json` 파일을 열고,
  `"writing"` 카테고리 블록 바로 뒤에 아래 JSON 블록을 추가한다.

  **삽입할 내용** (기존 `"writing"` 뒤에 쉼표 추가 후 붙이기):

  ```json
    "planner": {
      "model": "anthropic/claude-sonnet-4-6",
      "fallback_models": [
        {
          "model": "openai/gpt-5.5",
          "variant": "medium"
        }
      ]
    },
    "designer": {
      "model": "anthropic/claude-sonnet-4-6",
      "fallback_models": [
        {
          "model": "openai/gpt-5.5",
          "variant": "medium"
        }
      ]
    },
    "developer": {
      "model": "openai/gpt-5.3-codex",
      "variant": "medium",
      "fallback_models": [
        {
          "model": "anthropic/claude-sonnet-4-6"
        }
      ]
    },
    "code-reviewer": {
      "model": "openai/gpt-5.5",
      "variant": "high",
      "fallback_models": [
        {
          "model": "anthropic/claude-sonnet-4-6"
        }
      ]
    },
    "verifier": {
      "model": "anthropic/claude-sonnet-4-6",
      "fallback_models": [
        {
          "model": "openai/gpt-5.5",
          "variant": "medium"
        }
      ]
    }
  ```

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: NO
  - **Parallel Group**: Wave 1 (단독)
  - **Blocks**: F1
  - **Blocked By**: None

  **References**:
  - `/Users/beomjun/.config/opencode/oh-my-openagent.json` — 기존 포맷 참고 (특히 `"writing"` 카테고리 패턴)

  **Acceptance Criteria**:
  - [ ] JSON 파싱 오류 없음: `cat ~/.config/opencode/oh-my-openagent.json | python3 -m json.tool` → 오류 없음
  - [ ] 5개 카테고리 존재 확인: 결과에 `planner`, `designer`, `developer`, `code-reviewer`, `verifier` 포함

  **QA Scenarios**:

  ```
  Scenario: JSON 유효성 검증
    Tool: Bash
    Steps:
      1. python3 -m json.tool ~/.config/opencode/oh-my-openagent.json
    Expected Result: 오류 없이 pretty-print 출력됨
    Evidence: .omo/evidence/task-1-json-valid.txt

  Scenario: 5개 카테고리 존재 확인
    Tool: Bash
    Steps:
      1. cat ~/.config/opencode/oh-my-openagent.json | python3 -c "import sys,json; d=json.load(sys.stdin); cats=d['categories']; [print(k) for k in ['planner','designer','developer','code-reviewer','verifier'] if k in cats]"
    Expected Result: 5줄 출력 (planner / designer / developer / code-reviewer / verifier)
    Evidence: .omo/evidence/task-1-categories-present.txt

  Scenario: 기존 카테고리 보존 확인
    Tool: Bash
    Steps:
      1. cat ~/.config/opencode/oh-my-openagent.json | python3 -c "import sys,json; d=json.load(sys.stdin); cats=d['categories']; print(len([k for k in ['visual-engineering','ultrabrain','deep','artistry','quick','unspecified-low','unspecified-high','writing'] if k in cats]))"
    Expected Result: 8
    Evidence: .omo/evidence/task-1-existing-preserved.txt
  ```

  **Commit**: YES
  - Message: `feat(config): add 5 role-based custom categories to oh-my-openagent`
  - Files: `~/.config/opencode/oh-my-openagent.json`

---

## Final Verification Wave

- [x] F1. **Plan Compliance Audit** — `oracle`
  JSON 파일 읽기. Must Have 5개 카테고리 존재 확인. 기존 카테고리 8개 보존 확인. JSON 유효성 확인.
  Output: `Must Have [N/5] | Existing [N/8] | JSON VALID | VERDICT: APPROVE/REJECT`

---

## Commit Strategy

- **1**: `feat(config): add 5 role-based custom categories to oh-my-openagent` — `~/.config/opencode/oh-my-openagent.json`

---

## Success Criteria

```bash
python3 -m json.tool ~/.config/opencode/oh-my-openagent.json  # Expected: 오류 없음
# Expected: planner, designer, developer, code-reviewer, verifier 키 존재
```
