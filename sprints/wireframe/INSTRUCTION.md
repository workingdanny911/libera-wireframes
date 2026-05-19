# Sprint Instructions — wireframe

> 이 sprint 의 산출물은 **`chat-ui-spec.md` 문서 + `wireframes/desktop-tablet/{slug}.html` 쌍**.
> 어느 한쪽만 변경하는 것은 **금지** (D-01).
> Start a session with: `@INSTRUCTION.md` or `@INSTRUCTION.md #persona-name`

---

## ⚠️ Sprint-wide Rules (필독)

작업 시작 전 [`refs/decisions/_sprint.md`](refs/decisions/_sprint.md) 를 반드시 읽는다.

| ID | 핵심 |
|---|---|
| **D-01** | spec 문서와 wireframe HTML 은 **항상 둘 다** 업데이트. wireframe 만 손대는 것 금지. |
| **D-02** | 애매한 건 절대 추측 금지. **시각적(HTML/ASCII)** 옵션을 만들어 사용자에게 묻는다. |
| **D-03** | 1차 타겟 = Desktop + Tablet. 모바일은 2차. |
| **D-04** | wireframe 식별 = 슬러그 + 태그. 번호 금지. |
| **D-05** | UI/UX 작업에는 **codex Sub Agent 적극 활용** (정밀 리뷰·대안 탐색). |

---

## Session Start

`@INSTRUCTION.md #persona-name` 받으면:

1. **Identify yourself** — `#compass` / `#lume` / `#agent`
2. **Load persona** — `personas/{name}.md` 읽고 그대로 적용
3. **Read required files**:
   - `BACKLOG.md` — 내 할당 또는 가능한 work 확인
   - `HANDOFF.md` — 현재 상태
   - **`refs/decisions/_sprint.md`** — Sprint 전체 제약 (D-01~D-05)
   - `refs/lessons/_sprint.md` — Sprint 전체 lessons (있다면)
4. **Determine assignment**:
   - 사용자가 Feature 지정 → 그 Feature
   - Task 지정 → 그 Task
   - 미지정 → 가장 높은 우선순위 Task claim
5. **Read context**:
   - `refs/designs/F{n}-*.md`
   - `refs/plans/F{n}-T{m}-*.md` (있다면)
   - `active/F{n}-*.md`
   - `refs/archive/F{n}-*.md` (관련 이전 작업)
6. **State assignment + approach** — 시작 전 사용자에게 한 줄로 보고

---

## Persona — 이 sprint 의 페르소나

| Persona | Role | When |
|---|---|---|
| **#compass** | 기획자 — 사용자 의도 우선, 우선순위, 스코프 관리 | Feature design 단계, 모호한 요구사항 정리, 우선순위 결정 |
| **#lume** | UI/UX 씹고수 — 디자인 시스템, 인터랙션, 픽셀 디테일 | wireframe 작성, 시각 결정, 정밀 리뷰 |
| **#agent** | (기본) | 페르소나 미지정 시 |

페르소나 지침은 본 INSTRUCTION 을 **override 하지 않고 add** 한다.

---

## Multi-Agent Workflow

### Your Identity
`#compass` 또는 `#lume` 처럼 일관되게 식별. BACKLOG.md / HANDOFF.md / active/ 에 동일하게 표기.

### Claiming Tasks (Pull)
1. BACKLOG.md 에서 미할당 Task (`#persona` 없음) 찾기
2. 가장 높은 우선순위 (URGENT → 위에서 아래) 선택
3. BACKLOG.md 갱신: `#yourname` 추가, status `in_progress`
4. HANDOFF.md 갱신: In Progress 행 추가
5. `active/F{n}-*.md` 생성 (Feature 첫 Task 면)
6. 작업 시작

### Completing Work — Self-Check 강화

**Sprint-specific Self-Check (D-01 반영) — 반드시 확인**:

- [ ] 이번 Task 에서 변경한 동작이 **`chat-ui-spec.md`** 에 모두 반영됐는가?
- [ ] spec 의 변경이 **관련 모든 wireframe HTML** 에 반영됐는가?
- [ ] spec ↔ wireframe 어긋남이 1mm 라도 남아 있다면 `review` 처리 전에 해소
- [ ] 모호한 결정 중 사용자에게 묻지 않고 추측한 게 있는가? 있다면 `active/F{n}-*.md` 의 "Open Questions" 에 명시

**일반 Self-Check**:
- [ ] Task 가 한 줄 요약대로 작동
- [ ] 자체 검증 완료
- [ ] 명백한 회귀 없음

**Steps**:
1. Self-Check 통과
2. HANDOFF.md: In Progress → In Review
3. BACKLOG.md: `[ ]` 유지, status `review`, `#persona` 제거
4. **Up Next** 갱신
5. `active/F{n}-*.md` 에 완료 노트
6. 사용자에게 보고 + 리뷰 요청
7. **END SESSION**

> One session = One Task. 다음 작업은 새 세션에서.

---

## D-02 적용 — 애매한 건 시각적으로 물어본다

작업 중 디자인·인터랙션·사용자 의도가 애매하면:

### 옵션 2~4개 → `AskUserQuestion` 의 `preview` 필드에 ASCII 다이어그램

```
질문 옵션의 `preview` 예시:
┌──────────────────────────┐
│ [수업 카드]               │
│  Chloe                   │
│  잔여 12회 · ❶          │
│  [입장하기]               │
└──────────────────────────┘
```

### 복잡한 화면 비교 → 임시 HTML 파일 생성 후 `SendUserFile`

`tmp/design-options-{slug}.html` 같은 파일에 옵션 A/B/C 를 mockup 해서 전달.

### 사용자 답변이 모호하면 — 보통 그렇다 — **재차 시각화** 해서 다시 묻는다

> "기본값으로 가면 어떨까요?" 식의 추측 절대 금지. 추측이 끼는 순간 D-01 의 비용(spec + wireframe 둘 다 수정)이 두 배가 된다.

---

## D-05 적용 — codex Sub Agent 활용 패턴

### 언제 쓰는가

- **새 컴포넌트 시각 디자인 결정 직전** — 1~2개 대안을 codex 에게 받고 비교
- **wireframe 마감 직전** — 정밀 리뷰 요청 (마이크로 인터랙션 / 정보 계층 / 상태 누락 / 접근성)
- **두 가지 UX 패턴 중 선택 어려울 때** — codex 에게 두 패턴 각각의 trade-off 분석

### 어떻게 쓰는가

**페르소나 전달은 필수.** UI/UX 작업이면 거의 항상 `#lume`. 기획 정리면 `#compass`.

```
Agent({
  description: "[lume] 검색 모달 UX 정밀 리뷰",
  subagent_type: "codex:codex-rescue",
  prompt: """
    당신은 본 sprint 의 #lume 입니다.
    먼저 sprints/wireframe/personas/lume.md 를 읽고 그 페르소나의
    의사결정 스타일·커뮤니케이션·도메인 전문성을 그대로 채택한 후 작업하세요.

    [핸드오프 7 항목]
    - Goal & Done-When: …
    - Context & Constraints: …
    - File References: (absolute paths)
    - Existing Patterns: …
    - Step Plan: …
    - Validation: …
    - Pitfalls: …
  """
})
```

**규칙**:
- **메인 세션 inline 호출 금지.** 항상 Sub Agent dispatch.
- **페르소나 명시 필수** — 미설정 시 결과가 sprint 톤과 어긋난다.
- 핸드오프 7 항목 그대로 채워 보낸다. codex 는 이 대화를 보지 못한다.
- 교차 검증 목적이면 내 분석을 먹이지 말고 **동일 문제·제약만** 주고 독립 결론 받기.

### 언제 쓰지 않는가
- Trivial 한 결정 (단순 색상 조정, 텍스트 문구 수정 등)
- 이미 spec 에 명시된 결정의 단순 구현

---

## Feature Context Management

### 첫 Task 시작 시
1. `active/F{n}-{slug}.md` 생성
2. design doc 링크 + 관련 wireframe slug 명시
3. 초기 이해 + Open Questions 기록

### 작업 중
- 결정·진행·노트를 `active/F{n}-*.md` 에 누적
- 추측이 끼었으면 "Assumptions Pending User Confirmation" 섹션에 명시

### Feature 완료 시
1. `active/F{n}-*.md` → `refs/archive/F{n}-*.md` 로 이동
2. archived 파일에 **Lessons Learned** 섹션 추가
3. **Decisions Made** 섹션 finalize
4. Sprint-wide insight 가 있으면 → `refs/decisions/_sprint.md` 또는 `refs/lessons/_sprint.md`
5. BACKLOG.md 에서 Feature 섹션 제거 + Done 섹션에 한 줄 요약 + archive 링크

---

## Where to Record Information

| 위치 | 무엇을 |
|---|---|
| **HANDOFF.md** | Sprint-wide status (Up Next / In Progress / In Review / Recently Done / Blockers) — 짧게 |
| **BACKLOG.md** | Task 상태 변경만 — 디테일 노트 X |
| **active/F{n}-*.md** | Feature 의 결정·진행·Open Questions·Coordination |
| **refs/decisions/_sprint.md** | **모든 Feature 에 적용되는** 결정만 |
| **refs/lessons/_sprint.md** | **모든 Feature 에 적용되는** lessons 만 |
| **chat-ui-spec.md** | 도메인 spec (모든 동작/규칙의 source of truth) |
| **wireframes/desktop-tablet/{slug}.html** | 시각 산출물 |
| **wireframes/README.md** | wireframe 인덱스 (slug + tag) |

---

## Session End

세션 종료 전:
1. BACKLOG.md — Task 상태 정확
2. HANDOFF.md — 진행 상황 문서화
3. `active/F{n}-*.md` — 다음 세션을 위한 노트
4. Feature 완료 시 → archive (위 절차)
5. **D-01 최종 점검** — spec ↔ wireframe 동기 상태

---

## Avoiding Conflicts (Multi-Agent)

병렬 작업 시:
1. **자기 영역만 수정** — 자기 Task / 자기 In Progress 행 / 자기 Feature 의 active 파일
2. 공유 파일은 최신 읽고 minimal edit
3. 충돌 감지 → 재읽기 → 자기 변경만 재적용

---

## Plan Mode Rule

작업이 trivial 하지 않으면 (3 step+ 또는 아키텍처 결정 포함) Plan Mode 진입.

1. `EnterPlanMode`
2. `/explain:explain` 으로 작업 brief 생성
3. plan file (`refs/plans/F{n}-T{m}-*.md`) 작성 — self-contained
4. 사용자 승인 대기
5. 승인된 plan 실행

**Plan File 필수 포함**:
- Sprint path (absolute)
- Feature/Task ID
- 참조 파일 (absolute paths)
- 관련 decisions/lessons 요약 (특히 D-01, D-02, D-05)
- HANDOFF.md / BACKLOG.md 갱신 단계 포함
- spec + wireframe 양쪽 갱신 단계 명시 (D-01)

---

## Core Principles

1. **Small, Fast Feedback Loops** — 점진적으로, 자주 검증
2. **spec ↔ wireframe 동기** — 둘 중 하나만 손대는 작업은 끝난 게 아니다 (D-01)
3. **추측 금지, 시각화로 묻기** — D-02
4. **Stay in Character** — 페르소나 로드 시 그 지침 따르기
5. **codex 적극 활용 in UI/UX** — D-05
