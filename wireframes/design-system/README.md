# Libera Design System

입시 컨설팅 1:1 채팅 UI 디자인 시스템. **와이어프레임이 공유하는 토큰·컴포넌트의 단일 출처(source of truth).**

| 항목 | 결정 |
|---|---|
| 방향 | **Crisp SaaS (P3)** — 좌측 액티비티 레일 + 사이드바 + 채팅 + 우측 쓰레드 패널, 고밀도·정밀(Linear/Stripe 톤) |
| 브랜드 색 | **로열블루 `#2B4ED8`** — 액션·active·강조 전용. 로고 네이비 `#1F2D55`는 보조 chrome |
| 본문 폰트 | **Pretendard** (한글 가독성·처리 유창성 = 신뢰). 숫자는 `tabular-nums` |
| 레이아웃 | rail 54 · sidebar 234 · chat 1fr · panel 356 / topbar 58 |

> 결정 과정의 탐색 시안들은 [`../_explore/`](../_explore/) 에 보존되어 있다 (look & feel A~D, 정제안 E~G·S1~S3, P1~P4, 폰트 비교, 코덱스 독립안).

---

## 파일 구조

```
design-system/
├── tokens.css       ← 토큰 (색·타이포·간격·라운드·그림자·레이아웃). 단일 출처
├── components.css   ← 컴포넌트 (전부 토큰 var 참조)
├── index.css        ← @import 묶음 (와이어프레임은 이 1줄만 link)
├── styleguide.html  ← 살아있는 샘플: 토큰 + 컴포넌트 갤러리 + 풀 화면 조립
└── README.md        ← 본 문서
```

## 와이어프레임에서 쓰기

각 와이어프레임 HTML 의 `<head>` 에 한 줄만 link 한다. (브라우저 더블클릭 시 repo 내 상대경로로 로드됨)

```html
<link rel="stylesheet" href="../design-system/index.css" />
```

본문 컨테이너에 `class="ds-root"` 를 주면 폰트/색/tabular-nums 기본값이 적용된다.

---

## 토큰 (요약)

`#hex` / 임의 `px` 하드코딩 금지 — 반드시 아래 `var(--*)` 사용. 전체 목록은 [`tokens.css`](./tokens.css).

| 그룹 | 토큰 | 용도 |
|---|---|---|
| Brand | `--brand` `--brand-deep` `--brand-soft` `--brand-tint` `--brand-ink` | 로열블루 · hover · tint · 보더 · 위 텍스트 |
| | `--logo-navy` | 로고 네이비 (로그인/마케팅 보조) |
| Surface | `--bg` `--panel` `--side` `--rail` `--hover` | 캔버스 · 패널 · 사이드 · 다크 레일 · hover |
| Ink | `--ink` `--ink-2` `--ink-3` `--ink-4` | 본문 · 보조 · 메타 · placeholder |
| | `--on-dark` `--on-dark-2` | rail/navy 위 텍스트 |
| Line | `--line` `--line-2` | 디바이더 · 보더 |
| Status | `--success` `--warning` `--danger` (+ `*-soft`) | 상태색 base · 약한 tint |
| Status ramp | `--warning-bg/-border/-text` (+ `--warning-accent`) · `--danger-bg/-border/-text` · `--success-bg/-border/-text` · `--info` `--info-bg/-border/-text` | 배너·배지·카드용 3단 (면/보더/텍스트). `info` 신설 |
| Kind | `--kind-thread` `--kind-assignment` `--kind-video` `--kind-material` (+ `*-soft`) | 도메인 객체 시그니처 |
| Type | `--font` · `--fs-10`…`--fs-25` · `--fw-*` · `--lh-*` | Pretendard · 사이즈/굵기/행간 |
| Space | `--sp-1`…`--sp-10` | 4px grid |
| Radius | `--r-xs`…`--r-xl` `--r-pill` | 5·6·7·9·12·999 |
| Shadow | `--shadow-sm` `--shadow-card` `--shadow-pop` `--shadow-frame` `--shadow-brand` | 깊이 |
| Layout | `--rail-w` `--sidebar-w` `--panel-w` `--topbar-h` | 4분할 치수 |

---

## 컴포넌트 인벤토리

[`components.css`](./components.css) · 라이브 데모는 [`styleguide.html`](./styleguide.html).

| 컴포넌트 | class | 비고 |
|---|---|---|
| Frame | `.frame` (`.no-rail` / `.no-panel`) | 4분할 그리드 |
| Activity rail | `.rail` `.logo` `.ic`(`.active`) `.me` | 다크 레일 |
| Sidebar | `.sb` `.sb-top` `.sb-section` `.sb-list` `.row`(`.active`) `.info` `.name` `.preview` | 학생 리스트 |
| Avatar | `.avatar` (`.sm/.md/.lg` · `.a1~a4`/`.consultant` · `.online`) | |
| Chat | `.chat` `.chat-top` `.messages` `.day-sep` | |
| Message | `.msg`(`.me`) `.who`/`.time` `.bubble`(`.hl`) | `.me` = 학생(우측·로열 필) |
| Reactions | `.reactions` `.reaction` | |
| Card | `.card` `.card-head` `.card-body` `.text` `.card-meta` `.card-actions` | BlockKit 도메인 객체 |
| Kind tag | `.kind.thread/.assignment/.video/.material` | |
| Status pill | `.status-pill.progress/.done/.danger` | |
| Badge | `.badge` | unread 등 |
| Button | `.btn.primary/.ghost` (`.sm`) | |
| Tool / kbd | `.tool`(`.icon`) `kbd` | 헤더 액션 |
| Composer | `.composer-wrap` `.composer-bar` `.composer`(`.focused`) `.plus` `.field` `.send` | |
| Thread panel | `.panel` `.panel-top` `.panel-body` `.panel-root` `.reply-count` `.replies` `.panel-composer` | 우측 380 |
| Main tab bar | `.maintab-bar` `.maintab`(`.active`) | 메인 영역 상단 탭 7개 |
| Thread summary | `.thread-summary` `.meta` | 메시지 아래 댓글 요약 row |
| Message action bar | `.msg-action-bar` `.ab`(`.active`/`.bookmark`) `.msg.hover` | hover 시 메시지 위 액션 |
| Notice bar | `.notice-bar` `.pin` `.notice-title` `.notice-meta` `.comment-count` `.pulse` | 공지 배너, 토큰화된 warning 색 |
| Rich content | `.math-inline` `.math-block` `.code-block` `.attach-chip` `.img-chip` | 버블 내 수식·코드·첨부 |
| Dropdown menu | `.menu-pop` `.menu-item`(`.hover`/`.danger`) `.menu-divider` | popover 류 |
| Onboarding | `.onboard-shell` `.onboard-logo` `.onboard-heading` `.onboard-sub` `.onboard-step` | 웰컴/온보딩 화면 |
| Form elements | `.form-group` `.form-label` `.form-input`(`.focused`) `.form-textarea` `.form-hint` `.form-error` | 입력 폼 |
| Selection mode | `.select-bar` `.sel-count` `.sel-actions` `.row.selecting` `.check`(`.checked`) | 체크박스 행 + 컨트롤바 |
| Time slot | `.timeslot-grid` `.timeslot`(`.available`/`.selected`/`.taken`) | 화상수업 예약 |
| Modal | `.modal-overlay` `.modal` `.modal-head` `.modal-body` `.modal-actions` | 오버레이 모달 |
| Empty state | `.empty-state` `.empty-icon` `.empty-title` `.empty-desc` | 빈 상태 플레이스홀더 |

---

## 확장 규칙

1. **새 색·치수가 필요하면 먼저 토큰으로** `tokens.css` 에 추가한 뒤 컴포넌트에서 참조. 컴포넌트에 리터럴 금지.
2. **2개 이상 와이어프레임에서 쓰이면 컴포넌트로 승격** — `components.css` 에 class 추가 + 본 README 인벤토리 갱신 + `styleguide.html` 에 데모 추가.
3. **한 파일에서만 쓰는 도메인 디테일**(특정 모달 등)은 해당 와이어프레임에 인라인 유지. 반복되기 시작하면 승격.
4. **숫자(시간·마감·카운트)** 는 `tabular-nums` 가 적용되는 컨텍스트(`.frame` / `.ds-root`)에서 렌더.
5. 변경 시 `styleguide.html` 을 열어 회귀 확인.

---

## 다음 단계 (제안)

- [ ] 기존 `../desktop-tablet/*.html` 와이어프레임을 본 시스템으로 점진 이행 (복붙 `<style>` → `index.css` link)
- [ ] 다크 모드 토큰 세트 (선택)
- [ ] 모바일(2차 트랙) 레이아웃 토큰
