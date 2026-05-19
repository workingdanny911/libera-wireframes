# Sprint-wide Decisions

> 본 스프린트 전체에 적용되는 결정. Feature 작업 시작 전에 반드시 읽을 것.

---

## D-01. 문서 + 와이어프레임은 항상 함께 업데이트한다

**결정**: 스펙이 바뀌면 **`chat-ui-spec.md` 문서와 해당 wireframe HTML을 둘 다** 업데이트한다. 어느 한쪽만 변경하는 것은 금지.

**왜**:
- spec과 wireframe이 어긋나면 디자이너·엔지니어·검토자가 다른 진실을 보게 되어 의사결정 비용이 폭증한다.
- 본 sprint의 산출물은 **spec ↔ wireframe 쌍**이지, wireframe 단독이 아니다.

**적용 규칙**:
- wireframe만 바뀌면 → spec도 갱신 후 commit.
- spec만 바뀌면 → 해당 wireframe도 갱신 후 commit.
- 단순 오타/문구는 양쪽 모두에 동시에 적용.
- "임시로 wireframe만 빠르게 손보고 spec은 나중에" 금지. 나중은 오지 않는다.

**Self-Check (Task 마감 직전)**:
- [ ] 이번 Task에서 변경한 모든 동작이 spec에 반영되어 있는가?
- [ ] spec의 변경이 모든 관련 wireframe에 반영되어 있는가?
- [ ] 어긋남이 1mm라도 남아 있다면, `review` 처리 전에 해소.

---

## D-02. 애매한 건 절대 넘겨짚지 말고 물어본다 — **시각적으로**

**결정**: 디자인·인터랙션·사용자 의도가 애매하면 **사용자에게 묻기 전에 추측하지 않는다.** 단, 물어볼 때는 **반드시 시각적인 형태(HTML mockup 또는 ASCII diagram)** 로 옵션을 제시한다.

**왜**:
- UI는 텍스트로 설명해 결정을 받으면 거의 늘 잘못된 결정이 된다. 그림이 있어야 사용자가 진짜로 선택할 수 있다.
- 한 번의 잘못된 추측은 wireframe + spec 두 곳에서 수정되어야 한다 (D-01 참고). 비용이 두 배.

**적용 규칙**:
- 옵션이 2~4개 있으면 → `AskUserQuestion` 의 `preview` 필드에 **ASCII diagram**을 넣어 묻는다.
- 복잡한 화면이면 → 임시 HTML 파일을 만들어 SendUserFile로 전달 후 선택을 받는다.
- "기본값으로 가면 어떨까요?" 식의 안일한 추측 금지. **선택지를 시각화**하고 사용자가 보고 고르게 한다.
- 사용자 답변이 모호하면 — 보통 그렇다 — **그것도 시각화**하고 다시 묻는다.

**Self-Check**:
- [ ] 이 결정을 내가 추측한 게 아니라 사용자가 봤는가?
- [ ] 사용자에게 보여준 옵션은 그림이 있었는가?
- [ ] 만약 추측이 끼었다면, 어디서 끼었는지 active/F{n}-*.md 에 명시했는가?

---

## D-03. 타겟 플랫폼 정책 (1차 = Desktop + Tablet)

**결정**: 1차 wireframe은 모두 데스크톱 + 태블릿 (가로형) 으로 작성한다. 모바일은 2차 트랙.

상세: [`chat-ui-spec.md` §0.1 타겟 플랫폼](../../../chat-ui-spec.md#01-타겟-플랫폼) 참고.

---

## D-05. UI/UX 작업에는 codex 를 적극 활용한다

**결정**: 디자인 결정·wireframe 정밀 리뷰·UX 대안 탐색 등 UI/UX 영역의 작업은 **codex** (`/codex:rescue` 또는 Sub Agent `subagent_type: codex:codex-rescue`) 를 기본 워크플로우로 끌어들인다.

**왜**:
- UI/UX 영역에서 codex 의 결과 품질이 매우 좋다 — 검증된 경험치.
- 메인 세션의 anchoring 을 피하고 독립적인 디자인 관점을 한 번 더 받는 효과.
- D-02 와 결합 — 사용자에게 옵션을 보여주기 전, codex 가 만든 대안을 끼워 넣으면 옵션 세트의 품질이 올라간다.

**적용 규칙**:
- 새 컴포넌트의 시각 디자인 결정 직전 → codex 에게 대안을 1~2개 요청 후 비교.
- wireframe 마감 직전 → codex 에게 정밀 리뷰 (마이크로 인터랙션, 정보 계층, 상태 누락) 요청.
- **메인 세션 inline 호출은 피한다.** 항상 `Agent` 도구로 Sub Agent dispatch (`subagent_type: codex:codex-rescue`). 메인 context 를 보호하고 codex 의 출력을 정제된 형태로 받는다.
- codex 에 위임할 때 핸드오프 표준 7항목 (Goal & Done-When / Context / File References / Existing Patterns / Step Plan / Validation / Pitfalls) 을 그대로 적용.
- 단순한 변경·trivial 한 결정에는 사용하지 않는다 (overhead 가 효용을 넘어선다).

**페르소나 전달 (필수)**:
- codex Sub Agent 를 dispatch 할 때도 **반드시 persona 를 명시**한다 — 일반 Agent Teams 와 동일.
- prompt 의 첫 줄에 다음을 포함:
  > "당신은 이 sprint 의 `#{persona}` 입니다. `{sprintRoot}/personas/{persona}.md` 를 먼저 읽고 그 페르소나의 의사결정 스타일·커뮤니케이션·도메인 전문성을 그대로 채택한 후 작업하세요."
- UI/UX 작업은 보통 `#lume`. 기획·우선순위·요구사항 정리는 `#compass`.
- 페르소나 미설정으로 codex 를 부르면 — 결과가 본 sprint 의 톤·취향과 어긋난다. 항상 setting.

---

## D-04. wireframe 식별 시스템 — 슬러그 + 태그 (번호 없음)

**결정**: wireframe 파일은 `{topic-slug}.html` 로 명명. 번호 매기지 않는다. 분류는 태그(`#flow` `#feature` …)로만.

상세: [`wireframes/README.md`](../../../wireframes/README.md) 참고.

**왜**:
- 병렬 작업 시 번호 충돌 / 재정렬 비용 없음.
- 슬러그 자체가 의미를 가짐.
- Feature 백로그(F1, F2…) 와 별개로 관리 — Feature 1개가 wireframe 0~여러 개에 매핑 가능.
