# Backlog

> Single source of truth for all work items.
> 본 sprint의 산출물 = **`chat-ui-spec.md` 문서 + `wireframes/desktop-tablet/{slug}.html`** 쌍.
> Use `/sprint:add-backlog` to add new items.

---

## Legend

**Priority**: Top-to-bottom ordering. Items at top are highest priority.

**Urgent**: Prefix with `[URGENT]` to indicate time-sensitive items.

**Assignment**: `#persona-name` (e.g., `#compass`, `#lume`).

**Wireframe slug**: 각 Feature는 1개 이상의 wireframe slug를 가질 수 있다 (또는 spec-only).

---

## Numbering

```
F{n}      - Feature number (F1, F2, F3...)
T{f}.{t}  - Task: Feature f, Task t
T{f}.{t}.{s} - Sub-task
```

> 단, **wireframe 파일 자체는 번호로 식별하지 않는다** (슬러그 기반).
> Feature 번호는 백로그 진행 추적용일 뿐, wireframe과 1:1 매핑되지 않음.

---

## Status & Transitions

```
backlog ──────► in_progress ──────► review ──────► done
                    │                  │
                    ▼                  │
                 blocked ◄─────────────┘
                    │
                    ▼
                 backlog (when unblocked)
```

---

## ⚠️ Sprint-wide Rules (REQUIRED reading)

> 모든 작업 시작 전 [`refs/decisions/_sprint.md`](refs/decisions/_sprint.md) 필독.

- **D-01**: spec 문서와 wireframe HTML은 **항상 둘 다** 업데이트한다.
- **D-02**: 애매한 건 **시각적(HTML/ASCII)** 으로 옵션을 만들어 물어본다.
- **D-03**: 1차 = Desktop + Tablet. 모바일은 2차.
- **D-04**: wireframe은 슬러그 + 태그로 식별. 번호 없음.

---

## Features

> 우선순위 순으로 나열. 상위가 다음 작업 후보.
> Task로 쪼개려면 `/sprint:plan-backlog F{n}` 또는 `/sprint:add-backlog`.

---

### F2: video-lesson  (expanded — 시나리오 2)
> 화상수업 — **두 진입로 (① 타임슬롯 설문 → 학생 응답 → 컨설턴트 확인 ② 직접 등록 — `[+] → Action Panel → '화상수업'`) → 화상수업 등록 모달 → BlockKit 카드(예약) → 디테일 ① 우측 thread 패널(가벼운 대화) / 디테일 ② 메인 영역 상단 탭 풀 페이지(자료·출석·메타) → 임박 → 진행 → 종료**
> 시나리오 2 전체 (2a 설문 경유 + 2b 직접 등록). 채팅 컴포넌트 중 가장 큰 도메인 객체. 별도 허들 UI 는 없음 — 카드 + 채팅방 sticky + 메인 영역 상단 `화상수업` 탭 일람으로 양측 지속 가시성 확보. **두 진입로의 등록 모달·카드는 단일 모델로 수렴.**

**Wireframe slug**: `video-lesson-booking`  (rename — 시나리오 단위 페이지)
**관련 spec**: §3.16 설문/타임슬롯 (NEW — §3.6 은 공지가 점유) + §3.8 화상수업 (대대적 확장, 두 진입로 명시) + `video-lesson-booking` 시나리오 (슬러그 기반, 2a + 2b)
**태그**: `#feature` `#lesson` `#poll` `#timeslot` `#message-card` `#direct-booking`

**Design**: [refs/designs/F2-video-lesson.md](refs/designs/F2-video-lesson.md)
**Context**: [active/F2-video-lesson.md](active/F2-video-lesson.md)

- [ ] T2.1: design — 시나리오 2 전체 시각/UX 결정 (D2.1~D2.15, 16개 전부 확정 2026-05-19. 큰 reframe: 설문 BlockKit·디테일 2종·F4 공유) `review`
- [ ] T2.2: spec — §3.16 설문 신규 + §3.8 화상수업 대폭 확장 + §6 `video-lesson-booking` 시나리오 (Step 6.15~6.24) `review`
- [ ] T2.3: wireframe — `video-lesson-booking.html` 작성 (시나리오 2a + 2b, 등록 모달 두 상태 prefill/빈 포함, 12~14 화면) `in_progress` #lume
- [ ] T2.4: review & refactor F2 — `onboarding` 과 시각 일관성 + spec↔wireframe 동기 (D-01) `backlog`

---

### F4: thread-detail
> 쓰레드 = **Slack 쓰레드 모델 1:1 매핑**. 메시지 1개 + 답글 누적. 디테일 = 우측 사이드 패널. 메시지 footer 답글 라벨 / ↗ 점프 / 부모 메시지 메타포 / 묶기·풀어보기·블럭 치환은 폐기. detail-panel 컴포넌트는 notices/mentions 와 공유.

**Wireframe slug**: `thread-detail`
**관련 spec**: §3.3 (새 쓰레드 항목 삭제), §3.5 (전면 재작성 — Slack 모델), §3.6.8 (공지 댓글 표현 유지)
**태그**: `#feature` `#thread` `#right-panel` `#slack-model`

**Design**: [refs/designs/F4-thread-detail.md](refs/designs/F4-thread-detail.md)
**Context**: [active/F4-thread-detail.md](active/F4-thread-detail.md)

- [ ] T4.1: design — D4.1~D4.8 결정 (Slack 모델 + 우측 패널) `review`
- [x] T4.2: spec 업데이트 — §3.3 + §3.5 전면 재작성 + §2/§4/§8/§9/§6/§7 cascade (Slack pivot) `done`
- [x] T4.3: wireframe — `thread-detail.html` 9 화면 + 사용자 reframe (부모메시지/footer/↗ 폐기) + codex #2~#5 + spec §2/§3.5/§3.6.8/§7 cascade `done`
- [x] T4.4: review & refactor — onboarding Screen 7~9 재작업 (Slack 모델) + 우측 패널 컴포넌트 정합 (notices ↔ thread ↔ mentions) `done`

---

### F13: assignment
> 수행평가 — **[+] → Action Panel → 수행평가 → 생성 모달 (과목·마감일 n차·메모·요청사항·첨부) → Slack BlockKit 카드 → hover `💬` / @멘션·답장(F14) → 우측 thread 패널 → 메인 영역 상단 `수행평가` 탭(F15) 일람**
> 수행평가 도메인 객체 자체. @멘션·답장 시스템은 F14, 메인 영역 상단 탭 일람은 F15 로 위임 — 본 Feature 는 그들을 "사용" 만.

**Wireframe slug**: `assignment`
**관련 spec**: §3.13 수행평가 (NEW)
**태그**: `#feature` `#assignment` `#message-card` `#right-panel` `#slack-model`

**Design**: [refs/designs/F13-assignment.md](refs/designs/F13-assignment.md)
**Context**: [active/F13-assignment.md](active/F13-assignment.md)

- [ ] T13.1: design — 시나리오 전체 시각/UX 결정 (D13.1~D13.6, 6개) `review`
- [ ] T13.2: spec — §3.13 신규 작성 (BlockKit + thread 모델, T13.1 결정 적용) `review`
- [ ] T13.3: wireframe — `assignment.html` 작성 (생성 모달 + BlockKit 카드 + 우측 thread 패널) `review`
- [ ] T13.4: review & refactor F13 — F2/F4 와 시각 일관성 + spec↔wireframe 동기 (D-01) `backlog`

---

### F14: mentions-replies  (cross-cutting)
> @멘션 + 답장 — **composer `@` 자동완성 → 사람·도메인 객체 통합 dropdown / 카드 답장 버튼 → 자동 멘션 / 메시지 상단 객체 요약본(링크) → 우측 thread 패널 / 패널 답글 = 멘션 메시지 누적**
> 채팅 inline 인터랙션 시스템. F13/F2/F3/F4 가 모두 사용. **시스템적으로 적극 활용을 유도** 해야 한다는 요구사항 포함.

**Wireframe slug**: `mentions-replies`
**관련 spec**: §3.14 멘션·답장 (NEW)
**태그**: `#feature` `#cross-cutting` `#mentions` `#reply` `#composer`

**Design**: [refs/designs/F14-mentions-replies.md](refs/designs/F14-mentions-replies.md)
**Context**: [active/F14-mentions-replies.md](active/F14-mentions-replies.md)

- [ ] T14.1: design — 자동완성·chip·답장·요약본·디테일 댓글·유도 패턴 (D14.1~D14.7, 7개) `backlog`
- [ ] T14.2: spec — §3.14 신규 작성 `backlog`
- [ ] T14.3: wireframe — `mentions-replies.html` 작성 (핵심 패턴 한 페이지 시연) `backlog`
- [ ] T14.4: review & refactor F14 — F13/F2/F3/F4 카드 답장 버튼 동기 확인 `backlog`

---

### F15: main-area-tabs  (cross-cutting)
> 메인 영역 상단 탭 시스템 — **메시지 / 화상수업 / 자료실 / 수행평가 / 쓰레드 일람 ... 도메인 객체별 일람 탭**. 우측 패널은 임시 디테일 전용으로 유지한다. F6 file-library 의 "자료실" 은 본 시스템의 한 탭으로 통합.

**Wireframe slug**: `main-area-tabs`
**관련 spec**: §3.15 메인 영역 상단 탭 (NEW) + §3.7 자료실 (갱신)
**태그**: `#feature` `#cross-cutting` `#right-panel` `#information-architecture`

**Design**: [refs/designs/F15-main-area-tabs.md](refs/designs/F15-main-area-tabs.md)
**Context**: [active/F15-main-area-tabs.md](active/F15-main-area-tabs.md)

- [ ] T15.1: design — 탭 시각·순서·콘텐츠 패턴·F6 통합 (D15.1~D15.6, 6개) `backlog`
- [ ] T15.2: spec — §3.15 신규 + §3.7 자료실 갱신 `backlog`
- [ ] T15.3: wireframe — `main-area-tabs.html` 작성 (5개 탭 시연) `backlog`
- [ ] T15.4: review & refactor F15 — F6/F4/F2/F13 의 디테일과 일관성 확인 `backlog`

---

## Done

> 완료된 Feature. 한 줄 요약만 유지. 디테일은 `refs/archive/F{n}-*.md`.

- **F1: Foundation** — completed 2026-05-19. spec 초안 + 와이어프레임 시스템 + 3 시나리오(onboarding · composer-rich-input · notices). [archive](refs/archive/F1-foundation.md)
