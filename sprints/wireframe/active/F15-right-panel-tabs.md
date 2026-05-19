# F15: right-panel-tabs — Active Context

> Wireframe slug: **`right-panel-tabs`**
> Design doc: [refs/designs/F15-right-panel-tabs.md](../refs/designs/F15-right-panel-tabs.md)

---

## Phase

**design (예정)** — F6 file-library 와 동기 진행 권장. F13/F14 의 사이드바 노출 의존성도 있음.

---

## Status

| Task | Status | Persona | Notes |
|---|---|---|---|
| T15.1 | backlog | — | design 결정 6개 (D15.1~D15.6). D-02 시각 옵션 필수. F6 와 동기 |
| T15.2 | backlog | — | spec §3.15 신규 + §3.7 자료실 갱신 |
| T15.3 | backlog | — | `right-panel-tabs.html` 작성 (5개 탭 시연) |
| T15.4 | backlog | — | review & refactor F15. codex Sub Agent + #lume 권장 |

---

## Related Files

- **Design**: [`refs/designs/F15-right-panel-tabs.md`](../refs/designs/F15-right-panel-tabs.md)
- **Spec target**: [`chat-ui-spec.md`](../../../chat-ui-spec.md) §3.15 (NEW), §3.7 자료실 (갱신)
- **Wireframe target**: [`wireframes/desktop-tablet/right-panel-tabs.html`](../../../wireframes/desktop-tablet/right-panel-tabs.html) (작성 예정)
- **Wireframe index**: [`wireframes/README.md`](../../../wireframes/README.md) — 등록 필요 (T15.3 완료 후)
- **Reference**: [`wireframes/desktop-tablet/onboarding.html`](../../../wireframes/desktop-tablet/onboarding.html)

---

## Decisions Made (so far)

- **Feature 분리 옵션 C 채택** (2026-05-19) — 우측 사이드바 탭 시스템을 cross-cutting Feature 로 분리. F6 file-library 의 "자료실" 위치는 본 Feature 의 한 탭으로 통합 예정.
- **wireframe slug** — `right-panel-tabs`.
- **Task 4 분할** — design / spec / wireframe / R&R. 한 세션당 1 task.

---

## Assumptions Pending User Confirmation

> T15.1 design 진행 시 시각 옵션으로 컨펌. D-02 준수.

- 우측 사이드바는 탭 시스템 (rail 또는 가로 탭)
- 프로필이 기본 탭
- F6 자료실은 본 탭의 하나로 통합 (별도 페이지 X)
- 도메인 Feature 가 자기 탭 콘텐츠를 정의, 본 Feature 는 컨테이너 + 공통 패턴 제공

---

## Open Questions

- 우측 패널의 펼침/접힘이 F1 에서 이미 결정됐는가
- 채팅방 종류(1:1 vs 그룹)별 탭 구성 차이
- 탭 콘텐츠의 정렬·필터를 본 Feature 가 강제할지 도메인 자율로 둘지
- 안 읽음 배지 정책 (각 도메인이 신호 제공)
- 캘린더(F9) / 공지 / 출석부 등 향후 탭 추가 정책

---

## Next Session — Pickup Notes

다음 세션에서 T15.1 design 시작 시:

1. INSTRUCTION.md 페르소나 로드 (`#lume` 권장)
2. `refs/decisions/_sprint.md` 의 D-01~D-05 재확인
3. **선행 확인** — F1 onboarding 의 우측 패널 결정 / F6 file-library 의 진행 상태
4. design doc 의 D15.1~D15.6 항목을 **순서대로** 사용자에게 묻기 (시각 옵션 필수)
5. 답변은 design doc + 본 active 의 Decisions Made 에 누적
6. 모든 결정 끝나면 T15.1 → review, T15.2 spec 작업으로 핸드오프

---

## Coordination

- 다른 Feature 와의 의존:
  - **F6 file-library** — "자료실" 탭의 디테일. 본 Feature 와 동기 진행 필수
  - **F1 onboarding** — 우측 패널의 펼침/접힘·기본 폭 결정 답습
  - **F4 thread-detail** — "쓰레드" 탭의 항목 row 와 디테일 모달 인터페이스
  - **F2 video-lesson** — "화상수업" 탭. F2 의 카드 4상태가 탭에서 어떻게 표시되는지
  - **F13 assignment** — "수행평가" 탭. lifecycle 상태 그룹핑 동기
  - **F14 mentions-replies** — 탭 항목 클릭의 동작 (디테일 모달 vs 원 메시지 점프) 과 일관
- Sprint-wide 결정 변경 발생 시 → `refs/decisions/_sprint.md` 업데이트
