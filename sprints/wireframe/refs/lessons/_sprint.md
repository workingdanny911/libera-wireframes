# Sprint-wide Lessons

> 모든 Feature 에 적용되는 교훈. Feature 작업 시작 전 검토.

---

## L-01. 시각화 한 번이 텍스트 100 줄을 이긴다 (F1 회고)

**상황**: F1 작업 중 UI 옵션을 글로만 설명하면 사용자 결정이 자주 막혔다. ASCII 다이어그램이나 임시 HTML 을 한 번 만들어 보여주면 즉시 결정됐다.

**교훈**: D-02 의 시각적 질문 원칙은 이론이 아니라 **실측된 효율**이다. "그림 하나가 결정 시간을 분 단위에서 초 단위로 줄인다."

**적용**:
- 옵션이 2~3개라면 `AskUserQuestion` 의 `preview` 필드 활용 (코스트 작음)
- 옵션이 복잡하면 `tmp/design-options-{topic}.html` 임시 파일 + `SendUserFile`
- "이렇게 가도 될까요?" 보다 "이 중에 골라주세요" 가 항상 빠르다.

---

## L-02. spec 만 / wireframe 만 작업은 빚을 남긴다 (F1 회고)

**상황**: F1 중간에 wireframe 만 빠르게 손보고 spec 은 나중에 — 하던 패턴이 있었다. 결과적으로 어긋남이 누적되어 정리 비용이 크게 발생.

**교훈**: D-01 은 단순 룰이 아니라 **상환 안 되는 빚**의 예방. "나중" 은 오지 않는다.

**적용**:
- Task 마감 직전 Self-Check 에서 spec ↔ wireframe 동기 반드시 확인.
- 한쪽만 손댈 거면, 아예 Task 자체를 "양쪽 함께" 로 다시 정의.

---

## L-03. 9 화면 = 한 wireframe 의 자연스러운 상한 (F1 회고)

**상황**: F1 의 3 시나리오 모두 자연스럽게 9 화면으로 수렴. 그 이상이면 시나리오가 두 개로 쪼개졌다.

**교훈**: 한 wireframe 의 자연스러운 단위는 **6~10 화면, 평균 9 화면**. 이를 넘어가면 Feature 자체를 분할.

**적용**:
- 새 Feature 디자인 시 화면 수가 10+ 로 늘면 → 사용자에게 "이 시나리오 두 개로 쪼갤까요?" 시각적으로 제안 (D-02)

---

## L-04. 페르소나 미지정으로 codex 부르면 결과가 어긋난다 (Pre-sprint)

**상황**: codex Sub Agent 를 호출할 때 페르소나를 명시하지 않으면 결과의 톤·취향이 본 sprint 의 디자인 시스템과 어긋났다.

**교훈**: codex 는 강력하지만 sprint context 를 모른다. 페르소나 + 핸드오프 7항목이 결합돼야 결과 품질이 안정적.

**적용**:
- D-05 의 페르소나 전달 규칙 준수.
- UI/UX → `#lume`, 기획 → `#compass`.

---

## L-05. design pivot 시 spec sweep 을 한 task 로 묶어 처리 (F4 Slack pivot 회고)

**상황**: F4 thread-detail 의 Slack 모델 pivot 결정이 design doc 에는 빠르게 반영됐지만, spec / 다른 Feature design 의 모순 / wireframe 잔재는 cascade 적용이 안 된 채로 누적. 결국 사용자가 "stale / 모순 지점" 을 짚으면서 한 번에 spec 전반·wireframe 3개·BACKLOG 절번호·F2 의 §3.6 충돌까지 모두 발견.

**교훈**: design pivot 의 cascade 는 **"나중에 spec 갱신"** 으로 미루면 누적된다. pivot 결정 시점에 spec sweep + cross-Feature 영향 확인을 **단일 cascade task** 로 묶어 처리해야 깔끔.

**적용**:
- design pivot 결정 직후, 새 Feature 작업 들어가기 전에 spec sweep task 우선 처리.
- pivot 영향 범위는 절번호·Feature 의존성·wireframe 모두 한 sweep 에서 확인 (D-01 cascade 룰의 확장).
- pivot 시점의 결정 사항을 "Applied Decisions" 표로 한 곳에 명시해 cascade plan 의 출발점으로 사용.
