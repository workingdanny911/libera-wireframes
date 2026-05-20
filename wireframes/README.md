# Wireframes — Index

채팅 UI 와이어프레임 모음. 각 wireframe은 **하나의 주제(topic)** 를 독립적으로 다루며, 서로 의존하지 않는다. 새 wireframe 추가 시 번호 충돌·재정렬 없이 그냥 슬러그 하나만 정해 추가하면 된다.

## 파일 시스템 규칙

| 규칙 | 내용 |
|---|---|
| **파일명** | `{topic-slug}.html` (kebab-case, **번호 없음**) |
| **ID** | 파일명 슬러그 그대로 사용 (`onboarding`, `composer-rich-input`, `notices`, …) |
| **단위** | 1 파일 = 1 주제. 보통 6~10개 화면을 한 페이지에 세로로 배치 |
| **번호 매기기 금지** | wireframe 간 순서는 의미가 없다. Index의 **태그**로만 분류 |
| **충돌 처리** | 두 사람이 같은 슬러그를 잡지 않게만 보장 (Index의 슬러그가 곧 락(lock)) |

> 단, **한 wireframe 안의 화면 번호** (예: `01`, `02`, … `09`) 는 시각적 순서 가이드로 그대로 유지한다 — 그 wireframe 내부 흐름은 의미가 있기 때문.

## 폴더 구조

```
wireframes/
├── index.html                       ← 브라우저용 단일 인덱스
├── README.md                        ← 문서형 인덱스
├── desktop-tablet/                  ← 1차 산출물
│   ├── onboarding.html
│   ├── composer-rich-input.html
│   ├── notices.html
│   ├── thread-detail.html
│   ├── assignment.html
│   ├── video-lesson-booking.html
│   └── message-bookmark.html
└── _archived/
    └── mobile/
        └── onboarding.html
```

## 인덱스 (desktop-tablet · 1차)

| ID | 주제 | 태그 | 화면 | 관련 spec |
|---|---|---|---|---|
| [`onboarding`](./desktop-tablet/onboarding.html) | 학생 배정 → 첫 인삿말 → 확인 reaction → hover `💬` → 우측 thread 패널 | `#flow` `#empty-state` `#thread` `#reply` `#ack-reaction` `#slack-model` | 9 | §3.5 쓰레드 · §6 시나리오 |
| [`composer-rich-input`](./desktop-tablet/composer-rich-input.html) | 정말정말 간편한 수식 입력 + 사진·파일 첨부 (Slack 작성 + 인라인 첨부 wrap) | `#feature` `#composer` `#math` `#attachment` `#drag-drop` `#slack-model` | 9 | §3.2 입력/작성 |
| [`notices`](./desktop-tablet/notices.html) | 공지 — 메시지 공지화 → 다건 관리 → 댓글 → 만료 | `#feature` `#notices` `#flow` `#student-side` | 9 | §3.6 공지 |
| [`thread-detail`](./desktop-tablet/thread-detail.html) | 쓰레드 디테일 — Slack 모델 (메시지 = 쓰레드 + 답글 누적, 우측 사이드 패널 380px) + 공지 댓글 패널 변형 | `#feature` `#thread` `#right-panel` `#slack-model` | 9 | §3.5 쓰레드 · §3.6.7 공지 댓글 |
| [`assignment`](./desktop-tablet/assignment.html) | 수행평가 — 메타 모달(과목·마감일) → composer 상단 메타 strip → 본문/첨부 전송 · BlockKit 카드 · lifecycle 4 상태 · 우측 thread 패널 | `#feature` `#assignment` `#blockkit` `#lifecycle` `#right-panel` `#main-area-tab` `#slack-model` | 10 | §3.13 수행평가 · §3.5.2 우측 사이드 패널 (공유 컴포넌트) |
| [`video-lesson-booking`](./desktop-tablet/video-lesson-booking.html) | 화상수업 — 메타 모달(시간·주제) → composer 상단 메타 strip → 본문 전송 → 조율중/예약 카드 · 임박 · 진행 · 종료 · 디테일 ① 우측 패널 + ② 메인 영역 상단 탭 풀 페이지 | `#feature` `#lesson` `#blockkit` `#lifecycle` `#right-panel` `#main-area-tab` `#slack-model` | 9 | §3.8 화상수업 · §6 `video-lesson-booking` · §7 row 13~16 |
| [`message-bookmark`](./desktop-tablet/message-bookmark.html) | 메시지 북마크 — hover `🔖` → 선택 모드 (좌측 체크박스 + 기준 메시지 잠금 + composer 자리 컨트롤바) → 제목 prompt → `메시지 북마크` 탭 일람 + 우측 380px 디테일 패널 (묶인 메시지 `💬` → 쓰레드뷰 swap). 선택 모드 = 재사용 컴포넌트 (크레딧 청구 공유) | `#feature` `#bookmark` `#selection-mode` `#right-panel` `#main-area-tab` `#slack-model` | 8 | §3.4 메시지 북마크 · §3.5.2 우측 패널 (공유) |

## 태그 사전

| 태그 | 의미 |
|---|---|
| `#flow` | 여러 화면에 걸친 사용자 여정 (Journey) |
| `#feature` | 특정 기능을 깊이 다룸 |
| `#composer` | 입력창 관련 (포맷팅, 액션 패널, 첨부 등) |
| `#math` | 수식 입력/렌더링 |
| `#attachment` | 사진·파일 첨부 |
| `#drag-drop` | 드래그 앤 드롭 |
| `#thread` | Slack thread 시스템 (메시지 hover `💬` 또는 `💬 N개 댓글` 요약 row → 우측 패널) |
| `#notices` | 공지 시스템 |
| `#reply` | 답장 = 쓰레드 진입 |
| `#empty-state` | 빈 상태 화면 |
| `#ack-reaction` | 자동 읽음·전송 표시 대신 명시적 `✓` 확인 reaction |
| `#student-side` | 학생측 화면 비중이 큼 |
| `#right-panel` | 우측 사이드 패널 (디테일 컴포넌트) 시연 |
| `#slack-model` | Slack 1:1 매핑 패턴 채택 (검증된 mental model) |
| `#assignment` | 수행평가 도메인 (메타 모달 / composer strip / BlockKit 카드 / 우측 thread 패널) |
| `#blockkit` | Slack BlockKit 메시지 패턴 — 외곽선 박스 없이 블록 구성 (header / divider / section / context) |
| `#lifecycle` | 상태 전이 (등록 / 임박 / 마감 / 종료) 시각 시그널 시연 |
| `#lesson` | 화상수업 도메인 (조율중 / 예약 / 임박 / 진행 / 종료 + 외부 미팅 링크) |
| `#bookmark` | 메시지 북마크 (hover `🔖` → 다중 선택 → 제목 묶음 → `메시지 북마크` 탭 일람) |
| `#selection-mode` | 메시지 다중 선택 모드 (좌측 체크박스 + composer 자리 컨트롤바). 재사용 컴포넌트 — 크레딧 청구가 공유 |
| `#main-area-tab` | 메인 영역 상단 탭 (도메인 객체 일람, §3.15 — 메시지 / 화상수업 / 자료실 / 수행평가 / 메시지 북마크 / 크레딧 사용내역 / 서면수업) |

> 태그는 자유롭게 추가 가능. 새 태그가 두 군데 이상에서 쓰이기 시작하면 본 사전에 등재한다.

## 보는 법

- 브라우저용 단일 진입점: [`index.html`](./index.html)
- 각 HTML 파일은 단일 페이지 정적 산출물 — **브라우저에서 더블클릭하면 그대로 열린다.**
- 모든 화면이 한 페이지에 세로로 쌓여있어 스크롤하며 비교 가능.

## 새 wireframe 추가 가이드

1. **슬러그 선정** — 명사형 짧은 kebab-case. 충돌하지 않게 본 Index를 먼저 확인.
   - 좋은 예: `video-lesson`, `material-request`, `calendar-view`, `search`
   - 피할 것: `feature-1`, `scenario-2`, `new-stuff`
2. **파일 생성** — `desktop-tablet/{slug}.html` 로 작성
3. **디자인 시스템 재사용** — `<head>` 에 `<link rel="stylesheet" href="../design-system/index.css" />` 한 줄 추가 + `<body class="ds-root">`. 파일-고유 컴포넌트만 인라인 `<style>` 에 추가하되 반드시 `var(--*)` 토큰만 사용 (#hex/px 하드코딩 금지)
4. **페이지 헤더 메타** — 파일 상단에 다음을 명시:
   - 페이지 제목: `채팅 UI 와이어프레임 — {주제}`
   - 메타 배지: `DESKTOP + TABLET · {태그 1~2개}`
   - 한 줄 부제: 다루는 화면의 짧은 요약
5. **Index 갱신** — 본 파일의 인덱스 테이블에 한 줄 추가
6. **번호 매기지 않는다.** 슬러그가 식별자, 태그가 분류 기준.

## 타겟 플랫폼 정책

- **데스크톱 + 태블릿** = 1차 wireframe 작업 대상. 동일 가로형 레이아웃을 반응형으로 공유한다.
- **모바일** = 2차 트랙. 1차 wireframe 작업 이후 별도로 진행한다.
- 상세 정책은 [`chat-ui-spec.md` §0.1 타겟 플랫폼](../chat-ui-spec.md#01-타겟-플랫폼) 참고.

## Archive

`_archived/mobile/onboarding.html` 는 Slack pivot 이전에 만든 모바일 사이즈(360px) 역사 기록. 현재 source of truth 가 아니며 1차 산출물에는 포함하지 않는다.
