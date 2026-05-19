# F13: assignment — Design Doc

> 시나리오: 수행평가 등록 (Action Panel → 생성 모달 → Slack BlockKit 카드 → @멘션·답장 → 우측 thread 패널 → 메인 영역 상단 탭 목록)
> Wireframe slug: **`assignment`**

---

## Type

**docs + ideation** — chat-ui-spec.md 의 §3.13 신규 + `wireframes/desktop-tablet/assignment.html` 산출. 수행평가 도메인 객체 (생성 모달 / BlockKit 카드 / 우측 thread 패널) 의 시각/UX 결정.

---

## Goals

1. **수행평가 도메인 객체** — 과목·마감일(1..n차)·메모·안내문·요청사항(학생용) 을 한 카드 안에 담는다. 화상수업 카드(F2) 와 같은 일급 메시지 카드.
2. **첨부 자료의 흡수** — 자료실(F6) 또는 채팅방에 이미 올려진 파일·이미지를 다중 선택해 수행평가에 붙일 수 있다. (자료의 일관된 source of truth)
3. **@멘션·답장으로 살아 있는 카드** — 카드는 등록 후에도 채팅의 @멘션·답장(F14) 을 통해 계속 호출되며, 호출된 메시지들이 우측 thread 패널의 답글로 누적된다.
4. **우측 thread 패널 = 컨텐츠 컨테이너** — 정보 + 멘션·답장 메시지를 한 패널에서 본다. 별도 페이지 아님.
5. **목록은 메인 영역 상단 탭에서** — 채팅 흐름에서 누락된 카드는 `수행평가` 탭(F15) 에서 일람.

## Non-Goals

- @멘션·답장 자체의 UX (자동완성, 멘션 가능대상 리스트, 답장 → 자동 멘션 변환) — **F14 mentions-replies** 로 위임. 본 Feature 는 그 시스템을 "사용" 하는 것만 다룬다.
- 메인 영역 상단 탭 시스템 자체 (탭 구성·전환·반응형) — **F15 main-area-tabs** 로 위임. "수행평가" 탭이 거기 들어간다는 것만 명시.
- 자료실 통합 동작 (다중 선택 UI) — **F6 file-library** 결정 따름.
- 학생의 제출물 채점/평가 UX — 본 sprint 범위 외 (별도 sprint 또는 후속 Feature).
- 모바일 레이아웃 — D-03 에 따라 2차 트랙.

---

## Scenario (사용자 제공)

```
[C 또는 S]  [+] → Action Panel → '수행평가'
            → 수행평가 생성 모달 열림
              · 과목
              · 마감일 (1..n 차)
              · 메모 (선택)
              · 안내문 (선택)
              · 요청사항 (학생 등록 시)
              · (선택) 자료실/채팅방에 올려진 파일·이미지 다중 선택해 첨부
            → '등록' → 확인 Prompt → 확인
            → 채팅에 수행평가 카드 생성

[채팅 활용] 카드는 @ 으로 멘션 가능 (F14)
            카드의 '답장' 버튼 → composer 에 자동 멘션 (F14)
            멘션한 메시지의 상단에는 카드 작은 요약본(링크 형태) 노출
              → hover `💬` 또는 mini 클릭 시 우측 thread 패널 오픈

[디테일]    우측 thread 패널
              · 수행평가 정보 (과목 / 마감일 / 안내문 / 메모 / 요청사항 / 첨부 자료)
              · 멘션·답장된 메시지들이 댓글처럼 시간순 누적

[목록]      우측 사이드바 '수행평가' 탭(F15) → 목록 일람
            ! @멘션·답장의 적극적 활용을 시스템이 유도/보장해야 함 → F14 에서 규정
```

---

## Key Design Decisions (T13.1 — 확정 2026-05-19)

> T13.1 완료. D-02 (시각 옵션) + D-05 (Slack 패턴 차용) 적용. 사용자 정정 2건 + F4 Slack 모델 cascade 로 큰 패러다임 변경 발생 — 디테일은 [active/F13-assignment.md](../../active/F13-assignment.md) 참조.

### 패러다임 변경 (정정 / cascade)

| 변경 | 영향 |
|---|---|
| "안내문 = 첨부 파일" | D13.1 필드 — 안내문/첨부 통합, 단일 슬롯 |
| "요청사항 = S 가 입력" | C/S 한 모달 + 모드 토글, S 모드만 노출 |
| "자료실 = 채팅 첨부 view" (spec §3.7 일치) | D13.2 picker — "가져오기" = 이전 채팅 첨부 재참조 |
| **F4 Slack 모델 cascade** | **D13.3 액션바 폐기 / D13.4 모달 폐기 → 우측 thread 패널** |
| 수행평가 = BlockKit 메시지 | 외곽선 박스 없음, header/section/context/divider 블록 구성 |

### D13.1 — 생성 모달

- **레이아웃 A** Single scroll, onboarding 모달 baseline.
- **C/S 한 모달 + 모드 토글** — S 모드일 때만 "요청사항" 필드 노출.
- **필드 순서**: 과목 (dropdown) → 마감일 (1..n차 행) → 메모 (private, 등록자만) → [S만] 요청사항 → 첨부.
- **D13.1d 마감일 T1 다중 마감** — 차수별 따로 마감일 + 라벨 (예: 1차 초안 / 2차 피드백 / 3차 최종). F2 D2.1 의 행 패턴 답습 + 차수 번호 자동 매김 + [+ 차수 추가].
- **D13.1b 메모 M2 private** — 등록자만 보는 필드. 모달 라벨 "메모 (나만 봄)". 카드/디테일 상대 시점 미렌더.
- **D13.1a 첨부 P 단일 슬롯** — "안내문 / 자료" 분리하지 않음. 두 경로 — (a) 자료실 picker + (b) 직접 업로드.

### D13.2 — 자료실 picker

- **UI I1** 모달 내 inline 펼침. "자료실에서" 버튼 클릭 → 그 자리에 picker 영역 펼침 (검색 + 필터 + 체크리스트 + 선택 수).
- **소스 정의** — 자료실 = 채팅방의 모든 첨부 aggregation view (spec §3.7). "가져오기" = 이전 채팅 첨부 재참조.
- **직접 업로드** = OS 파일 선택 dialog.
- **T13.2 spec 단계로 이월**: 직접 업로드 파일의 자료실 view 자동 노출 정책 (default YES 제안), 가져오기 = 참조 vs 복사 (default 참조 제안).

### D13.3 — 카드 = Slack BlockKit 메시지

- **BK2 Pure BlockKit** — 외곽선 박스 없음. 일반 메시지 흐름에 자연 합류.
- **블록 구성**: header (`✱ 수행평가 · 과목`) / divider / section (마감일·이후 차수 압축) / section (메모, 등록자만) / section (요청, S 등록 시만, R1 한 줄 압축) / section (첨부 N건) / context (상태 시그널).
- **이전 카드 액션바 전면 폐기** — Slack 표준 hover toolbar (`😀+` react / `✓` / `💬` thread / `⋯` 더보기) 만.
- **답글 인라인 요약 없음** — 메시지 하단 `💬 답글 N개 · 최근 시각` 라인은 표시하지 않는다. 재진입은 hover `💬`.
- **mini (멘션 인용) F1** — Slack share 표준 (좌측 회색 세로선 + 메타 + 본문). thread 외부 멘션용. thread 내 답글은 자동 컨텍스트로 mini 불필요.

### D13.4 — 디테일 = 우측 사이드 패널 thread (F4 D4.1~D4.3 답습)

> **이전의 "디테일 모달" 결정 전면 폐기.**

- **F4 D4.1**: 우측 사이드 패널, Desktop 380px / Tablet 360~380px, slide-in from right 200ms, 한 번에 1 개, 닫기 × / ESC.
- **F4 D4.2**: 패널 상단 = 쓰레드 시작 메시지 = BlockKit 카드 채팅 흐름 시각 그대로.
- **F4 D4.3**: 답글 = 압축형 말풍선 (`notices.html .cmt` 스타일 재사용). 시간순 누적.
- 패널 하단 = thread 답글 composer.
- **F2 와의 차이**: F2 는 workspace 모달 유지 (의도된 분기, F4 doc Non-Goal 명시).

### D13.5 — 등록 흐름

- **D13.5a E1 즉시 발행** — confirm prompt 없음. 모달 [등록] = 즉시 BlockKit 카드 발행. design doc 시나리오 "확인 Prompt" 폐기.
- **D13.5b N1 카드 자체가 알림** — S 등록 시도 별도 안내 메시지/자동 멘션 없음. 1:1 채팅 맥락에서 BlockKit 메시지 자체가 충분.

### D13.6 — Lifecycle

- **단계 L3** 등록 → 임박 → 마감 → 종료(아카이브) 4 단계.
- **다중 마감 결합**: 카드 상태 = 다음 미완 차수의 상태. 모든 차수 마감 후 N일 → 종료/아카이브.
- **임박 시간 / 아카이브 시간** = spec 단계 default 결정 (제안: 임박 24h, 아카이브 7d).
- **시각 시그널 V1 배지 + dim** — 등록 (배지 없음) / 임박 (⚠ 노란) / 마감 (✖ 회색) / 종료 ([종료] + 카드 dim). 색상 단독 의존 금지 (텍스트·아이콘 동반, WCAG AA).
- 사이드바 그룹핑은 **F15 의존** — F15 결정 시 동기.

---

## Approach

**Process** (D-01 + D-02 + D-05):

1. **T13.1 design** — D13.1~D13.6 결정을 시각 옵션으로 순차 컨펌.
   - **F14 mentions-replies** / **F15 main-area-tabs** 의 핵심 결정(자동완성 / 답장→자동 멘션 / 메인 영역 상단 탭 구성) 은 본 Feature 전에 또는 병렬로 확정되어야 함 → 의존성 명시.
2. **T13.2 spec** — §3.13 신규 작성.
3. **T13.3 wireframe** — `assignment.html` 작성. F2 의 BlockKit 카드 패턴, F4 의 우측 thread 패널 구조 재사용 검토.
4. **T13.4 review & refactor** — codex Sub Agent (`#lume`) 정밀 리뷰. spec ↔ wireframe diff 0.

**Agent teams**:
- D13.2 첨부 picker / D13.4 우측 thread 패널 같은 큰 갈래는 codex 에게 두 번째 안 받아 비교 (D-05).
- F14·F15 와의 의존성 때문에 단일 세션은 적합 — 순차 진행.

---

## References

- 기획서: `chat-ui-spec.md` §3.13 (작성 예정)
- 기존 wireframe: `wireframes/desktop-tablet/onboarding.html` (디자인 시스템 reference)
- 같은 패턴 Feature: **F2 video-lesson** (BlockKit 카드 + 우측 thread 패널 = 컨테이너 패턴)
- 의존 Feature: **F14 mentions-replies** (@멘션·답장 시스템) / **F15 main-area-tabs** (목록 탭) / **F6 file-library** (첨부 picker)
- INSTRUCTION: `sprints/wireframe/INSTRUCTION.md` (D-01~D-05)

---

## Open Questions

> T13.1 에서 정리. 미해결 항목은 T13.2 spec 또는 후속 sprint 로 이월.

- [x] 학생도 수행평가를 등록할 수 있는가? — **YES (2026-05-19 확정)**. S 등록 시만 "요청사항" 필드 노출.
- [x] 마감일 "1..n 차" 의미 — **다중 마감** (차수별 따로 마감일 + 라벨). T1 채택.
- [x] 자료실 picker 의 결정 — **본 Feature 선행, F6 와 정합** (자료실 정의는 spec §3.7 이미 명시).
- [x] lifecycle 의 채점 포함 여부 — **포함 안 함**. design doc Non-Goal 답습. 등록·마감·종료까지만.
- [x] 디테일 모달 "전체화면 새 탭" (F2 D2.8) 도입 — **N/A**. F4 cascade 로 디테일 모달 자체 폐기 → 우측 thread 패널. F2 D2.8 같은 패턴은 본 Feature 와 무관.
- [ ] **T13.2 이월** — 직접 업로드 파일의 자료실 view 자동 노출 정책 (제안: YES).
- [ ] **T13.2 이월** — picker 가져오기 모델 (참조 vs 복사). 제안: 참조 (Slack 표준).
- [ ] **T13.2 이월** — 임박 시간 / 아카이브 시간 default (제안: 24h / 7d).
