# F14: mentions-replies — Active Context

> Wireframe slug: **`mentions-replies`**
> Design doc: [refs/designs/F14-mentions-replies.md](../refs/designs/F14-mentions-replies.md)

---

## Phase

**design (예정)** — cross-cutting Feature. F13 의존성이 큼 — F13 과 비슷한 시기에 또는 선행해서 진행 권장.

---

## Status

| Task | Status | Persona | Notes |
|---|---|---|---|
| T14.1 | backlog | — | design 결정 7개 (D14.1~D14.7). D-02 시각 옵션 필수 |
| T14.2 | backlog | — | spec §3.14 신규 작성 |
| T14.3 | backlog | — | `mentions-replies.html` 작성 (자동완성·chip·답장·요약본·디테일 댓글) |
| T14.4 | backlog | — | review & refactor F14. codex Sub Agent + #lume 권장 |

---

## Related Files

- **Design**: [`refs/designs/F14-mentions-replies.md`](../refs/designs/F14-mentions-replies.md)
- **Spec target**: [`chat-ui-spec.md`](../../../chat-ui-spec.md) §3.14 (NEW)
- **Wireframe target**: [`wireframes/desktop-tablet/mentions-replies.html`](../../../wireframes/desktop-tablet/mentions-replies.html) (작성 예정)
- **Wireframe index**: [`wireframes/README.md`](../../../wireframes/README.md) — 등록 필요 (T14.3 완료 후)
- **Reference**: [`wireframes/desktop-tablet/onboarding.html`](../../../wireframes/desktop-tablet/onboarding.html), 시연 대상 객체 = F13/F2/F3/F4 카드들

---

## Decisions Made (so far)

- **Feature 분리 옵션 C 채택** (2026-05-19) — 수행평가 시나리오 안에 묻혀 있던 @멘션·답장 시스템을 cross-cutting Feature 로 분리. 본 Feature 가 시스템 정의의 source of truth.
- **wireframe slug** — `mentions-replies` (cross-cutting feature 단위).
- **Task 4 분할** — design / spec / wireframe / R&R. 한 세션당 1 task.

---

## Assumptions Pending User Confirmation

> T14.1 design 진행 시 시각 옵션으로 컨펌. D-02 준수.

- 멘션 가능 대상은 사람 + 도메인 객체 (수행평가/화상수업/자료요청/쓰레드 등) 통합
- 답장 버튼은 카드 종류 불문 일관된 위치 (호버 X, 항상 노출 후보)
- 메시지 상단의 객체 요약본은 카드 자체보다 작고 가벼운 시각
- 우측 thread 패널의 "답글" = 그 객체를 멘션한 메시지들의 시간순 노출

---

## Open Questions

- 알림(notification) 정책 — 본 sprint 범위 포함 여부
- AI/운영팀(F10) 발신자 멘션 가능 여부
- 멘션된 객체 삭제·만료 시 표시
- 답장 시 자동 멘션 default (카드만 vs 카드 + 작성자)
- 모바일(2차) 까지 고려한 chip 폭·줄바꿈

---

## Next Session — Pickup Notes

다음 세션에서 T14.1 design 시작 시:

1. INSTRUCTION.md 페르소나 로드 (`#lume` 권장)
2. `refs/decisions/_sprint.md` 의 D-01~D-05 재확인
3. **선행 확인** — F10 multi-sender 가 진행됐다면 발신자 4종 결정 참고. F13/F2/F3 의 카드 답장 버튼 디자인은 본 Feature 결정 이후 동기됨
4. design doc 의 D14.1~D14.7 항목을 **순서대로** 사용자에게 묻기 (시각 옵션 필수)
5. 답변은 design doc 의 "Decisions" 섹션 + 본 active 의 Decisions Made 에 누적
6. 모든 결정 끝나면 T14.1 → review, T14.2 spec 작업으로 핸드오프

---

## Coordination

- 다른 Feature 와의 의존:
  - **F13 assignment** — 1차 사용처. 본 Feature 결정에 맞춰 F13 카드의 답장 버튼·요약본 시각 동기
  - **F2 video-lesson** — 화상수업 카드의 답장·우측 thread 패널 답글. 본 Feature 결정 적용
  - **F3 material-request** — 자료요청 카드의 답장·디테일 (있다면) 동기
  - **F4 thread-detail** — 쓰레드도 멘션 대상. 우측 thread 패널의 답글 구조 공유
  - **F10 multi-sender** — 발신자 4종이 멘션 대상 사람 그룹에 어떻게 노출되는지
  - **F12 message-report** — 리포팅이 멘션·답장 기반 댓글까지 포함하는가
- Sprint-wide 결정 변경 발생 시 → `refs/decisions/_sprint.md` 업데이트
