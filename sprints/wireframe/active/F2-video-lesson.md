# F2: video-lesson — Active Context

> Wireframe slug: **`video-lesson-booking`**
> Design doc: [refs/designs/F2-video-lesson.md](../refs/designs/F2-video-lesson.md)

---

## Phase

**wireframe (T2.3 in_progress)** — `#lume` 시작 2026-05-19. 단일 HTML · 14 화면 (사용자 결정 — L-03 의식적 초과). Plan: [refs/plans/F2-T2.3-wireframe.md](../refs/plans/F2-T2.3-wireframe.md) (작성 중 → 사용자 승인 대기).

---

## Status

| Task | Status | Persona | Notes |
|---|---|---|---|
| T2.1 | review | — | 16개 결정 항목 전부 확정 (2026-05-19). 큰 reframe: 설문 = BlockKit 메시지(쓰레드), 디테일 2종 독립 (① 쓰레드 우측 패널 ② 풀 페이지 상단 탭), F4 detail-panel 공유 |
| T2.2 | review | — | 2026-05-19 완료. §3.16 설문 신규 (8 sub) + §3.8 화상수업 확장 (10 sub) + §6 `video-lesson-booking` (Step 6.15~6.24). cascade — §2 +5 / §7 +5 row / §8 옛 2건 해소 + 신규 10건. **§3.13 → §3.16 변경** (T13.2 점유 회피). Plan: `refs/plans/F2-T2.2-spec.md`. |
| T2.3 | in_progress | #lume | `video-lesson-booking.html` 단일 HTML · 14 화면 (사용자 결정 2026-05-19 — L-03 의식적 초과). `onboarding.html` + `thread-detail.html` (T4.3) detail-panel 재사용. 디테일 ② 메인 영역 상단 탭 풀 페이지 + Action Panel 슬라이드업 = 신규 컴포넌트. T2.3 가 D-01 동기 책임. Plan: `refs/plans/F2-T2.3-wireframe.md` |
| T2.4 | backlog | — | review & refactor F2. codex Sub Agent + #lume 권장 |

---

## Related Files

- **Design**: [`refs/designs/F2-video-lesson.md`](../refs/designs/F2-video-lesson.md)
- **Plan (T2.2)**: [`refs/plans/F2-T2.2-spec.md`](../refs/plans/F2-T2.2-spec.md)
- **Spec (T2.2 작성 완료)**: [`chat-ui-spec.md`](../../../chat-ui-spec.md) §3.16 (NEW), §3.8 (대폭 확장), §6 `video-lesson-booking` (Step 6.15~6.24)
- **Wireframe target (T2.3)**: [`wireframes/desktop-tablet/video-lesson-booking.html`](../../../wireframes/desktop-tablet/video-lesson-booking.html) (작성 예정)
- **Wireframe index**: [`wireframes/README.md`](../../../wireframes/README.md) — 등록 필요 (T2.3 완료 후)
- **Reference**: [`wireframes/desktop-tablet/onboarding.html`](../../../wireframes/desktop-tablet/onboarding.html), [`wireframes/desktop-tablet/thread-detail.html`](../../../wireframes/desktop-tablet/thread-detail.html) (T4.3 — detail-panel 컴포넌트 재사용)

---

## Decisions Made (so far)

- **단일 Feature 구조 채택** (옵션 A) — 시나리오 2 전체를 F2 안에 담는다. 타임슬롯 설문은 spec §3.6 일반 설문 구조로 작성하되 wireframe 은 타임슬롯에 집중. 향후 재사용 이슈 생기면 별도 Feature 로 분리.
- **wireframe slug rename** — `video-lesson` → `video-lesson-booking` (시나리오 단위 페이지로 reframe, `onboarding` 패턴 답습).
- **Task 4 분할** — design / spec / wireframe / R&R. 한 세션당 1 task. T2.1 design 은 큼 → plan-backlog 시 sub-task 분할 검토.
- **허들 제거** (2026-05-19) — Slack Huddle 스타일 상단 가로 막대는 채택하지 않음. 대신 카드 + 헤더/상단 sticky 영역의 시각 강조로 양측 지속 가시성 확보. 후보안은 D2.7 에 정리.
- **디테일 2종 독립** (2026-05-19) — ① 우측 thread 패널 = 가벼운 답글 대화, ② 메인 영역 상단 `화상수업` 탭 풀 페이지 = 수업자료·출석·메타 컨테이너. 종료 카드의 `[자세히]` 는 같은 풀 페이지를 다시 연다. D2.11 참고.
- **설문 카드 동반 텍스트 메시지** (2026-05-19) — 별도 결정 항목 신설 후 reframe (D2.2 BlockKit 모델) 로 흡수. 안내 텍스트는 설문 카드 본문 블럭의 일부.
- **F2 스코프 확장 — 직접 등록 흐름 추가** (2026-05-19) — 설문 없이 `[+] → Action Panel → '화상수업'` 으로 진입하는 시나리오 2b 를 F2 안에 first-class 로 포함. 진입 경로는 둘이지만 등록 모달·카드·디테일은 단일 도메인 객체로 수렴 (D2.12 옵션 A / D2.13 컴포넌트 공유 / D2.14 Action Panel 주요 액션 / D2.15 카드 시각 동일). Goal #6 신설.

### T2.1 최종 확정 (2026-05-19) — 16개 결정 전부

**시나리오 2a (설문 경유):**
- D2.1 타임슬롯 입력 — 한 행 = `[⋮][📅][⏰][⏱ ▾][✕]`, [+ 시간 추가] 명시, 드래그 reorder, 시간 충돌 검증 X
- D2.2 설문 = **Slack BlockKit interactive 메시지 + 쓰레드** (form 패러다임 폐기). 슬롯 라디오 채팅에서 바로 클릭. 좌측 상태바 색 (대기 파랑 / 완료 초록 / 만료 회색)
- D2.2b — D2.2 reframe 으로 **흡수/폐기**
- D2.3 S 디테일 = 같은 카드의 쓰레드 우측 패널 (F4 공유). '기타' 필드 X, '확인' 버튼 X — 라디오 클릭 = 응답
- D2.4 C 디테일 = 같은 패널. 학생 선택 슬롯 옆 `📅 이 시간으로 잡기` 인라인 버튼 (C 전용). 댓글로만 응답한 경우 [+]→화상수업

**화상수업 카드/디테일:**
- D2.5 카드 4 상태 = 1 카드 in-place 변형. 좌측 상태바 + CTA 교체. 모든 카드 = BlockKit + hover `💬` / 카드 CTA 두 진입
- D2.6 임박 = T-15m 따뜻함 + T-5m 강조 + T-0 펄스 (진행 강조)
- D2.7 양측 지속 가시성 = 채팅방 상단 sticky + F15 메인 영역 상단 '화상수업' 탭 (조합)
- D2.8 풀 페이지 = **채팅방 상단 탭 전환** (Slack canvas 패턴, F15 카테고리 탭). 새 브라우저 탭 X
- D2.9 출석 = 3 상태 (출석/지각/결석) + 시간 자동 + 1줄 노트 (디테일 ② 풀 페이지 `출석` 섹션)
- D2.10 종료 카드 = 미니멀 (주제·시간·출석) + hover `💬` / 카드 CTA 두 진입
- D2.11 디테일 = **두 종류 독립 공존**
  · ① 쓰레드 답글 (우측 패널, F4 detail-panel 공유) — 가벼운 대화
  · ② 화상수업 본 페이지 (상단 탭 전환 풀 페이지) — 자료/출석/메타
  · 학생 권한: ① 댓글 가능 / ② 자료·출석 read-only, 시간·메타·시작·종료 = C 전용

**시나리오 2b (직접 등록):**
- D2.12 등록 모달 = 동일 모달 두 상태 (prefill / 빈)
- D2.13 직접 등록 시간 입력 = D2.1 슬롯 행 컴포넌트 재사용 (1행 고정)
- D2.14 Action Panel `🎥 화상수업` = 주요 액션 그룹
- D2.15 카드 시각 = 진입 경로 무관 동일

**Cross-cutting 영향:**
- F4 detail-panel 컴포넌트 = 디테일 ① 의 외피만 다른 재사용
- F4 doc 의 "F2 모달 유지" 가정 → 본 결정으로 정정 (모달 폐기)
- F15 doc 은 `main-area-tabs` 로 reframe 완료 — 메인 영역 상단 탭이 본질, 우측 패널은 임시 디테일 전용
- F15 가 '화상수업' 카테고리 탭을 노출 — F15 design 시 동기 필수

---

## Decisions Made — T2.2 (2026-05-19)

- **§ 번호 배치 — §3.16 설문 / §3.13 (T13.2) 수행평가 / §3.14 (F14) 멘션 / §3.15 (F15) 메인 영역 상단 탭** — design doc 의 "§3.6 설문 NEW" 가정과 plan 초안의 "§3.13 = 설문" 1차 가정 모두 정정. T13.2 가 §3.13 = 수행평가 점유한 사실을 작업 중 발견 → 사용자 결정 (옵션 A "§3.16 끝에 추가, cascade 0") 으로 확정. F13 BACKLOG / design doc cascade 불필요.
- **§6 시나리오 번호 = 글로벌 연속 Step** — `### video-lesson-booking` 헤더 + Step 6.15~6.24 (10 step). 시나리오 2a / 2b 분기는 본문 라벨로만 구분.
- **설문 spec scope = 타임슬롯 + 일반 BlockKit 구조** — §3.16.2 종류 표에 타임슬롯만 ✅, 단일/다중/Open-ended 는 향후 확장 명시. §3.16.3~§3.16.5 는 종류 무관 공통.
- **§3.8 화상수업 확장 — D2.1~D2.15 16개 결정 평탄화** — 새 디자인 의사결정 없음. design doc 의 결정을 spec 으로 1:1 매핑.
- **§3.16.6 슬롯 행 atomic 컴포넌트** — 설문 모드 (N행) / 직접 등록 모드 (1행) 두 모드. §3.8.2 등록 모달이 직접 등록 모드 재사용. D2.1 / D2.13 의 공유 범위 명시.
- **§3.8.4 임박 = 채팅방 내 시각 강조만** — 푸시 포함 여부는 후속 (§8 TODO).
- **§3.8.5b 채팅방 상단 sticky 1차 정책** — 임박부터 노출 (예약 상태 미노출). 다중 예약 시 가장 가까운 1건. 둘 다 후속 (§8 TODO).
- **§3.8.7 메인 영역 상단 탭 1차 정책 = 카테고리 단위** — 동적 객체 탭 가능 여부는 F15 design 위임 (§8 TODO).
- **§3.8.9 권한 = 엄격 분리 (옵션 α)** — 디테일 ② 자료·출석 = S read-only / 시간·메타·시작·종료 = C 전용.
- **§3.8.10 카드 시각 = 진입 경로 무관 동일** — D2.15 옵션 A. 진입 경로 추적은 디테일 ② 메타 캡션에서만.
- **시나리오 2b 학생 혼란 방지 안내 1차 = 자동 안내 없음** — §3.8.10 + §6.19 본문 명시. 후속 (§8 TODO).
- **§5 상태 ID 미확장** — 카드 4 상태는 객체 라이프사이클이라 §5 의 메시지 단위 ID 패턴과 다름. §3.8.3 표가 source of truth.

---

## Open Questions

### T2.3 wireframe 작업 시 확인할 항목

- 임박 단계 정확한 색·펄스·이지 커브 토큰 (`warning-soft / warning-strong / danger`) — R&R 단계 시각 결정.
- T-15m / T-5m 의 정확한 시간 윈도우 — 본 sprint 1차 = `15분 / 5분` 가정.
- 디테일 ② 풀 페이지 섹션 카운트 (`수업 자료 (1)`, `출석 1/1` 등) 시각 처리.
- `[자세히 →]` vs `[입장하기 →]` CTA 의 시점별 교체 인터랙션 디테일.

### Sprint-wide / 후속

- 캘린더 (F9) 통합 시점 — F9 design 시 협의.
- F15 design 시 §3.8.7 (디테일 ② 메인 영역 상단 탭) + §3.15 카테고리 탭 reframe 동기 — F15 차례에 처리. 본 task 가 source of truth.
- F4 doc 의 "F2 모달 유지" 라인 정정 — T4.4 R&R 단계.
- §8 TODO 의 신규 10건 (푸시 / 2b 안내 / Custom / 동적 탭 / 다중 sticky / 예약 sticky / Zoom webhook / 1:N / 설문 종료 모델 / 설문 종류 확장).

---

## Next Session — Pickup Notes

다음 세션 = **T2.3 wireframe 작성** (`video-lesson-booking.html`):

1. INSTRUCTION.md 페르소나 로드 (`#lume` 권장 — UI/UX 정밀)
2. `refs/decisions/_sprint.md` 의 D-01~D-05 재확인
3. T2.2 spec 의 §3.16 / §3.8 / §6 `video-lesson-booking` 을 화면화:
   · 시나리오 2a 4 step (6.15~6.18) — 설문 작성 모달 / 카드 / 응답 / 등록 모달 prefill / 화상수업 카드 예약
   · 시나리오 2b 1 step (6.19) — Action Panel / 등록 모달 빈 / 화상수업 카드 (시각 동일)
   · 공통 5 step (6.20~6.24) — 임박 2단계 / 진행 / 디테일 ① 우측 패널 / 디테일 ② 풀 페이지 / 종료
4. **L-03 (9 화면 상한)** — 본 시퀀스는 12~14 화면 예상. 사용자에게 분할 여부 사전 제안 (D-02).
5. F4 T4.3 의 `thread-detail.html` `detail-panel` 컴포넌트 재사용 (디테일 ① 외피만 🎥 / 🗳 로 교체). 디테일 ② 는 새 컴포넌트 (메인 영역 상단 탭 풀 페이지).
6. **D-01** — 본 작업으로 F2 의 spec ↔ wireframe 동기 완성. wireframe 작성 중 spec 모호함 발견 시 즉시 보고.

---

## Coordination

- T13.2 (#compass, 다른 세션) 가 §3.13 = 수행평가 spec 본문 130줄 박은 사실을 본 task 작업 중 발견 — 사용자 결정 다시 받고 §3.16 으로 회피 (cascade 0).
- T4.3 (#lume) 의 `thread-detail.html` detail-panel 컴포넌트가 T2.3 디테일 ① 재사용 자원 — T4.3 완료 후 T2.3 진행이 자연.
- F15 design 시 §3.8.7 + §3.15 카테고리 탭 가정이 source of truth — F15 owner 가 reframe 받아갈 자원.
- F4 doc 의 "F2 모달 유지" 가정 정정 — T4.4 R&R 단계에서 owner 가 처리.
- F9 calendar-view — 일정 통합 시점 협의 필요 (F2 범위 내 vs F9 로 위임).
- Sprint-wide 결정 변경 발생 시 → `refs/decisions/_sprint.md` 업데이트.
