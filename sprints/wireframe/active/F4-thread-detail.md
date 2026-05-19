# F4: thread-detail — Active Context

> **Status**: T4.1 review · T4.2 review (2026-05-19) · T4.3/T4.4 backlog · **Owners**: T4.1 #lume / T4.2 #compass
> **Wireframe slug**: `thread-detail`
> **관련 spec**: §3.5 쓰레드 (전면 재작성 — Slack 모델로 단순화), §3.3 액션 패널 (새 쓰레드 항목 삭제)

---

## Goal

쓰레드 = **Slack 쓰레드 모델 그대로**. 부모 메시지 1개에 답글이 누적되는 단순 구조. 디테일 = 우측 사이드 패널. 묶기/풀어보기/블럭 치환 = 폐기.

---

## Decisions Made (D4.1 ~ D4.8)

### D4.1 — 컨테이너 형태: **우측 사이드 패널** (Slack 표준)

쓰레드 / 공지 / 멘션 / 프로필 등 모든 "임시 디테일" 은 **우측 사이드 패널**에 슬라이드 인.

**채택 과정 기록 (참고)**:
1. 우측 사이드 패널 (Slack 표준) → 1차 제안, "1:1 채널에서 병행 가시가 부채" 우려로 거부됨
2. 모달 / 풀 덮어쓰기 → "한 객체만 vs 빠른 전환" trade-off 로 일장일단
3. 채팅방 상단 탭 + IDE Temporal Tab → 채택했다가 "복잡함" 으로 회귀
4. **우측 사이드 패널 (Slack 표준) — 최종 채택**. 사용자 단순성 우선 + Slack 검증 패턴

**상단 탭 시스템**: 시스템 핀만 (메시지 / 파일 / 공지일람 / 쓰레드일람 / 수업일람 / 수행평가일람). **동적 (개별 객체) 탭 없음**. — Slack channel tab 1:1 매핑.

### D4.2 — 본문 시각: **부모 메시지 그대로** (채팅 말풍선)

옵션 A 채택. 본문 = 부모 메시지 = 일반 채팅 말풍선 (확장된 형태). "본문 카드" 또는 "묶음의 대표" 개념 X.

### D4.3 — 댓글 시각: **채팅 말풍선 (압축형)**

notices.html 의 압축 `cmt` 스타일 재사용. 우측 패널 320 너비에 맞춤. 아바타 + 작성자 + 시각 + 말풍선 + 메타.

### D4.4 — 헤더 메타

```
┌────────────────────────────────────────┐
│ ← 쓰레드            ↗   ⋯   ×          │
│ #메시지가 있는 채널: 민수                │
└────────────────────────────────────────┘
```
- 좌측: "← 쓰레드" 또는 객체 종류 (`💬 쓰레드` / `📌 공지`)
- 우측: ↗ 부모 메시지 점프 · ⋯ 메뉴 · × 닫기
- 서브 라인: 채널/객체 컨텍스트

### D4.5 — ⋯ 메뉴 항목 (쓰레드 기준)

- **알림 받기 / 끄기** (subscribe / unsubscribe)
- **링크 복사**
- **부모 메시지로 이동**
- (공지·수업 등 다른 객체일 때) 객체별 추가 액션 — 공지의 경우 수정·만료·해제 등

폐기 항목 (Slack 모델로 흡수): 풀어보기 토글 / 본문 변경 / 라벨 추가 / 태그 편집.

### D4.6 — 진입점 (모두 우측 패널로 수렴)

| 진입 | 동작 |
|---|---|
| 메시지 hover → "💬 답글" 버튼 | 그 메시지가 부모인 쓰레드 패널 열림 (답글 0건 = 신규 시작) |
| 메시지 footer 의 `💬 N` 클릭 | 같은 쓰레드 패널 열림 |
| F15 일람 항목 클릭 | 해당 객체 디테일 패널 열림 (F15 본질은 차후 결정) |
| 멘션 알림 클릭 | 멘션된 메시지 부모 쓰레드 패널 열림 |
| 공지 막대 클릭 | 공지 디테일 패널 열림 (쓰레드와 같은 detail-panel 컴포넌트) |

### D4.7 — 빈 / 길이 / 로딩 / 에러 상태

- **답글 0** (방금 시작한 쓰레드): "첫 답글을 남겨보세요" + 부모 메시지만 노출
- **부모 메시지 길 때**: 그대로 노출 (스크롤은 패널 전체에서 진행)
- **로딩**: 패널 열림 transition 직후 스켈레톤 1회 (300ms 이내 채워지면 생략)
- **권한 없음 / 삭제됨**: 패널에 빈 상태 메시지 + 닫기

### D4.8 — 공지 상세와 차별화

거의 동일 컴포넌트. **차이는 객체 외피만**:
- 공지 = 만료/권한 제약/펄스 (chat-ui-spec §3.6)
- 쓰레드 = 만료 없음/권한 동등/펄스 없음
- 컴포넌트 시각은 detail-panel 공유 (notices.html 의 detail-panel 그대로 재사용)

---

## Slack 모델로의 cascade — spec 변경 예고 (T4.2 작업 범위)

| spec 섹션 | 변경 |
|---|---|
| §3.3 액션 패널 | "새 쓰레드" 항목 **삭제** (호버 액션으로 이동) |
| §3.4 그룹핑 & 태깅 | 영향 없음 (다수 메시지 묶기는 그룹핑이 담당) |
| §3.5.1 쓰레드 정의 | "한 메시지의 답글이 누적되는 구조" 로 재작성 |
| §3.5.2 묶어보기 모드 | **삭제** |
| §3.5.3 풀어보기 모드 | **삭제** |
| §3.5.4 상세 페이지 | "우측 사이드 패널 — 부모 메시지 + 답글 누적" 로 재작성 |
| §3.5.5 등록 흐름 | "메시지 hover → 💬 답글 → 즉시 쓰레드 시작" 로 재작성 |
| §3.6.8 공지 댓글 | "쓰레드 상세와 동일 컴포넌트" 표현 유지 — 패턴 그대로 |

---

## Impact on Other Features (cross-link)

| Feature | 영향 |
|---|---|
| **F1 archive (onboarding)** | Screen 7~9 (쓰레드 등록 흐름) 재작업 필요 — T4.4 에서 처리. F1 archive 자체는 유지하되 "subsequent revision: F4 T4.4" 노트 추가 |
| **F15 right-panel-tabs** | F15 의 본질 재정의 필요. 현재 가정 ("우측 사이드바 탭 = 일람") 과 Slack 매핑 ("상단 탭 = 일람, 우측 패널 = 임시 디테일") 충돌. F15 design 시 결정 — 1차 추천: 일람 = 상단 탭, 우측 패널 = 프로필/디테일. 결정은 F15 차례. |
| **F2 video-lesson** | F2 모달 디테일은 유지 (수업 = workspace 객체, 큰 캔버스 필요). "객체 성격에 따라 컨테이너 다름" 의 의도된 차이로 spec 명시. F2 design doc 에 cross-link. |
| **notices.html** | 공지 상세 우측 패널 가정 **그대로 유효** (재작업 불필요). 단 T4.4 에서 컴포넌트 정합 점검 |
| **F14 mentions-replies** | 멘션 디테일도 우측 패널 (쓰레드 detail-panel 컴포넌트 공유). F14 design 시 패턴 흡수 |

---

## codex `#lume` 정밀 리뷰 — 적용 결과

codex 가 D4.1 (이전 안: 상단 탭 + Temporal Tab) 5 영역 리뷰. 결정 pivot (Slack 모델로) 후 적용 결과:

| codex 영역 | pivot 후 상태 |
|---|---|
| 영역 1 임시→핀 transition | **무효** (핀 개념 폐기) |
| 영역 2 핀 정렬 정책 | **무효** (핀 개념 폐기) |
| 영역 3 F15 ↔ 상단 탭 역할 혼선 | **부분 유효** — F15 본질 재정의 필요 (위 cross-link 참조). F15 차례에서 처리 |
| 영역 4 학생 onboarding | **약화 유효** — 우측 패널은 카톡 공지 댓글 패턴과 동일, 학생 친숙. 첫 진입 mini tooltip 정도면 충분 |
| 영역 5 모바일 영향 | **유효** — 우측 패널은 모바일에서 bottom sheet 또는 full-screen push 로 자연 전환. 1차 디자인에 명시만, 2차 디테일 |

---

## Assumptions Pending User Confirmation

(없음 — 모든 결정 사용자 명시 컨펌.)

---

## Coordination / Notes

- T4.1 codex 리뷰 (Temporal Tab 가정) 결과 대부분 무효화됐지만, 영역 4·5 의 인사이트는 design doc 에 흡수.
- T4.2 (spec 갱신) scope = §3.3 + §3.5 전면 재작성.
- T4.3 (wireframe) scope = `thread-detail.html` — Desktop+Tablet, 7~9 화면 예상 (간단 패턴).
- T4.4 (review & refactor) scope = onboarding Screen 7~9 재작업 + 우측 패널 컴포넌트 정합 점검 (notices ↔ thread ↔ 향후 멘션).

---

## Done (T4.1)

- ✅ D4.1 ~ D4.8 모두 결정
- ✅ Slack 모델 cascade 영향 분석
- ✅ codex 정밀 리뷰 수신 + pivot 후 적용
- ✅ refs/designs/F4-thread-detail.md 작성 → T4.2/T4.3 source of truth

---

## Done (T4.2) — 2026-05-19 · #compass

**Scope 확장 사유**: 원래 active doc 의 T4.2 scope = "§3.3 + §3.5". 작업 중 spec 내부 일관성 확보를 위해 cascade 받는 다른 섹션도 함께 갱신 — 그러지 않으면 spec 이 자기모순 상태 (§3.5 Slack 모델 vs §6.4 "쓰레드 블럭으로 치환") 가 됨.

**실제 변경**:

| 섹션 | 변경 |
|---|---|
| §2 Glossary | "쓰레드" 재정의 (Slack 모델) · "쓰레드 블럭" / "풀어보기·묶어보기" 삭제 · "답글" / "우측 사이드 패널" 신규 |
| §3.3 액션 패널 | "새 쓰레드" 행 삭제 + 진입점 이동 안내 박스 추가 |
| §3.4.1 그룹핑 정의 | 쓰레드와의 대비 문구 갱신 (직교 관계 명시) |
| §3.5.1 쓰레드 정의 | Slack 1:1 매핑으로 전면 재작성 |
| §3.5.2 (구) 묶어보기 모드 → 채팅 흐름 안 표시 | 부모 메시지 footer 의 `💬 N · 마지막 답글 ○분 전` 라벨로 재작성 |
| §3.5.3 (구) 풀어보기 모드 | **삭제됨** 표시만 남기고 §3.4 그룹핑으로 위임 |
| §3.5.4 (구) 상세 페이지 → 우측 사이드 패널 | D4.1~D4.7 codify (컨테이너 사양 / 패널 구성 / ⋯ 메뉴 / 빈·길이·로딩·에러 상태) |
| §3.5.5 등록 흐름 | hover → `💬 답글` → 즉시 패널 (Slack) 로 재작성. 모달 없음 |
| §3.5.6 진입점 정리 (신규) | D4.6 진입점 5종 표 |
| §3.6.8 공지 댓글 | 비교표 갱신 — "채팅 흐름 안 표시" 행 + 컨테이너 행 + 헤더 아이콘 / ⋯ 메뉴 행 추가 |
| §4 비교 매트릭스 | "쓰레드" 행을 Slack 모델 채택으로 재작성 |
| §6.4 onboarding Step 4 | "쓰레드 등록 모달" → "hover → `💬 답글` → 우측 패널" 로 재작성 |
| §6.5 onboarding Step 5 | "풀어보기 토글" → "답글 누적 + 부모 메시지 점프" 로 재작성 |
| §7 화면 인벤토리 | row 5 (그룹핑 선택 모드) / 6 (hover 액션 그룹) / 7 (우측 패널) / 8 (footer 답글 라벨) 갱신 |
| §8 TODO | 4개 항목 해소 처리 (취소선 + ✅ 안내), 신규 2개 (F15 일람 진입점 / 모바일 패널 전환) 추가 |
| 내부 anchor | §3.5.4 헤딩을 "우측 사이드 패널" 로 단순화 후 모든 cross-link 통일 |

**D-01 self-check**:
- ✅ spec 내부에서 `쓰레드 블럭` / `풀어보기` / `묶어보기` 잔존 = 모두 "폐기됨" 명시 컨텍스트 안 (의도된 잔존)
- ⚠️ **wireframe 동기는 별도 Task**: `thread-detail.html` 은 T4.3 산출, `onboarding.html` Screen 7~9 재작업은 T4.4. T4.2 close 시점에 `onboarding.html` 은 일시적으로 spec §6.4–6.5 와 어긋난 상태 (의도된 — F4 task 분할 설계) — T4.4 closure 까지 잔존
- D-02 (시각 옵션): 모든 변경은 T4.1 design doc 의 사용자 컨펌 결정 codify, 신규 추측 없음

**다음 unblock**:
- T4.3: `thread-detail.html` 작성 (7~8 화면, §3.5.4 패널 사양 + design doc 화면 인벤토리 기반)
- T4.4: onboarding.html Screen 7~9 재작업 (Slack 모델 — spec §6.4–6.5 와 정합)

---

## Done (T4.3) — 2026-05-19 · #lume

**Scope 확장 사유**: 작업 중 사용자가 큰 reframe 을 요청 — "부모 메시지" 메타포 용어 폐기 + 메시지 footer 답글 라벨 폐기 + ⋯ 메뉴의 "부모 메시지로 이동" 폐기 + 헤더 ↗ 액션 폐기. 채팅 메시지가 곧 쓰레드 시작 메시지이고 그 외 별도 시각 인디케이터 없음 (Slack 모델 더 극단 단순화). 이게 spec §3.5 + §3.6.8 + §2 + §7 cascade 가 본 task scope 안에서 함께 갱신되어야 D-01 충족.

**실제 산출**:

| 산출 | 위치 | 비고 |
|---|---|---|
| `wireframes/desktop-tablet/thread-detail.html` | 신규 작성 | **9 화면**. notices.html `detail-panel` 컴포넌트 재사용 + 패널 380px 확장. Screen 01: hover 액션바 / Screen 02: 패널 열림 답글 0건 + 미니 toolbar composer / Screen 03: C 답글 1건 / Screen 04: S 시점 hover 재진입 / Screen 05: S 답글 2건 / Screen 06: ⋯ 메뉴 (링크 복사 1개) / Screen 07: 시작 메시지 rich content (수식·첨부·코드·이미지 — codex #3) / Screen 08: 공지 detail D4.8 시연 (⋯ 메뉴 5 항목 펼침 — codex #5) / Screen 09: composer 4 상태 (disabled · focused · fx active · 첨부 preview — codex #4) |
| `wireframes/README.md` | 인덱스 1행 + 태그 사전 2행 | `#right-panel` `#slack-model` 신규. 9 화면. |
| `chat-ui-spec.md` cascade | §2 용어집 · §3.5 도입+§3.5.1+§3.5.2(폐기)+§3.5.4+§3.5.5+§3.5.6 · §3.6.8 비교표 · §7 인벤토리 #7~#9 | 사용자 reframe codify |

**신규 / 변형 컴포넌트**:
- `.parent-msg` — 클래스명은 그대로 (코드 식별자), 의미는 "쓰레드 시작 메시지". 채팅 말풍선 원형 그대로 패널 안에 렌더.
- `.detail-head` — 흰색/회색 base + `.notice` variant (노란색). head-actions = ⋯ + × (↗ 폐기).
- `.reply-composer` — 미니 toolbar 포함 (B · I · 🔗 · fx · 📎 · 😊) + 입력행.
- `.composer-states` — 4 variants 시연용 (Screen 09).
- `.bbl-parent .math-inline / .math-block / .code-block / .attach-chip / .img-chip` — 시작 메시지 rich content variants.
- 스크롤 구조 — detail-head sticky top + reply-composer sticky bottom + 사이 패널 전체 스크롤 (codex #2).

**폐기**:
- `.thread-reply-footer` 클래스 + 모든 사용처 — 폐기 (사용자 reframe).
- `.msg-row.jump-highlight` + `.jump-banner` + `@keyframes jumpPulse` — ↗ 부모 메시지 점프 액션 폐기로 dead.

**codex `#lume` 정밀 리뷰** (D-05) — 5 개선점 수신, #2/#3/#4/#5 채택. #1 (상태 매트릭스) 은 wireframe 분량 절약상 미채택 (사용자 결정).

**spec cascade — 본 task 적용 (D-01)**:
- §2 용어집: 쓰레드/답글 정의 — "부모 메시지" 메타포 제거.
- §3.5 도입부 + §3.5.1: "쓰레드 시작 메시지" 용어로 통일.
- §3.5.2: **폐기** — 채팅 흐름 안 footer 라벨 제거.
- §3.5.4 헤더 row 1: ↗ 부모 메시지 점프 제거. ⋯ 메뉴 표: 3 항목 → "링크 복사" 1 항목. 빈 상태 표 + 스크롤 구조 명세 추가.
- §3.5.5 등록 흐름: hover → `💬` 만, footer 라벨 갱신 step 삭제.
- §3.5.6 진입점: footer 라벨 진입점 폐기 명시.
- §3.6.8 비교표: 채팅 흐름 안 표시 / 본문+댓글 / 권한 / ⋯ 메뉴 행 정정.
- §7 화면 인벤토리: #7 헤더 변경, #9 폐기 명시.

**spec cascade — 본 task 외 잔존 빚 (후속 task 위임)**:
- §3.8 화상수업 (line 632, 640, 814, 825) — "부모 메시지" / footer / ↗ 표현 잔존. **F2 T2.2 (in_progress, #compass) 책임** — 본 reframe 알림.
- §3.13 수행평가 (line 946, 954, 955) — 동일 잔존. **F13 T13.2 (backlog) 책임**.
- §3.16 설문 (line 1022, 1029, 1046) — 동일 잔존. **F2 T2.2 책임**.
- §6.4 / §6.5 onboarding 시나리오 (line 1131~1154) — "부모 메시지", footer 라벨, ↗ 부모 메시지로 이동 액션 잔존. **F4 T4.4 (Recently Done) 이미 처리됐다고 BACKLOG 가 표시하지만, 본 reframe 으로 또 cascade 가 필요 — 후속 review task 필요** (T4.5 신규 권장).
- onboarding.html line 1113 hover toolbar 정의 `[😀+] [✓] [↳ 답글] [⋯]` — wireframe 의 `[↳] [😊] [💬] [⋯]` 과 어긋남. ↳ 답글 vs 💬 답글 — 액션 아이콘 표준 통일 필요. 후속 review task.

**D-01 self-check**:
- ✅ thread-detail.html ↔ spec §3.5 정합 (시작 메시지·답글·우측 패널 380·⋯ 링크 복사 1개·헤더 ⋯+×·hover 진입점)
- ✅ §3.6.8 비교표 wireframe Screen 08 정합
- ⚠️ §3.8 / §3.13 / §3.16 / §6 / §7 의 hover toolbar 액션 아이콘 표준 — 본 task scope 밖. 후속 cascade 필요 (위 잔존 빚 참조).

**Open Questions / Coordination**:
- T2.2 (#compass, in_progress) 가 §3.8 / §3.16 작성 중 — 본 reframe 결과를 미리 알 수 있게 HANDOFF.md 노트 추가.
- 후속 review task (T4.5) 권장 — onboarding.html + spec §6 + spec hover toolbar 표준 통일.

---

## Post-Approval Cascade (T4.3 review 승인 직후 · 2026-05-19 · #lume + codex)

**사용자 발견**: T4.4 (외부 agent done) 의 onboarding.html cascade 가 본 reframe 으로 outdated — Slack 구조 (footer 라벨 / ↗ / "부모메시지" / ⋯ 메뉴 3개) 미반영.

**작업**: codex `#lume` sub agent dispatch (`subagent_type: codex:codex-rescue` · 핸드오프 7항목) — onboarding.html + 다른 base wireframe 점검 후 cascade 적용.

**codex 결정 & 산출**:
- `onboarding.html` Screen 6~9 패치 — `.replies-link` (CSS + 사용처) / `↗` (헤더 액션) / "부모 메시지" 텍스트 / "부모 메시지로 이동" ⋯ 메뉴 / "알림 받기" 항목 모두 제거. ⋯ 메뉴 = "링크 복사" 1개로 일치.
- **hover toolbar 아이콘 통일** — `↳ 답글` → **`💬 쓰레드`** (codex #lume 판단). 이유: `↳` 는 선형 인용/답장 affordance (§3.1.1 답장 액션 전용), `💬` 는 독립 패널을 여는 쓰레드 진입 (객체 전환) 의 정보 계층과 일치. onboarding Screen 6 의 toolbar = `[😀+] [✓] [💬 쓰레드] [⋯]`.
- `notices.html` / `composer-rich-input.html` — outdated 패턴 없음, 미수정.

**메인 세션 추가 cascade**:
- `chat-ui-spec.md` §2 용어집 line 114: `↳ 답글` → `💬 쓰레드` 정의 갱신 (답장과 분리).
- `chat-ui-spec.md` §3.5 도입 line 346: "hover toolbar (`↳ 답글`)" → "(`💬` 아이콘)".

**잔존 빚 (본 cascade 후 — 후속 task 책임)**:
- `wireframes/desktop-tablet/assignment.html` (line 1699 ↗ / line 1744 "부모 메시지") — **T13.3 (#lume, in_progress)** 가 작업 중. 같은 페르소나가 잡고 있어 자연 cascade 예상.
- `chat-ui-spec.md` §3.8 line 632 / §3.13 line 946 / §3.16 line 1022 의 `↳ 답글` hover toolbar 표현 — **T2.2 (#compass, review) / T13.2 (#compass, review)** 책임. T2.2 와 T13.2 가 모두 review 상태라 reviewer (사용자) 가 머지 전 정리하거나, 후속 review task 로.
