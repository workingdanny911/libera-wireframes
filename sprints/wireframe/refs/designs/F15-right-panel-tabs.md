# F15: right-panel-tabs — Design Doc

> 우측 사이드바 탭 시스템 — 프로필 / 쓰레드 / 화상수업 / 자료실 / 수행평가 등 도메인 객체별 일람 탭. **F6 file-library** 와 통합.
> Wireframe slug: **`right-panel-tabs`**

---

## Type

**docs + ideation** — chat-ui-spec.md 의 §3.15 신규 + §3.7 자료실 갱신 + `wireframes/desktop-tablet/right-panel-tabs.html` 산출. 채팅방의 오른쪽 영역 정보 아키텍처 결정.

---

## Goals

1. **도메인 객체별 일람** — 채팅 흐름에서 흘러 지나간 일급 객체(쓰레드 / 화상수업 / 자료 / 수행평가 / ...) 를 우측 사이드바 탭에서 일람.
2. **프로필 = 첫 탭** — 채팅방 상대(C/S/그룹) 정보. 기본 탭.
3. **F6 자료실 통합** — 기존 F6 file-library 의 "자료실" 이 본 시스템의 한 탭. F6 결정과 동기.
4. **확장 가능 구조** — 향후 도메인 객체 추가 시 새 탭 등록만으로 확장 가능 (e.g., 캘린더 / 공지 / 출석부 등).
5. **탭 콘텐츠와 채팅의 연결** — 탭 안 항목 클릭 → 채팅 원 위치로 점프 또는 디테일 모달 오픈.

## Non-Goals

- 각 탭 내부 콘텐츠의 디테일 UX — 자료실(F6) / 쓰레드(F4) / 화상수업(F2) / 수행평가(F13) 각 Feature 가 소유. 본 Feature 는 **탭 컨테이너** 만.
- 프로필 편집 UX — 본 sprint 범위 외 (또는 F1 onboarding 결정 따름).
- 우측 패널의 펼침/접힘 토글 자체 — 기존 채팅방 레이아웃 결정 따름 (F1).
- 모바일 레이아웃 — D-03 에 따라 2차 트랙.

---

## Scenario (사용자 제공 — 발췌)

```
[탭 구성]   채팅방 우측 사이드바
              · 프로필
              · 쓰레드
              · 화상수업
              · 자료실
              · 수행평가
              · (확장 가능)

[탭 전환]   탭 클릭 → 패널 내용 교체 (채팅방은 그대로)

[탭 콘텐츠] 각 탭은 도메인 객체 목록 (시간 역순 / 상태별 그룹 등)
            클릭 → 디테일 모달 (해당 Feature 가 정의) 또는 원 메시지 위치로 점프
```

---

## Key Design Decisions (T15.1 에서 결정 — 사용자 컨펌 필요)

> D-02: 각 항목은 wireframe 작성 전에 **시각적 옵션(ASCII or 임시 HTML)** 으로 사용자에게 묻고 확정한다.

### D15.1 탭 시각 패턴
- 가로 탭 (상단) vs 세로 아이콘 rail (왼쪽) vs 세그먼트 컨트롤
- 활성 탭 강조 (하단 라인 / 배경 / 색상)
- 탭이 5~6개일 때 overflow 처리 (스크롤 / `더보기` 메뉴)

### D15.2 탭 순서·default
- 기본 활성 탭 = 프로필
- 순서: 프로필 → 쓰레드 → 화상수업 → 자료실 → 수행평가? 또는 도메인 우선?
- 채팅방 종류(1:1 vs 그룹)에 따라 탭 구성 차이가 있는가

### D15.3 각 탭의 콘텐츠 레이아웃 (공통 패턴)
- 항목 row 의 공통 구조 — 아이콘 / 제목 / 부가 메타 (날짜·상태) / 액션
- 필터·정렬 컨트롤의 위치 (탭 상단 작은 영역)
- 빈 상태(empty state) 의 톤

### D15.4 항목 클릭 동작의 통일
- 객체 디테일 모달 오픈 vs 원 메시지로 점프 — 도메인별 다른지, 통일하는지
- "원 메시지로 점프" 의 시각 피드백 (스크롤 + 하이라이트 등)

### D15.5 자료실(F6) 통합
- F6 의 기존 "우측 패널의 자료 탭 vs 별도 화면" 결정과 동기
- 본 시스템 채택 시 → F6 의 "자료실" 은 본 탭의 하나 (별도 페이지 X) 로 확정
- 필터·검색 UI 는 F6 결정 그대로 따름

### D15.6 도메인 Feature 와의 인터페이스
- 탭 등록 메커니즘 — 각 도메인 Feature 가 자기 탭을 어떻게 등록하는지 spec 명시
- 탭 빈도/배지 표시 (안 읽음 수 / 임박 / 미응답 등) — 각 도메인이 어떤 신호를 제공하는지

---

## Approach

**Process** (D-01 + D-02 + D-05):

1. **T15.1 design** — D15.1~D15.6 결정을 시각 옵션으로 순차 컨펌. **F6 file-library** 와 결정 동기 — F6 의 핵심 결정이 본 Feature 와 충돌하지 않게.
2. **T15.2 spec** — §3.15 신규 + §3.7 자료실 갱신. 본 Feature 가 자료실의 위치를 확정하므로 F6 spec 도 함께 보정.
3. **T15.3 wireframe** — `right-panel-tabs.html` 작성. 5개 탭의 빈 상태 + 항목 있는 상태 + 활성 전환을 시연.
4. **T15.4 review & refactor** — codex Sub Agent (`#lume`) 정밀 리뷰. F6/F13/F4/F2 의 디테일과 일관성 확인.

**Agent teams**:
- D15.1 탭 시각 패턴 (가로 vs 세로 rail vs 세그먼트) 는 codex 에게 대안 받기 (D-05).
- F6 와의 동기는 단일 세션 진행이 유리.

---

## References

- 기획서: `chat-ui-spec.md` §3.15 (작성 예정), §3.7 자료실 (갱신)
- 기존 wireframe: `wireframes/desktop-tablet/onboarding.html` (디자인 시스템 reference)
- 외부 UX 패턴:
  - Notion 의 우측 사이드 패널 (Comments / All updates)
  - Linear 의 issue 우측 패널 (Activity / Properties)
  - Slack 의 채널 우측 패널 (Members / Pinned / Files)
- INSTRUCTION: `sprints/wireframe/INSTRUCTION.md` (D-01~D-05)

---

## Open Questions

- [ ] 우측 패널의 펼침/접힘 토글이 이미 F1 onboarding 에서 결정됐는가? 미정이면 본 Feature 가 결정해야
- [ ] 채팅방 종류(1:1 vs 그룹)에 따라 탭 구성 차이 — 운영팀·AI 가 들어간 그룹에서 추가 탭 필요?
- [ ] 탭 콘텐츠의 정렬·필터 — 도메인 Feature 가 정의 vs 본 Feature 가 공통 패턴 강제
- [ ] 탭 항목의 안 읽음 배지 — F4/F2/F13 의 lifecycle 정의에 의존
- [ ] 향후 캘린더(F9) / 공지 / 출석부 등의 탭 추가 정책
