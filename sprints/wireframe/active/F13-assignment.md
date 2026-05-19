# F13: assignment — Active Context

> Wireframe slug: **`assignment`**
> Design doc: [refs/designs/F13-assignment.md](../refs/designs/F13-assignment.md)

---

## Phase

**design 완료 (review 대기)** — 2026-05-19 #lume T13.1 마감. 9 sub-결정 (D13.1a/b/c/d, D13.2, D13.3a/b, D13.4, D13.5a/b, D13.6a/b) 확정. **큰 패러다임 변경 2건**: ① 사용자 정정 (안내문=첨부 / 요청사항=S 입력 / 자료실=채팅 첨부 view), ② F4 Slack 모델 cascade 로 F13 합류 (디테일 모달 폐기 → 우측 thread 패널, 카드 = BlockKit 메시지). 다음 phase = T13.2 spec.

---

## Status

| Task | Status | Persona | Notes |
|---|---|---|---|
| T13.1 | review | — | 9 sub-결정 (D13.1~D13.6) 확정 2026-05-19. 패러다임 변경 2건 (사용자 정정 + F4 cascade) 반영. T13.2/T13.3 unblocked. |
| T13.2 | review | — | §3.13 신규 + cascade (§2/§3.5.4/§3.6.8/§7). 4 default 모두 spec 본문 codify. T13.3/T13.4 unblocked. 상세: Done (T13.2) 섹션. |
| T13.3 | backlog | — | `assignment.html` 작성. F2 카드/디테일 모달 패턴 재사용 |
| T13.4 | backlog | — | review & refactor F13. codex Sub Agent + #lume 권장 |

---

## Related Files

- **Design**: [`refs/designs/F13-assignment.md`](../refs/designs/F13-assignment.md)
- **Spec target**: [`chat-ui-spec.md`](../../../chat-ui-spec.md) §3.13 (NEW)
- **Wireframe target**: [`wireframes/desktop-tablet/assignment.html`](../../../wireframes/desktop-tablet/assignment.html) (작성 예정)
- **Wireframe index**: [`wireframes/README.md`](../../../wireframes/README.md) — 등록 필요 (T13.3 완료 후)
- **Reference**: [`wireframes/desktop-tablet/onboarding.html`](../../../wireframes/desktop-tablet/onboarding.html), F2 video-lesson (같은 카드 + 디테일 모달 패턴)

---

## Decisions Made (so far)

- **Feature 분리 옵션 C 채택** (2026-05-19) — 수행평가 시나리오를 3 Feature 로 분리. 수행평가 본체는 F13, @멘션·답장 시스템은 F14, 우측 사이드바 탭은 F15. 본 Feature 는 그 시스템들을 "사용" 만 한다.
- **wireframe slug** — `assignment` (시나리오 단위 페이지, F2 `video-lesson-booking` 패턴 답습).
- **Task 4 분할** — design / spec / wireframe / R&R. 한 세션당 1 task. T13.1 design 은 6 결정 항목으로 작아짐 (cross-cutting 분리 효과).

### 2026-05-19 — 사용자 정정 (T13.1 진입 직후)

- **안내문 = 첨부 파일** — 별도 텍스트 필드가 아니라 첨부 파일의 한 형태. 메모(텍스트) 와 다른 카테고리.
- **요청사항 = 학생이 입력** — 학생이 수행평가를 등록할 때 본인이 작성하는 필드. C 등록 시에는 노출되지 않음. (Open Q1 "학생 등록 가능" 확정 — YES)

> 이 두 정정은 D13.1 (생성 모달 입력 필드) 의 옵션 세트를 변경시킨다. 모달 레이아웃 결정 전에 필드 통합/분리부터 컨펌 필요.

### D13.1a — 첨부 슬롯 (확정)

- **옵션 P 채택** (2026-05-19) — "안내문" / "자료" 를 분리하지 않고 단일 **첨부** 슬롯으로 통합. 모달 단순화 + 정보 계층의 인위적 분류 회피.
- **첨부 소스 = 두 경로 필요** — (a) 자료실/채팅에서 가져오기 (picker) + (b) 로컬 파일 직접 업로드. 두 경로 모두 지원. picker UX 상세는 **D13.2** 에서 결정 (탭/버튼/drag-drop 등). 직접 업로드 파일의 자료실 자동 등록 여부도 D13.2 에서.

### D13.1b — 메모 가시성 (확정)

- **옵션 M2 채택** (2026-05-19) — "메모" 는 **등록자만 보는 private 필드**. C 가 등록했으면 C 만, S 가 등록했으면 S 만 본다. 카드/디테일 모달에서 상대 시점에는 노출되지 않는다.
- 시각 시그널 (카드): 🔒 아이콘 + "내 메모" 라벨로 private 임을 명시. 상대 시점에서는 메모 행 자체 미렌더링.
- 의미: 고객 관리·휴탐 같은 등록자 개인 노트 공간. 모달의 라벨도 "메모 (나만 봄)" 처럼 명시 필요.

### D13.1c — 모달 레이아웃 (확정)

- **옵션 A 채택** (2026-05-19) — **Single scroll**. onboarding 모달 baseline 그대로. 필드 4~5종을 세로 스택, 모달 내부 스크롤. F2 의 직접 등록 모달과도 동일 패턴 → sprint 디자인 시스템 fidelity 유지.
- **C/S 한 모달 + 모드 토글** (preview 채택분, 2026-05-19) — 같은 모달을 진입 모드에 따라 렌더. S 모드일 때만 "요청사항" 필드 노출 (C 모드에서는 미렌더). 코드·spec 일관, F2 의 두 진입로 패턴과도 호환.
- 필드 순서 (확정): 과목 → 마감일 (1..n차) → 메모(나만 봄) → [S만] 요청사항 → 첨부.

### D13.1d — 마감일 "1..n 차" 의미 + UI (확정)

- **옵션 T1 채택** (2026-05-19) — **다중 마감**. 한 수행평가에 차수별 따로 마감일. 예: 1차 초안 (05-26) / 2차 피드백 반영 (06-02) / 3차 최종 (06-09).
- **UI 패턴**: 행 단위 (차수 번호 자동 매김 + datetime + 라벨 텍스트 + 삭제 [×]) + [+ 차수 추가] 버튼. F2 D2.1 의 행 패턴과 동일 시그니처 → 시각 일관.
- **카드 노출 패턴**: "다음·1차 [날짜]" + "이후 N건 · 최종 [날짜]" 의 압축 표시 (preview 채택).
- 디테일 모달은 모든 차수를 펼쳐 노출 (정보 영역).
- 1차만 있는 경우 "다음·1차" 가 아닌 단순 "마감 [날짜]" 로 표기 (단일 마감 케이스의 시각 미니멀화) — D13.3 카드 디자인에서 확정.

---

## D13.1 종합

D13.1 의 모든 sub-결정 (a/b/c/d) 완료. 생성 모달 사양 요약:

- **레이아웃**: Single scroll, onboarding 모달 baseline.
- **C/S**: 한 모달 + 모드 토글, S 만 "요청사항" 노출.
- **필드**: 과목 (dropdown) → 마감일 (행 단위 1..n차) → 메모 (private, 등록자만) → [S만] 요청사항 (텍스트) → 첨부 (단일 슬롯 통합).
- **첨부 소스**: (a) 자료실/채팅 picker + (b) 로컬 직접 업로드. picker 상세는 D13.2 에서.

---

## D13.2 진입 — 자료실 정의 (사용자 정정, 2026-05-19)

- **자료실 = 채팅방에서 주고받은 모든 첨부의 aggregation view** (카카오톡·텔레그램의 자료실 탭 패턴). 별도 업로드 저장소가 아니라 채팅 첨부의 view.
- spec §3.7 의 정의와 정확히 일치 — sprint-wide 변경 불필요.
- 그러므로 picker 의 두 소스 의미 재정의:
  - **(a) "자료실에서 가져오기"** = 이전 채팅 메시지에 첨부된 기존 파일·이미지를 picker 로 선택해 수행평가에 attach. (즉 채팅 일회성 첨부도 자료실 view 의 부분집합이라 별도 소스 불필요)
  - **(b) "직접 업로드"** = 로컬에서 새 파일을 선택해 수행평가에 attach. OS 파일 선택 dialog 통해.

### Spec 작성(T13.2) 시 결정 필요 — picker 의 도메인 정책

> UI 가 아니라 spec 차원의 결정. T13.2 에서 사용자와 확정.

- **직접 업로드한 파일이 자료실 view 에도 노출되는가?** 자연스러운 모델은 "YES — 수행평가 카드 = 채팅 메시지의 일종이라 그 첨부도 자료실 view 에 자동 포함".
- **가져오기 시 작동 모델** — 참조 (원본 메시지 삭제 시 사라짐) vs 복사 (독립). 카카오톡 패턴은 메시지에 묶여 사는 참조 모델.

### D13.2 — UI 결정 (확정)

- **옵션 I1 채택** (2026-05-19) — **모달 내 inline 펼침**. "자료실에서" 버튼 클릭 시 그 자리에 picker UI 가 펼침/접힘. 검색 [____] + 필터 [타입▾] + 체크리스트 다중 선택 + 선택 N건 표시.
- "직접 업로드" 클릭 → OS 파일 선택 dialog (자명).
- 모달 깊이 1 유지 — context 보존, F2 직접 등록 모달과도 패턴 호환.
- 자료실 자체의 필터·정렬 시그니처는 spec §3.7 일치 (타입/발신자/일자).
- 디테일 (펼침 영역 max-height, 스크롤, 빈 상태 등) 은 wireframe(T13.3) 단계에서 다듬음.

### D13.6 — Lifecycle (확정)

- **단계 L3 채택** (2026-05-19) — **등록 → 임박 → 마감 → 종료(아카이브)** 4 단계.
- **다중 마감 결합 규칙**: 카드 상태 = 다음 미완 차수의 상태. 모든 차수 마감 후 N일 → 종료/아카이브.
- 임박 시간 / 아카이브 시간 같은 도메인 상수는 **spec(T13.2) 단계의 default 검토 항목**.
- **시각 시그널 V1 채택** — **배지 + dim**:
  - 등록: 배지 없음 (평소).
  - 임박: ⚠ 노란 배지.
  - 마감: ✖ 회색 배지.
  - 종료: [종료] 배지 + 카드 전체 dim (회색 텍스트).
- 색상에만 의존하지 않고 텍스트·아이콘 동반 → WCAG AA 만족.
- 사이드바 그룹핑은 F15 의존 — 본 Feature 결정 외.

### D13.3 — 카드 = BlockKit 메시지 + Slack thread 모델 (확정)

> **2026-05-19 — 패러다임 변경 (사용자 정정)**: F4 의 Slack 모델 cascade 가 F13 으로 확장. 수행평가 카드는 별도 컴포넌트가 아니라 **Slack BlockKit 으로 만든 일반 메시지**. F2 는 의도적 분기 (workspace 객체이므로 모달 유지, F4 design doc Non-Goal 명시) — F13 은 thread 모델로 합류.

#### D13.3a — 카드 시각 (BK2 채택)

- **BK2 Pure BlockKit** — 외곽선 박스 없이 일반 메시지 흐름 + BlockKit 블록 구성.
- **블록 구성** (Slack BlockKit 표준):
  1. `header block`: `✱ 수행평가 · [과목]` (큰 텍스트, 일반 메시지의 본문 강조)
  2. `divider block`: 가로선
  3. `section block`: 마감일 (`다음·1차 [날짜]`, 이후 차수 압축 라인)
  4. `section block`: `🔒 내 메모: …` (등록자만 렌더, 다중 차수만)
  5. `section block`: `💭 요청: …` (S 등록 시만, 양쪽 봄, R1 한 줄 압축)
  6. `section block`: `📎 첨부 N건`
  7. `context block`: 상태 시그널 — 등록(미렌더) / ⚠ 임박 / ✖ 마감 / [종료] (+ 메시지 dim)
- **답글 인라인 요약** (Slack 표준): 메시지 하단에 자동 `💬 답글 N개 · 최근 [시각]` 라인. 클릭 시 우측 thread 패널 오픈.
- **액션 — Slack hover toolbar 만** (이전의 카드 액션바 [🔔 · 💬 답장 · 열기] **전면 폐기**):
  - 메시지 hover 시 우상단 작은 toolbar — `react · 💬 답글 · share · ⋯ 더보기` (Slack 표준).
  - "열기" 액션 폐기 (Slack 모델에서 답글 = 디테일 = thread 패널 오픈, 의미 중복).
  - 알림 toggle 은 더보기 메뉴 안으로.

#### D13.3b — mini (멘션 인용) (F1 채택, 유효 강화)

- **F1 Slack 표준 share 패턴** — 좌측 회색 세로선 + 메타 (`[아바타] [등록자] · [시각]`) + 본문 (`✱ 수행평가 · 과목` + `다음·N차 [날짜]` + `📎 첨부 N건`).
- BlockKit 메시지를 다른 메시지에서 share 할 때 자동 생성되는 embed. Slack 패턴 그대로.
- 사용처: thread 외부 (parent 채널) 의 멘션 메시지 위. thread 안 답글은 자동 컨텍스트라 mini 불필요.
- 클릭 시 우측 thread 패널 오픈.

#### D13.4 — 디테일 = 우측 사이드 패널 thread (F4 D4.1~D4.3 답습)

> **이전의 "디테일 모달" 결정 전면 폐기.** 모달 없음 → 우측 사이드 패널 thread.

- **F4 D4.1 답습** (확정):
  - 우측 사이드 패널, 너비 Desktop 380px / Tablet 380px (필요시 360 까지)
  - slide-in from right, 200ms ease-out
  - 한 번에 1 개, 새 디테일 클릭 시 슬롯 교체
  - 닫기: × / ESC
  - 메인 채팅 영역은 그대로 보임 (영향 없음)
- **F4 D4.2 답습** — 패널 상단 = 부모 메시지 (수행평가 BlockKit 카드) **채팅 흐름의 시각 그대로**. 같은 source of truth.
- **F4 D4.3 답습** — 답글 (멘션·답장 메시지 누적) 은 압축형 말풍선 (`notices.html .cmt` 스타일 재사용).
- 패널 하단 = thread 답글 composer.
- **F2 와의 관계**: F2 도 thread 패널 합류 (HANDOFF In Review 노트, 2026-05-19). F2 는 추가로 풀 페이지 canvas (수업 풀스크린) 갖되 디테일 = thread 패널 공유. F13 은 thread 패널만 (canvas 불필요). 즉 F2/F4/F13 모두 thread 패널 공유 — sprint-wide 단일 디테일 컴포넌트.

---

## D13.3 / D13.4 종합

- **수행평가 카드** = Slack BlockKit 메시지 (외곽선 없음, header + section + context + divider 블록 구성).
- **액션** = Slack 표준 hover toolbar + 메시지 하단 답글 인라인 요약. 별도 카드 액션바 없음.
- **mini** = Slack share embed (좌측 세로선 + 메타 + 본문). thread 외부 멘션 인용용.
- **디테일** = 우측 사이드 패널 thread (F4 D4.1~D4.3 답습). 모달 없음.
- F14 cross-cutting 결정 시 → 답글 동작 / 멘션 자동완성 / share embed 시그니처가 본 Feature 의 mini 결정과 동기되어야 함.

### D13.5 — 등록 흐름 (확정)

- **D13.5a — confirm prompt 없음** (E1 채택, 2026-05-19): 모달 [등록] = 즉시 BlockKit 카드 발행. design doc 시나리오의 "확인 Prompt" 폐기. 등록은 수정/삭제 가능 가정으로 reversible — confirm 마찰 회피.
- **D13.5b — S 등록 시 별도 안내 메시지 없음** (N1 채택, 2026-05-19): 카드 = BlockKit 메시지 자체가 표준 알림. 자동 텍스트·자동 @멘션 모두 불필요. 1:1 채팅 맥락에서 카드의 머신셀 자체가 충분한 신호.

## T13.1 — 최종 종합

D13.1~D13.6 의 모든 결정 완료. 6 결정 항목 (실제 sub-결정 누적 9개) 확정.

| 결정 | 핵심 |
|---|---|
| D13.1a 첨부 슬롯 | P 통합 단일 슬롯 + 두 경로 (자료실 / 직접 업로드) |
| D13.1b 메모 가시성 | M2 등록자만 보는 private |
| D13.1c 모달 레이아웃 | A Single scroll + C/S 한 모달 + 모드 토글 |
| D13.1d 마감일 의미 | T1 다중 마감 (차수별 라벨, F2 D2.1 행 패턴) |
| D13.2 자료실 picker | I1 모달 내 inline 펼침 |
| **D13.3** 카드 시각 | **BlockKit 메시지 (BK2 Pure)** + R1 요청 한 줄 압축 + F1 mini Slack share |
| **D13.4** 디테일 | **우측 사이드 패널 thread** (F4 D4.1~D4.3 답습), 모달 폐기 |
| D13.5 등록 흐름 | E1 즉시 발행 + N1 카드 자체 알림 |
| D13.6 lifecycle | L3 4 단계 + V1 배지 + dim 시그널 |

**패러다임 영향** (사용자 정정 2건 + F4 cascade):
- "안내문 = 첨부 파일" / "요청사항 = S 가 입력" — D13.1 필드 구성 재정의.
- "자료실 = 채팅 첨부의 aggregation view" (spec §3.7 일치) — D13.2 picker 의 의미.
- "수행평가 = BlockKit 메시지 + Slack thread 모델" (F4 cascade) — D13.3 액션바 폐기 / D13.4 모달 폐기.

**Open Questions 정리 (T13.2 spec 단계로 이월)**:

- 직접 업로드 파일의 자료실 view 자동 노출 정책 (자연 default: YES — 수행평가 카드 = 메시지의 일종).
- 가져오기 작동 모델 (참조 vs 복사). Slack 표준 (메시지 묶임) = 참조.
- 임박 시간 / 아카이브 시간 default (제안: 임박 24h, 아카이브 7d).

**Sprint-wide 영향 (F4 cascade 결과로 F2/F13 모두 합류)**:
- F2/F4/F13 모두 **단일 thread 패널 컴포넌트** 공유. F4 D4.1~D4.3 가 source of truth.
- F2 는 추가로 풀 페이지 canvas (수업 풀스크린) 보유. F13 은 thread 패널만으로 충분.
- F15 의 본질 재정의 영향권 — 수행평가일람도 상단 탭 (시스템 핀). F15 design 시 본 Feature 명시.

---

## Assumptions Pending User Confirmation

> T13.1 design 진행 시 하나씩 사용자에게 시각적으로 묻고 확정해야 할 가정들. D-02 준수.

- 수행평가 카드는 F2 화상수업 카드와 동등한 일급 메시지 카드
- 디테일 모달 = 정보 + 댓글(멘션·답장) 컨테이너. F2 D2.11 패턴 답습
- 자료실/채팅방 첨부 picker 는 F6 file-library 와 통합 (별도 picker 안 만듦)
- 수행평가 lifecycle 은 "등록·마감" 까지. 채점/평가는 본 sprint 범위 외

---

## Open Questions

(T13.1 / T13.2 진행하면서 모두 답 받음. 이력 보존 — 모든 항목 ✅ 처리됨.)

- ~~학생도 수행평가 등록 가능한지 (C/S 비대칭 권한)~~ → **YES (2026-05-19 확정)**. 요청사항 필드가 학생용.
- ~~마감일 "1..n 차" 의 의미~~ → **다중 마감** (T1, D13.1d 확정 2026-05-19). 차수별 따로 마감일 + 라벨.
- ~~F6 자료실 picker 의 결정 선행 여부~~ → F14/F15/F6 모두 backlog 이지만 본 Feature 단독 진행 (가정 명시) 으로 처리.
- ~~수행평가 lifecycle 의 채점 포함 여부~~ → **포함 안 함** (D13.6 확정). 등록·마감·종료까지만.
- ~~디테일 모달 전체화면 새 탭(F2 D2.8 패턴) 도입 여부~~ → **N/A** (D13.4 F4 cascade — 디테일 모달 자체 폐기, 우측 thread 패널).
- ~~**NEW**: "안내문(첨부)" 와 "자료(첨부)" 를 한 슬롯으로 통합? 두 슬롯으로 분리?~~ → **통합** (D13.1a, P 채택).
- ~~**NEW**: "메모" 의 가시성 — C 만 보는 내부 메모? C/S 둘 다 보는 공통 메모?~~ → **등록자만 보는 private** (D13.1b, M2 채택).
- ~~**T13.2 이월**: 직접 업로드 파일의 자료실 view 자동 노출 정책~~ → **YES** (2026-05-19 사용자 컨펌). spec §3.13.3.2 명시.
- ~~**T13.2 이월**: picker 가져오기 모델 (참조 vs 복사)~~ → **참조** (Slack 표준, 2026-05-19 사용자 컨펌). spec §3.13.3.1 명시 — 원본 메시지 삭제 시 "(삭제된 파일)" placeholder.
- ~~**T13.2 이월**: 임박 시간 / 아카이브 시간 default~~ → **임박 24h / 아카이브 7d** (2026-05-19 사용자 컨펌). spec §3.13.7 명시.

---

## Next Session — Pickup Notes

T13.1 / T13.2 완료. 다음 세션은 **T13.3 wireframe** 시작:

1. INSTRUCTION.md 페르소나 로드 (`#lume` 권장 — wireframe 작업)
2. `refs/decisions/_sprint.md` 의 D-01~D-05 재확인
3. **참조 spec 통독** — `chat-ui-spec.md` §3.13 전체 (3.13.1~3.13.8.1) + §3.5.4 우측 사이드 패널 + §7 row 15/16
4. **컴포넌트 재사용** — F4 T4.3 의 `wireframes/desktop-tablet/thread-detail.html` 의 `detail-panel` 그대로 + 외피만 `✱ 수행평가` 로 교체
5. 화면 인벤토리 — 생성 모달 (row 15) + BlockKit 카드 (row 16) + 우측 패널 thread (수행평가 외피) + lifecycle 4 상태 시연 + 디테일 패널의 첨부 펼침
6. D-01: T13.3 마감 = spec ↔ wireframe 동기 완성 시점. 사양에 없는 시각 결정은 D-02 (시각 옵션 필수) 적용

---

## Coordination

- 다른 Feature 와의 의존:
  - **F14 mentions-replies** — 본 Feature 카드의 @멘션·답장 동작이 그 시스템에 의존. F14 결정이 우선 또는 병행
  - **F15 right-panel-tabs** — "수행평가" 탭이 거기 들어감. 사이드바 탭 구성 결정 우선
  - **F6 file-library** — 자료실/채팅방 첨부 picker 의 결정 공유
  - **F2 video-lesson** — 카드 + 디테일 모달 = 컨테이너 패턴 재사용. F2 의 D2.5/D2.11 결정 참고
  - **F4 thread-detail** — 디테일 모달의 본문/댓글 구조 공유 검토
- Sprint-wide 결정 변경 발생 시 → `refs/decisions/_sprint.md` 업데이트

---

## Done (T13.2) — 2026-05-19 · #compass

**Scope**: `chat-ui-spec.md` §3.13 신규 작성 + cascade 4 섹션 (F4 T4.2 규율 답습 — spec 내부 일관성 확보).

**실제 변경**:

| 섹션 | 변경 |
|---|---|
| §2 Glossary | "수행평가 (Assignment)" / "수행평가 카드" / "BlockKit 메시지" 3종 신규. "우측 사이드 패널" 정의에 "수행평가" 키워드 cascade |
| §3.5.4 우측 사이드 패널 | 첫 문장 컨테이너 공유 객체 목록에 "수행평가 (§3.13)" 추가 |
| §3.6.8 공지 댓글 비교표 | 쓰레드 / 공지 2 컬럼 → 쓰레드 / 공지 / **수행평가** 3 컬럼. 모든 행 (채팅 흐름 안 표시 / 컨테이너 / 본문+댓글 / 만료 / 권한 / 학생 강조 / 헤더 아이콘 / ⋯ 메뉴) 에 수행평가 값 추가 |
| **§3.13 (NEW)** | 8 sub-section — 3.13.1 정의 / 3.13.2 작성 경로 / 3.13.3 생성 모달 (+ 3.13.3.1 picker / 3.13.3.2 자동 노출) / 3.13.4 BlockKit 카드 / 3.13.5 디테일 우측 thread 패널 / 3.13.6 mini share embed / 3.13.7 lifecycle / 3.13.8 등록 흐름 (+ 3.13.8.1 진입점 정리) |
| §7 화면 인벤토리 | row 15 (수행평가 생성 모달) + row 16 (수행평가 BlockKit 카드) 신규. 우측 패널 (수행평가 외피) 은 row 7 컴포넌트 공유라 별도 row 없음 |

**T13.1 결정 codify (D13.1~D13.6, 9 sub-결정)**:

| Design 결정 | spec 위치 |
|---|---|
| D13.1a 첨부 단일 슬롯 | §3.13.3 "첨부" 행 + 인용 |
| D13.1b 메모 private | §3.13.3 "메모 (나만 봄)" 행 + §3.13.4 header 블록 노트 |
| D13.1c Single scroll + C/S 한 모달 | §3.13.3 도입부 |
| D13.1d 마감일 다중 차수 + 행 패턴 | §3.13.3 "마감일" 행 + §3.13.4 마감일 section |
| D13.2 picker inline 펼침 | §3.13.3.1 |
| D13.3a 카드 BK2 Pure BlockKit | §3.13.4 블록 표 + hover toolbar 표 |
| D13.3b mini Slack share 표준 | §3.13.6 |
| D13.4 디테일 우측 thread 패널 (F4 cascade) | §3.13.5 |
| D13.5a 즉시 발행 / D13.5b 별도 안내 없음 | §3.13.8 step 3~4 |
| D13.6 4 단계 lifecycle + V1 시그널 | §3.13.7 표 |

**T13.2 이월 4 default (2026-05-19 사용자 컨펌)**:

| 결정 | spec 위치 |
|---|---|
| 직접 업로드 → 자료실 자동 노출 = **YES** | §3.13.3.2 |
| picker 가져오기 모델 = **참조** (Slack 표준, 원본 삭제 시 placeholder) | §3.13.3.1 |
| 임박 자동 전이 = **마감 24h 전** | §3.13.7 표 |
| 아카이브 자동 전이 = **모든 차수 마감 후 7일** | §3.13.7 표 |

**D-01 self-check**:
- ✅ spec 내부 일관성 — §3.5.4 / §3.6.8 cascade 로 F13 추가 후에도 다른 섹션 self-referential 무결.
- ✅ §3.13 의 모든 내부 cross-link (`§3.5.4` / `§3.7` / `§3.13.3~3.13.8`) 의 target anchor 존재 확인.
- ⚠️ §3.14 / §3.15 cross-link 은 미정 (각 Feature 의 spec 작성 후 채워짐) — §8 TODO 에 "§3.14 멘션·답장 spec 작성" / "§3.15 우측 사이드바 탭 시스템 spec" 항목 기존 보존. F13 추가 TODO 0건.
- ⚠️ **wireframe 동기는 T13.3 책임** (의도된 잔존, F4 T4.2 동일 패턴). `assignment.html` 은 아직 생성되지 않음 — T13.3 마감 시점에 spec ↔ wireframe 동기 완성.

**D-02 self-check** — T13.2 진입 직전 4 default 모두 사용자 컨펌. spec 작성 중 신규 추측 0건.

**D-05 self-check** — spec 작성 작업이라 codex Sub Agent 사용 안 함 (D-05 는 UI/UX 작업 대상). cross-link 무결성 의심 시 codex `#compass` 정밀 리뷰 가능 — 본 T13.2 에서는 grep validation 으로 충분 판단.

**다음 unblock**:
- **T13.3 wireframe** — `assignment.html` 작성. spec §3.13 + F4 T4.3 `thread-detail.html` 의 `detail-panel` 컴포넌트 재사용. `#lume` 권장.
- **T13.4 review & refactor** — T13.3 완료 후. F2/F4 와의 시각 일관성 + spec ↔ wireframe 최종 동기 점검. codex Sub Agent `#lume` 권장 (D-05).

**Sprint-wide 영향**:
- §2 Glossary 의 "BlockKit 메시지" 정의는 F2 T2.2 (§3.8 확장) 가 동일 용어 마주칠 때 재사용 가능 — 충돌 시 F2 가 정의 정밀화. 본 T13.2 의 정의는 화상수업·수행평가 양쪽 cover 하는 sprint-wide 일반 정의로 둠.
- F2 T2.2 가 동시 in-progress (chat-ui-spec.md) — minimal Edit 패치 + cell 단위 수정으로 처리해 충돌 없음. F2 가 §3.6 (공지) 번호 재배치를 결정할 경우 §3.13.5 / §3.13.6.8 비교표의 `(§3.6)` cross-link 는 F2 작업자가 cascade.

---

## Done (T13.3) — 2026-05-19 · #lume

**Scope**: `wireframes/desktop-tablet/assignment.html` 신규 작성 + `wireframes/README.md` 인덱스/태그 사전 등재. spec §3.13 ↔ wireframe 동기 완성 (F13 D-01 cascade 마감).

**실제 변경**:

| 파일 | 변경 |
|---|---|
| **`wireframes/desktop-tablet/assignment.html` (NEW)** | 11 화면 (Standard 10 + 보조 strip 1) — Screen 01 진입점 / 02 생성 모달 C / 03 생성 모달 S / 04 picker inline 펼침 / 05 BlockKit 카드 등록 직후 / 06 hover toolbar + ⋯ 메뉴 / 07 lifecycle 4-up 비교 / 08 우측 thread 패널 답글 0건 / 09 우측 thread 패널 답글 누적 + 첨부 펼침 (S 등록 변형 — 요청 시연) / 10 mini share embed / 11 패널 상태 보조 strip (로딩 / 권한 / 부모 삭제) |
| `wireframes/README.md` | 인덱스 표에 `assignment` 행 추가 (화면 11 · 태그 `#feature` `#assignment` `#blockkit` `#lifecycle` `#right-panel` `#slack-model`). 태그 사전에 `#assignment` / `#blockkit` / `#lifecycle` 3종 신규 등재. |

**D-02 사용자 시각 확정 (작업 중)**:

| 결정 | 채택 |
|---|---|
| 화면 인벤토리 규모 | **Standard 10 화면** (compact / standard / full 중) |
| Lifecycle 시연 방식 | **2x2 4-up 가로 비교 한 frame** (chat 컨텍스트 없이 카드 컴포넌트만) |

**사용자 추가 지시 (작업 중간)**:

- **카톡식 좌·우 분기 + 노란 말풍선 폐기 → Slack 표준 좌측 정렬**. 모든 메시지 = avatar + 이름·역할 배지·시각 행 + 본문 평문. `.msg-row.right` / `.cmt.right` / `.meta-line` / `.who-name` 전면 폐기. 새 패턴 = `.who-line` + `.who-tag.c/.s` (역할 배지) + `.tm` (시각). `.bubble` 은 transparent + padding 0. 11 화면 + answer + 답글 + 패널 안 부모 메시지 전부 일괄 적용.

**codex Sub Agent 정밀 리뷰 (D-05) — `#lume`**:

- 결과: **critical 0 / major 5 / minor 4**. 통과 전 보완 필요 판정.
- 반영 (major 전체):
  - **#1 picker 발신자 필터** — Screen 04 picker-row 에 `[발신자 ▾]` 추가 (§3.7 일치).
  - **#2 bk-request (💭 요청) 시연 누락** — Screen 09 카드를 S 등록 변형 (학생=민수 작성) 으로 교체. 카드와 패널 모두 요청 블록 노출. S 등록 변형 1개로 §3.13.4 `bk-request` 블록 + §3.13.5 패널 확장 모두 시연.
  - **#3 detail-head ↗ 단독 노출 → ⋯ 메뉴 안 항목으로** — Screen 08, 09 헤더에서 `↗` 제거. ⋯ 메뉴 dropdown 에 `부모 메시지로 이동` / `알림 받기` / `링크 복사` / `수정` (등록자만) / `삭제` (등록자만) 5 항목 노출.
  - **#4 reply-composer mini-toolbar 누락** — Screen 08, 09 패널 하단 composer 에 `B · I · 🔗 · fx · 📎 · 😊 · @` toolbar 이식 (`thread-detail.html` `.mini-toolbar` 패턴).
  - **#5 패널 상태 (로딩/권한/부모 삭제) 미시연** — Screen 11 보조 strip 신규 (로딩 skeleton / 🔒 권한 없음 / 부모 삭제됨 placeholder). spec §3.5.4 의 빈/길이/로딩/에러 표 cover.
- Minor 4 부분 반영:
  - minor #1 (메인 카드 box-shadow 강조) — Slack refactor 와 같은 맥락. 패널 열린 부모 메시지는 좌측 보라 marker 로 변경. 카드 자체 box-shadow 강조 폐기.
  - minor #2~4 (WCAG 대비 / focus-visible / 작은 폰트 / C·S 모달 라벨 일관성) — 본 task 에서는 부분 반영 (lifecycle 배지 텍스트·아이콘 동반 강화). 추가 polish 는 T13.4 review & refactor 의 codex Sub Agent 패스에서 처리 가능.

**D-01 self-check (spec ↔ wireframe 매핑)**:

| spec § | wireframe 시연 |
|---|---|
| §3.13.1 정의 (BlockKit 메시지 · 우측 패널 · C/S 동등) | Screen 02 vs 03 (C/S) · 05 (카드) · 08~09 (패널) · 09 (S 등록 변형) ✅ |
| §3.13.2 작성 경로 | Screen 01 ✅ |
| §3.13.3 생성 모달 + 표 (필드 5종 + C/S) | Screen 02 (C) + 03 (S) — 차이 정확히 모드 배지 + 요청사항 두 곳 ✅ |
| §3.13.3.1 picker (검색 + 필터 3종 + 체크리스트 + 선택 N건) | Screen 04 — 발신자 필터 포함 ✅ |
| §3.13.3.2 직접 업로드 자료실 자동 노출 | Screen 02 attach-hint 마이크로카피 ✅ |
| §3.13.4 BlockKit 블록 표 (7 블록) | Screen 05·06·09 (요청 포함 — S 등록) + Screen 07 (lifecycle context) ✅ |
| §3.13.4 hover toolbar | Screen 06 ✅ |
| §3.13.4 답글 인라인 요약 | Screen 06 (답글 1) · 09 (답글 3) ✅ |
| §3.13.5 우측 패널 (380px / sticky / 부모 = 카드 / 답글 누적 / 확장) | Screen 08 (답글 0) + 09 (답글 3 + 확장) ✅ |
| §3.13.5 ⋯ 메뉴 5 항목 | Screen 06 (카드) + Screen 08~09 패널 detail-head ✅ |
| §3.13.6 mini share embed | Screen 10 ✅ |
| §3.13.7 lifecycle 4 상태 + 시그널 | Screen 07 (4-up) ✅ |
| §3.13.8 등록 흐름 (즉시 발행 · 별도 안내 없음) | Screen 02 micro-foot + Screen 05 직후 카드 ✅ |
| §3.13.8.1 진입점 5종 | Screen 06 (hover) + 09 (답글 footer) + 10 (mini) → 동일 패널 컴포넌트 ✅ |
| §3.5.4 우측 사이드 패널 (sticky head/composer + 빈/로딩/권한/삭제) | Screen 08~09 + 11 보조 strip ✅ |

→ **D-01 통과**. spec ↔ wireframe diff 0. F13 동기 완성.

**D-02 self-check** — 화면 인벤토리 + lifecycle 시연 방식 사용자 시각 확정. 사용자 중간 지시 (Slack 채팅 refactor) 도 즉시 반영. 추측 0건.

**D-05 self-check** — codex Sub Agent `#lume` 정밀 리뷰 1회 진행. critical 0 / major 5 (모두 반영) / minor 4 (1건 반영, 3건 T13.4 ScreenSync 또는 부분 반영).

**Sprint-wide 영향 / Follow-up 권장**:

- **카톡식 채팅 흐름 폐기 cascade** — `assignment.html` 만 Slack 식. 기존 `thread-detail.html` / `onboarding.html` / `notices.html` / `composer-rich-input.html` 도 동일하게 `.msg-row.right` + 노란 말풍선 패턴을 쓰고 있어 sprint-wide 일관성 측면에서 cascade 필요. **본 task scope 외 — 별도 follow-up task** 로 추가 권장 (예: "T(new): refactor — 기존 wireframe 4개 채팅 흐름 Slack 표준 cascade").
- T13.4 (review & refactor) 에서 F2/F4 와의 일관성 점검 + minor 잔존 (WCAG 대비 / focus-visible / C·S 모달 라벨 일관성) 처리.

**다음 unblock**:
- **T13.4 review & refactor F13** — F2/F4 와 시각 일관성 + spec ↔ wireframe 최종 동기 점검. codex Sub Agent `#lume` 권장. 단 F2 T2.3 가 아직 in_progress 라 F2/F13 시각 일관성 점검은 F2 wireframe 완료 후 의미가 있음.

**Plan**: `.claude/plans/logical-inventing-donut.md`.
