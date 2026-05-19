# Work Board

> Real-time view of current work. 전체 백로그는 `BACKLOG.md`.

---

## Before You Start (REQUIRED)

- [ ] **`refs/decisions/_sprint.md`** — D-01~D-05 필독 (spec+wireframe 동기, 시각적 질문, codex 활용 등)
- [ ] **Up Next** 에서 가장 높은 우선순위 Task 선택
- [ ] `active/F{n}-*.md` 읽기 (Feature context 가 있다면)
- [ ] **Dependencies** 확인

---

## Up Next

> Priority-ordered tasks ready to claim. Update when tasks complete or unblock.

| Priority | Task | Feature | Notes |
|----------|------|---------|-------|
| 1 | T14.1: design — 멘션·답장 (D14.1~D14.7) | F14 mentions-replies (cross-cutting) | **cross-cutting — 마지막에**. F2/F4/F13 의 답장·디테일 결정이 굳어진 뒤 패턴 추출/통합. F4 D4.1 우측 패널 컴포넌트 공유. |
| 2 | T15.1: design — 우측 사이드바 탭 (D15.1~D15.6) | F15 right-panel-tabs (cross-cutting) | **cross-cutting — 마지막에**. F2 결정으로 본질 재정의 — "메인 영역 상단 탭(일람) + 우측 패널(디테일)" Slack 모델로 가야. F15 doc 의 "우측 사이드바 탭" 가정 reframe 필요. F2 T2.2 spec 의 §3.8.7 (디테일 ② 메인 영역 상단 탭) + §3.15 카테고리 탭 가정이 source of truth — F15 design 시 동기 필수. |

> 새 Task 가 unblock 되면 여기에 추가. (T2.1, T13.1 은 In Progress — 위 표 In Progress 참조)
> **원칙**: cross-cutting 패턴은 구체 사례를 먼저 만든 뒤 추출한다. 처음부터 추상화하면 사례가 안 맞는다.

---

## In Progress

| Feature | Task | Persona | Started | Notes |
|---------|------|---------|---------|-------|
| F2 video-lesson | T2.3 wireframe | #lume | 2026-05-19 | `video-lesson-booking.html` 단일 HTML · **14 화면** (사용자 결정 — L-03 의식적 초과로 두 진입로의 단일 모델 수렴 메타포 보존). `thread-detail.html` `.detail-panel` 재사용 (디테일 ① 외피만 🎥/🗳 교체) + 디테일 ② 메인 영역 상단 탭 풀 페이지 신규 컴포넌트 + Action Panel (`[+]` 슬라이드업) 신규. spec §3.16/§3.8/§6.15~6.24/§7 row 17~21 시각화. **D-01: 본 task 가 F2 spec↔wireframe 동기 책임.** Plan: `refs/plans/F2-T2.3-wireframe.md` (작성 → 사용자 승인 대기). |

---

## In Review

| Feature | Task | Persona | Reviewer | Notes |
|---------|------|---------|----------|-------|
| F2 video-lesson | T2.1 design | #lume | (대기) | D2.1~D2.15 (16개) 전부 확정 2026-05-19. **큰 reframe**: 설문 = Slack BlockKit 메시지, 디테일 2종 독립 (① 쓰레드 우측 패널 F4 공유 ② 풀 페이지 상단 탭 Slack canvas), F15 의 "메인 영역 상단 탭" 본질 확정 — F15 design 시 동기 필수. F4 doc 의 "F2 모달 유지" 가정 정정 필요. T2.2 spec unblocked. |
| F4 thread-detail | T4.1 design | #lume | (대기) | D4.1~D4.8 Slack 모델로 확정. Design doc: refs/designs/F4-thread-detail.md. F15 IA 재정의 영향 노트. |
| F13 assignment | T13.1 design | #lume | (대기) | D13.1~D13.6 (sub-결정 9개) 확정 2026-05-19. **사용자 정정 2건 (안내문=첨부 / 요청사항=S 입력)** + **F4 Slack 모델 cascade 합류** (디테일 모달 폐기 → 우측 thread 패널, 카드 = BlockKit 메시지). T13.2 spec / T13.3 wireframe unblocked. 자료실 정의는 spec §3.7 일치. F2 thread 합류 (F2 In Review 노트 참조) 확인됨 — F13 도 동일 패턴. |
| F13 assignment | T13.2 spec | #compass | (대기) | §3.13 신규 (3.13.1~3.13.8) + cascade — §2 Glossary +3 (수행평가 / 수행평가 카드 / BlockKit 메시지) · §3.5.4 컨테이너 공유 문장 · §3.6.8 비교표 +수행평가 컬럼 · §7 화면 인벤토리 +2 row (15 생성 모달 / 16 BlockKit 카드). T13.2 이월 4 default 모두 spec 본문에 명시 (§3.13.3.1 가져오기=참조 / §3.13.3.2 자료실 자동 노출 YES / §3.13.7 임박 24h · 아카이브 7d). D-01: wireframe 동기는 T13.3 책임 (의도된 잔존, T4.2 패턴). T13.3 / T13.4 unblocked. Plan: `.claude/plans/precious-kindling-hedgehog.md`. |
| F2 video-lesson | T2.2 spec | #compass | (대기) | **§3.16 설문 신규** (3.16.1~3.16.8 — BlockKit + 쓰레드 모델, 타임슬롯 인스턴스, `이 시간으로 잡기` 인라인) + **§3.8 화상수업 대폭 확장** (3.8.1~3.8.10 — 두 진입로 / 등록 모달 / 4 상태 카드 / 임박 2단계 / sticky·sidebar 탭·카드 펄스 조합 (D2.6+D2.7) / 디테일 ① 우측 패널 + 디테일 ② 메인 영역 상단 탭 / 출석 / 권한) + **§6 `video-lesson-booking` 시나리오** (Step 6.15~6.24, 10 step — 2a 설문 경유 + 2b 직접 등록 + 공통 임박·진행·종료). Cascade — §2 Glossary +5 (설문 / 타임슬롯 / 화상수업 디테일 ① ② / 메인 영역 상단 탭) · §7 +5 row (17~21) · §8 옛 TODO 2건 해소 + 신규 10건. **§3.13 자리 충돌 회피** — design doc 의 "§3.6 설문" / plan 의 "§3.13" 가정은 모두 §3.16 으로 정정 (T13.2 가 §3.13 = 수행평가 점유). F13 cascade 불필요. D-01: wireframe 동기는 T2.3 책임 (T4.2 / T13.2 패턴). Plan: `refs/plans/F2-T2.2-spec.md`. |
| F13 assignment | T13.3 wireframe | #lume | (대기) | `assignment.html` **11 화면** (Standard 10 + 보조 strip 1) — 진입점·생성 모달 (C/S 모드 + picker inline 펼침)·BlockKit 카드 (등록/hover toolbar+⋯메뉴/S 변형 요청 시연)·lifecycle 4-up·우측 thread 패널 (답글 0/답글 누적+첨부 펼침)·mini share embed·패널 상태 strip (로딩/권한/부모 삭제). **사용자 중간 지시 반영**: 카톡식 좌·우 분기 + 노란 말풍선 폐기 → **Slack 표준 좌측 정렬** (avatar + 이름·역할 배지·시각 + 본문 평문). **codex Sub Agent `#lume` 정밀 리뷰** critical 0 / major 5 (모두 반영) / minor 4 (1건 반영). **D-01 self-check 통과** — spec §3.13 ↔ wireframe diff 0. README 등재 + 태그 사전 +3. **Sprint-wide follow-up 권장**: 기존 4 wireframe (thread-detail/onboarding/notices/composer-rich-input) 도 동일 Slack 채팅 cascade 필요 — 본 task scope 외, 별도 task 권장. Plan: `.claude/plans/logical-inventing-donut.md`. |

---

## Recently Done

> 최근 5건. 더 오래된 건 `refs/archive/`.

- **F4 T4.3 (wireframe) + post-approval cascade** — completed 2026-05-19 · #lume + codex. `thread-detail.html` 9 화면 (notices `.detail-panel` 재사용 + 380px 확장 + Slack 모델). **사용자 reframe 통합** — "부모메시지" 메타포 폐기 / footer 답글 라벨 폐기 / ↗ 부모 점프 폐기 / ⋯ 메뉴 = 링크 복사 1개. **codex `#lume` 정밀 리뷰 #2~#5 반영** + **review 승인 직후 codex `#lume` cascade** — `onboarding.html` Screen 6~9 outdated 패턴 제거 (replies-link / ↗ / 부모메시지 / 부모 메시지로 이동 / 알림 받기) + hover toolbar 아이콘 `↳` → `💬` 통일. spec §2 용어집 + §3.5 + §3.6.8 비교표 + §7 인벤토리 cascade. **잔존 빚** — `assignment.html` (T13.3 #lume in_progress) / spec §3.8/§3.13/§3.16 hover toolbar `↳ 답글` 표현 (T2.2/T13.2 review) → 각 task reviewer 가 머지 전 정리. Plan: `.claude/plans/humming-jumping-star.md`. 상세: active/F4-thread-detail.md Done(T4.3) + Post-Approval Cascade.
- **F4 T4.2 (spec) + T4.4 (onboarding cascade)** — completed 2026-05-19. Slack pivot cascade refactor: spec §2/§3.1.3/§3.1.4/§3.2.0/§3.2.4/§3.3/§3.4(폐기)/§3.5/§3.6.8/§3.7/§3.8/§4/§5/§6/§7/§8/§9 전면 갱신 + onboarding.html (Screen 6~9 재작업: hover toolbar + ✓ reaction + 우측 thread-panel + replies-link) + composer-rich-input.html (Slack 식 attachment-box + photo-grid 폐기) + notices.html (✓✓ 읽음 폐기). Plan: `.claude/plans/rosy-frolicking-quill.md`.
- **F1: Foundation** — completed 2026-05-19. spec 초안 + wireframe 시스템(슬러그+태그) + 3 시나리오 (onboarding · composer-rich-input · notices). → [archive](refs/archive/F1-foundation.md)

---

## Dependencies

> Feature/Task 의존성. 작업 전 확인.

| Item | Depends On | Status | Notes |
|------|-----------|--------|-------|
| F4 thread-detail | F1 | F1 done | onboarding 의 쓰레드 블럭/풀어보기와 한 쌍 |
| F13 assignment | (단독) | F2/F13 in_progress | F14/F15 미정 — design doc 에 가정 명시 후 단독 진행 |
| **F14 mentions-replies** | **F2, F4, F13** | F2/F13 in_progress, F4 backlog | **cross-cutting — 구체 사례 후 진행**. 세 Feature 의 답장·디테일 모달 결정에서 패턴 추출/통합. |
| **F15 right-panel-tabs** | **F2, F4, F13** | F2/F13 in_progress, F4 backlog | **cross-cutting — 구체 사례 후 진행**. 세 Feature 에서 누적된 도메인 객체(쓰레드/화상수업/수행평가/자료)를 마지막에 정보 구조로 통합. |

---

## Blockers

| Task | Persona | Blocker | Since |
|------|---------|---------|-------|
| | | | |

---

## Quick Actions

### Claim a task
1. BACKLOG.md 에서 미할당 Task (no `#persona`) 찾기
2. `#yourname` 추가, status `in_progress` (BACKLOG.md)
3. In Progress 테이블에 행 추가 (HANDOFF.md)
4. Feature 첫 Task 면 `active/F{n}-{slug}.md` 생성

### Complete a task
1. In Progress → In Review (또는 Recently Done) 이동
2. BACKLOG.md: `[ ]` 유지, status `review`, `#persona` 제거 — 디테일 노트는 X
3. **D-01 Self-Check** 통과 확인: spec ↔ wireframe 동기 OK
4. Up Next 갱신 (새로 unblock 된 Task 추가)
5. `active/F{n}-*.md` 에 완료 노트 (디테일)
6. **END SESSION** — 자동으로 다음 Task 안 잡음

> One session = One task.

### Handle blocker
1. Blockers 테이블에 추가
2. In Progress 노트에도 기록
3. blocked 상태에서 새 Task 잡지 않음
4. Critical 이면 사용자에게 즉시 보고
