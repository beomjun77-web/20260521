# 에이전트 역할 정리

이 프로젝트의 에이전트는 `agent_team.md`를 기준으로 아래 역할을 맡습니다.

## 역할 목록

| 파일 | 역할 | 핵심 책임 |
|---|---|---|
| `.opencode/agents/planner.md` | 제품 전략가 | PRD, 우선순위, 사용자 시나리오, 수락 조건 정의 |
| `.opencode/agents/orchestrator.md` | 오케스트레이터 | 에이전트 순서, 의존성, 실패 복구, 라우팅 조율 |
| `.opencode/agents/designer.md` | 디자이너 | 정보 구조, UI/UX, 컴포넌트 사양, 상태 전환 설계 |
| `.opencode/agents/developer.md` | 프론트엔드/백엔드 개발자 | 실행 가능한 코드, API, 상태 관리, 배포 구현 |
| `.opencode/agents/code-reviewer.md` | 코드 리뷰어 | 구조적 결함, 유지보수성 문제, 규약 위반 검토 |
| `.opencode/agents/verifier.md` | 검증자(QA) | 기능, 경계값, 성능, 회귀, 자동화 검증 |
| `.opencode/agents/security-auditor.md` | 보안/감사 담당자 | 권한, 민감정보, 감사 로그, 위협 점검 |
| `.opencode/agents/observer.md` | 운영 관찰자 | 로그, 메트릭, 트레이싱, 알림, 운영 가시성 설계 |

## 운영 원칙

- 모든 에이전트는 입력/출력/수락 기준을 명시한 뒤 작업합니다.
- 산출물은 PRD → 디자인 → 구현 → QA 순으로 연결 가능해야 합니다.
- 의존성이 있는 작업은 오케스트레이터가 순서를 강제합니다.
- 완료 선언 전에는 검증자 또는 리뷰어 확인을 거칩니다.
