# F1: Foundation

> **Status**: ✅ Done · **Completed**: 2026-05-19
> 본 sprint 의 출발점이 된 작업. spec 초안 + wireframe 시스템 구축 + 3 시나리오 작성까지.
> **Archive note**: Slack pivot 이전 결정이 포함된 역사 기록이다. 현재 source of truth 는 `chat-ui-spec.md`, `BACKLOG.md`, `active/`, `refs/designs/` 의 최신 문서다.

---

## Scope

이 sprint 가 정식 출범하기 전, 사용자와 채팅 UI 의 기반을 잡는 과정에서 자연스럽게 만들어진 산출물들. Sprint 출범 시점에 회고하여 한 Feature 로 묶어 archive.

---

## Deliverables

### 1. `chat-ui-spec.md` — 도메인 spec 초안

self-contained 형태로 작성. 외부 레퍼런스 ("카톡 참고", "Slack 참고") 의존성을 본문에 풀어쓴 단독 문서.

**포함 섹션**:
- §0 문서 메타 + 타겟 플랫폼 정책 (Desktop+Tablet 1차, Mobile 2차)
- §1 도메인 & 페르소나 (C/S/운영팀/AI 4 발신자)
- §2 용어집
- §3 기능 명세
  - §3.1 메시지 기본 (답장/전달/리액션/읽음·전송 상태/작성중 인디케이터/검색/예약 전송/캡쳐)
  - §3.2 입력/작성 (Slack-style composer + 수식 4트리거 + 카톡-style 첨부)
  - §3.3 액션 패널 ([+] 버튼)
  - §3.4 그룹핑 & 태깅
  - §3.5 쓰레드 (블럭/풀어보기/상세)
  - §3.6 공지 (Pinned Notice — 다건 관리 + 만료)
  - §3.7~3.12 자료실 / 화상수업 / 자료 요청 / 캘린더 / 다중 발신자 / 묶음 리포트
- §4 차별점
- §5 상태 ID 체계 (C01/S01 등)
- §6 사용 시나리오 (Flows — 슬러그 식별)
- §7 화면 인벤토리
- §8 TODO
- §9 레퍼런스
- 부록 A 인삿말 예시

### 2. wireframe 식별 시스템 — 슬러그 + 태그

번호 (scenario-01, …) 폐기 결정. 다음 시스템 정착:
- 파일명 = `{topic-slug}.html` (kebab-case)
- ID = 슬러그 그대로
- 분류 = 태그 (`#flow` `#feature` `#composer` `#math` …) 만
- `wireframes/README.md` 가 유일한 글로벌 인덱스 — 모든 wireframe 한 테이블에 정리 + 태그 사전 + 새 wireframe 추가 가이드 포함

→ 이 결정은 D-04 (sprint-wide) 로 정착.

### 3. 3 시나리오 wireframe (Desktop + Tablet)

| Slug | 주제 | 화면 |
|---|---|---|
| `onboarding` | 학생 첫 배정 → 인삿말 → 답장 → 쓰레드 첫 등록 → 풀어보기 | 9 |
| `composer-rich-input` | 정말정말 간편한 수식 입력 (4트리거 + 자동완성 + 팔레트 + 단축 입력 + Live Preview) + 사진·파일 첨부 (드래그 앤 드롭 + Slack preview stripe + 카톡 그리드 1/2/3/4/+N) | 9 |
| `notices` | 메시지 공지화 (경로 B) → 작성 모달 → 단건 → 학생 펄스 → 다건 → 펼치기 → 상세+댓글 → 만료 | 9 |

기준 해상도: **1280×760** (데스크톱). 태블릿은 동일 레이아웃 반응형 축소.

### 4. 디자인 시스템 (CSS 토큰)

3 wireframe 이 공유하는 컴포넌트 시스템:
- 3단 frame (사이드바 260 / 중앙 chat / 우측 패널 320)
- Slack-style composer (formatting toolbar + body + actions bar) — **멘션 @ 제외, 수식 ∑ 추가**
- 메시지 말풍선 (좌/우 정렬, reply quote, meta-line 읽음 표시)
- 쓰레드 블럭 (보라 #5E27F0) / 풀어보기 border (보라 점선)
- 공지 막대 (노랑 #FEF3C7) / 카테고리 색상 점
- 카톡 사진 그리드 (1/2/3/4 + +N 오버레이) / 파일 카드
- 수식 영역 (보라 배경 #F4EDFF + 보라 caret) + Live Preview 박스
- 드래그 앤 드롭 overlay (보라 점선 + 큰 안내)

색상 토큰:
- 강조 보라 #5E27F0 / 보조 보라 #EEE7FF, #F4EDFF
- 강조 노랑 #FFE89A / 공지 #FEF3C7
- 빨강 강조 #EF4444 (선택 모드 border, 배지)
- 다크 #1F2328 / 회색 계열

### 5. 아카이브된 모바일 wireframe

`wireframes/_archived/mobile/onboarding.html` — 1차 정책 (Desktop+Tablet) 확정 이전에 만든 모바일 사이즈(360px) wireframe. 2차 모바일 작업 시 재사용 가능.

---

## Decisions Made

| ID | 결정 |
|---|---|
| **타겟 플랫폼** | 1차 = Desktop + Tablet (동일 레이아웃 반응형 공유). Mobile = 2차 트랙. → D-03 |
| **wireframe 식별** | 슬러그 + 태그. 번호 매기지 않음. → D-04 |
| **spec ↔ wireframe 동기** | 둘 다 함께 업데이트가 원칙. → D-01 |
| **시각적 질문** | 추측 금지, 옵션은 항상 HTML/ASCII 로 시각화. → D-02 |
| **codex 활용** | UI/UX 영역에서 적극 활용. Sub Agent dispatch + 페르소나 전달. → D-05 |
| **composer 레퍼런스** | Slack 입력창 그대로. 멘션 @ 제외, 수식 ∑ 추가. |
| **수식 트리거** | 4가지 (`$` / `$$` / 툴바 ∑ / `⌘/Ctrl + M`). LaTeX 모르는 사용자도 1초 안에 시작 가능해야 함. |
| **첨부 모델** | 작성은 Slack-style (preview stripe + 다중 첨부 + 캡션 = 한 메시지), 수신은 카톡-style (그리드 1/2/3/4 + +N). |

---

## Lessons Learned

### 잘 작동한 것
- **self-contained spec** — 외부 레퍼런스를 본문에 풀어쓴 덕에 spec 단독으로 의사결정 가능. 나중에 합류한 사람도 한 문서로 시작 가능.
- **번호 폐기 → 슬러그+태그** — 처음에 `scenario-01` 같은 번호로 시작했다가, "병렬적으로 만들 수 있게 다른 시스템" 요청을 받고 전환. 결과적으로 wireframe 추가가 훨씬 자유로워짐. 이 sprint 백로그의 모든 Feature 는 다 병렬 진행 가능.
- **Slack composer 차용 + 도메인 특화** — 표준에서 출발하되 (멘션 제외, 수식 추가) 식으로 명확히 차별점을 정한 것이 좋았음.
- **카톡 그리드 차용** — 받는 쪽 UX 는 한국 사용자에게 익숙한 카톡 패턴이 압도적으로 자연스러움.

### 어려웠던 것 / 다음에 주의
- **추측이 끼는 순간 수정 비용 두 배** — wireframe 만 손대고 spec 못 챙긴 적이 있어 D-01 을 sprint rule 로 명문화.
- **모호한 요구사항을 텍스트로 물어보면 답을 못 받음** — 옵션을 그림으로 만든 순간 사용자가 즉시 결정. D-02 의 직접적 동기.
- **wireframe 9 화면 = 한계** — 한 시나리오를 9 화면으로 끊는 게 적당. 그 이상이면 Feature 를 쪼개야 함.

### Sprint 출범 시 정착시킨 것
- D-01 (spec+wireframe 동기) / D-02 (시각적 질문) / D-03 (Desktop+Tablet 1차) / D-04 (슬러그+태그) / D-05 (codex 활용 + 페르소나 전달)
- 페르소나 두 명: `#compass` (기획자) + `#lume` (UI/UX 씹고수)
