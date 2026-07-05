# oh-my-workbench 획기적 개선 — Fable 실행용 프롬프트 세트

## Context (왜 이 작업을 하는가)

`oh-my-workbench`는 Tauri 2.x(Rust) + React 19 + TypeScript + Tailwind 4로 만든 Windows 전용 개인 런처다. 현재 M2(MVP) 완료 상태로 일상 사용은 가능하지만, 다음 한계가 명확하다:

- **비주얼**: 정적인 스냅 기반 레이아웃, 모션/트랜지션 거의 없음, 다크모드 색상 미세 튜닝 필요, 아이콘 렌더링 단조로움
- **접근성**: `focus-visible` 부재, ARIA 누락, 드래그앤드롭 마우스 전용(KeyboardSensor 미구성), F2/Delete/화살표 내비 미구현
- **미완성 기능**: 멀티페이지 UI 미구현(스키마만 존재), 실행 이력 기반 정렬(FR-5) 미구현, 파비콘 디스크 캐시 없음
- **성능/안정성**: 대량 아이템 렌더링 미검증, 아이콘 lazy-load 없음, N세대 백업 없음, 파일 로깅 없음
- **보안**: URL/인자 로그 redaction 미구현(TODO)

**목표**: 이 프로젝트를 **Fable 모델**을 활용해 UI·기능·접근성·성능·보안 전 영역에서 **과감하게(radical redesign)** 끌어올린다. 현재 미학을 재해석해 비주얼·모션·인터랙션을 확 바꾸는 것을 허용한다.

**결과물 형태**: 아래는 Fable 세션에 **순차적으로 복사-투입**하는 단계별 프롬프트 세트다. 각 Phase는 독립적으로 실행·검증 가능하며, 앞 Phase 완료 후 다음 Phase로 진행한다. Phase 0(공통 컨텍스트)은 매 세션 시작 시 함께 붙여넣는다.

**진행 원칙 (사용자 규칙 준수)**:
- 각 Phase는 별도 브랜치(`feature/<phase명>`)에서 진행, 커밋은 작은 단위·한글 메시지
- 파일 수정 전 변경 계획을 먼저 수립, 한 번에 과도하게 많은 파일 수정 금지
- 각 Phase 완료 후 문서(`CLAUDE.md`, `docs/`) 최신화
- IPC 타입 변경 시 `src/ipc/types.ts` ↔ Rust `serde` 구조 **양쪽 동시 수정** 필수

---

## Phase 0 — 공통 컨텍스트 (매 세션 서두에 붙여넣기)

```
너는 Fable 모델로 구동되는 Claude Code다. oh-my-workbench(C:\workspace\oh-my-workbench)를 개선한다.

[프로젝트 개요]
- Windows 전용 개인 런처. Tauri 2.x(Rust 백엔드) + React 19 + TypeScript + Tailwind CSS 4.
- 웹 URL과 로컬 프로그램을 카테고리별 타일로 모아 클릭 한 번에 실행.
- 계층 구조: Page → Section → Category → Item. 섹션/카테고리는 픽셀 좌표(gridX/gridY) 자유 배치, 카테고리 안의 아이템은 dnd-kit Sortable 그리드.

[핵심 파일 지도]
- 상태: src/state/configStore.ts(Zustand + zundo undo/redo, 200ms 디바운스 저장), editModeStore.ts, selectionStore.ts, toastStore.ts
- 레이아웃/컴포넌트: src/App.tsx(루트·충돌감지·단축키), SectionCard.tsx, CategoryCard.tsx, SortableItem.tsx, ItemIcon.tsx, AddItemDialog.tsx, SearchResults.tsx, ContextMenu.tsx, Toaster.tsx
- 디자인 토큰: src/lib/tokens.ts(BASE=8, TILE_W=80, TILE_H=96, ICON=48, SNAP=8 등), src/index.css(@theme, 커스텀 유틸), src/hooks/useTheme.ts
- 레이아웃 알고리즘: src/lib/iosPush.ts(push-aside), src/lib/snap.ts(엣지 스냅)
- IPC: src/ipc/commands.ts(타입 래퍼), src/ipc/types.ts(Rust serde와 수동 동기화)
- 백엔드: src-tauri/src/commands/*(thin), src-tauri/src/domain/*(config_store, launcher, icon_extractor, snapshot, path_validator, scheme_whitelist)

[불변 규칙]
- 커밋 메시지·코드 주석·문서는 한국어. 변수/함수명은 영어.
- 작은 단위 커밋, 브랜치는 feature/<이름>. 파일 수정 전 계획을 먼저 설명.
- config 스키마 변경 시 src/ipc/types.ts와 src-tauri config_store.rs를 반드시 함께 수정하고 migrate() 마이그레이션을 추가한다($schema 버전 증가).
- 모든 상태 변경은 Zustand action 경유(직접 mutate 금지). 새 mutation은 자동으로 undo/redo에 편입됨.
- 보안 경계 유지: 렌더러는 파일시스템/프로세스 직접 접근 불가, 반드시 Rust 커맨드 경유. URL 스킴·앱 확장자 화이트리스트 우회 금지.
- 검증: `npm run build`(tsc+vite)로 타입 통과 확인. 시각/동작은 `npm run tauri dev`로 실제 실행 확인(타입 통과 ≠ 동작 정상).

작업 시작 전, 이번 Phase에서 손댈 파일과 접근 방식을 먼저 요약해서 보고하라.
```

---

## Phase 1 — 비주얼 & 모션 과감한 리디자인

```
[Phase 1: 비주얼 & 모션 리디자인]  브랜치: feature/visual-redesign

목표: 정적이고 단조로운 현재 UI를 살아있는, 세련된 데스크톱 런처로 재해석한다.
"조용한 기본 상태" 원칙(장식 최소·아이콘+레이블 중심)은 유지하되, 마이크로 인터랙션과 시각적 깊이를 대폭 강화한다.

1) 디자인 시스템 토큰 정비 (src/lib/tokens.ts, src/index.css)
   - 모션 토큰 신설: duration(fast=120ms, base=200ms, slow=320ms), easing(standard=cubic-bezier(0.2,0,0,1), spring 계열). 하드코딩된 "left 0.12s ease" 류를 토큰 참조로 교체.
   - elevation(그림자) 스케일 토큰화: 다크모드에서 shadow-black/20 등 과밝은 그림자를 명도 조정(예: shadow-neutral-900/40). 라이트/다크 각각의 elevation 세트 정의.
   - 색상: 강조색 5종(amber/blue/emerald/rose/violet)을 CSS 변수 기반 팔레트로 정리하고, 다크모드 배경 명도 상향(bg-black/40 → 계층 있는 bg-neutral-950 계열 + backdrop-blur 재조정).

2) 타일/카드 리디자인 (SortableItem.tsx, ItemIcon.tsx, CategoryCard.tsx, SectionCard.tsx)
   - 아이템 타일: 호버 시 lift + 그림자 심화 + 아이콘 미세 스케일(spring). 클릭 시 press 피드백. iconStyle 반영을 정교화(현재 dark:brightness-0 dark:invert 일괄 반전을 slug별 색상 존중으로 개선).
   - 카테고리/섹션 카드: 글래스모피즘(backdrop-blur) 깊이 재설계, accentColor가 카드 테두리/헤더에 은은하게 반영되도록.
   - 아이콘 폴백 시각 개선: 파비콘/추출 실패 시 레이블 이니셜 + 색상 자동 생성 아바타.

3) 모션 & 마이크로 인터랙션
   - 드롭 확정 후 새 위치로 스프링 정착 애니메이션(현 0.12s 스냅을 부드럽게).
   - cross-section 드래그 시 소스 카테고리 약화(opacity/desaturate) 표시로 시선 유도.
   - 모달(AddItemDialog 등) 등장/퇴장 트랜지션(scale+fade), 토스트 슬라이드-인.
   - prefers-reduced-motion 존중: 해당 사용자는 모션 최소화.

4) 배경 & 분위기
   - 라이트/다크 배경 이미지 위 가독성 보장을 위한 적응형 오버레이(vibrancy) 레이어.

제약:
- tokens.ts는 "단일 진실 원천"이다. 새 픽셀/모션 값은 반드시 여기서 export해 import.
- 레이아웃 계산(colToWidth/widthToCol/catPxHeight, iosPush, snap) 로직은 건드리지 말 것(비주얼만).
- 60fps 유지. 드래그 프리뷰 성능 저하 금지.

검증: npm run build 통과 → npm run tauri dev로 라이트/다크 각각에서 호버·드래그·드롭·모달·토스트 모션 확인. reduced-motion 설정 시 모션 억제 확인.
문서: 변경된 토큰/모션 규칙을 docs/UX.md에 반영.
```

---

## Phase 2 — 접근성 & 키보드 우선

```
[Phase 2: 접근성 & 키보드]  브랜치: feature/a11y-keyboard

목표: UX.md의 "키보드 우선 설계" 원칙을 실제로 완성하고 WCAG AA 수준 접근성을 확보한다.

1) 포커스 & ARIA
   - 전역 focus-visible 링 스타일 도입(outline 제거된 버튼 전수 점검). 키보드 포커스 시에만 노출.
   - 아이콘 전용 버튼·드래그 핸들에 aria-label 부여. 모달에 role="dialog"/aria-modal/포커스 트랩. 토스트에 role="status"/aria-live.
   - 색상 대비 WCAG AA(4.5:1) 재검토, 특히 placeholder(text-neutral-400 등) 상향.

2) 키보드 내비게이션 (UX.md §9 미구현 항목 완성)
   - ↑↓←→: 타일 그리드 포커스 이동(카테고리 내), Tab: 섹션/카테고리 레벨 이동.
   - F2: 선택 아이템 인라인 이름 편집(InlineRename 재사용).
   - Delete: 선택 아이템 삭제(다중 선택 포함, 확인 흐름 연동).
   - Enter/Space: 포커스된 아이템 실행.
   - 기존 단축키(Ctrl+K/E/Z/Y, Esc, Ctrl+V)와 충돌 없이 통합. KeyboardHelpDialog(도움말)에 신규 단축키 반영.

3) 드래그앤드롭 키보드 지원
   - dnd-kit KeyboardSensor 추가(현재 PointerSensor만). 아이템 이동을 키보드로 수행 가능하게.

제약:
- 기존 마우스/포인터 인터랙션 회귀 금지. selectionStore의 "같은 카테고리만 다중선택" 규칙 유지.
- 입력 필드 내(input/textarea)에서는 전역 단축키가 가로채지 않도록 가드 유지.

검증: 마우스 없이 키보드만으로 아이템 추가/이동/이름변경/삭제/실행 전 과정 수행. 스크린리더(Narrator)로 주요 컨트롤 라벨 낭독 확인. 대비는 브라우저 devtools 접근성 검사로 확인.
문서: docs/UX.md §9 단축키 맵의 미구현(❌) 항목을 구현(✅)으로 갱신.
```

---

## Phase 3 — 신규 / 미완성 기능

```
[Phase 3: 신규·미완성 기능]  브랜치: feature/core-features

목표: 스키마만 있고 UI가 없거나, 로드맵에 있으나 미구현인 핵심 기능을 채운다. 하위 기능별로 작은 커밋으로 나눈다.

1) 멀티페이지 UI (스키마 pages[]는 이미 존재, 현재 pages[0]만 렌더)
   - 상단(또는 사이드)에 페이지 탭 UI 추가: 탭 전환, 추가/이름변경/삭제/재정렬.
   - configStore에 addPage/removePage/renamePage/reorderPage/setActivePage 액션(undo/redo 편입).
   - 활성 페이지 인덱스는 세션 상태(sessionStorage)로 유지. 검색(Ctrl+K)은 전 페이지 대상 + 결과에 페이지 breadcrumb 표시.

2) 실행 이력 기반 정렬 (FR-5)
   - 이미 기록 중인 useCount/lastUsedAt을 활용. 카테고리별 정렬 옵션: 수동(기본)/자주 사용/최근 사용.
   - "자주 사용" 섹션(선택): 전 페이지에서 상위 N개 아이템을 모아 보여주는 뷰 옵션.

3) 파비콘 디스크 캐시 (현재 메모리 캐시만 → 재시작 시 재fetch)
   - 백엔드에 favicon 디스크 캐시 도입(%APPDATA%\oh-my-workbench\icons\ 또는 favicon-cache\, 로컬 앱 아이콘의 fnv1a 해시 방식 참조). icon_fetch_favicon가 캐시 우선 조회.
   - 프론트 faviconCache와 정합. 만료/무효화 정책 간단히(예: 30일).

4) (여력 시) UWP 앱 지원 or 브라우저 프로필 중 택1
   - UWP: AUMID 열거 + 실행. 또는 browserProfile 필드 실제 사용(launcher가 프로필 인자 전달).

제약:
- config 스키마 확장은 반드시 types.ts + config_store.rs 동시 수정 + migrate() 추가($schema 증가). 기존 config.json 하위호환 보장(#[serde(default)]).
- 새 Tauri 커맨드는 domain(순수 로직) → commands(thin) → lib.rs invoke_handler 등록 → src/ipc/commands.ts 래퍼 순서 준수.

검증: 페이지 추가/전환/삭제 후 재시작 시 유지 확인. 정렬 옵션 전환 즉시 반영. 파비콘은 오프라인/재시작 후에도 캐시에서 로드되는지 확인. 기존 config.json 로드 시 마이그레이션 무손실 확인.
문서: CLAUDE.md "Known Limitations", docs/PRD.md(FR-5/FR-10), docs/ARCHITECTURE.md 로드맵 상태 갱신.
```

---

## Phase 4 — 성능 & 안정성

```
[Phase 4: 성능 & 안정성]  브랜치: feature/perf-stability

목표: 300+ 아이템에서도 체감 지연 없는(KPI) 성능과 데이터 안전성을 확보한다.

1) 대량 렌더링 최적화
   - 300~1000개 아이템 시나리오로 프로파일. 불필요 리렌더 제거(memo/셀렉터 분리), pageLayout useMemo 의존성 점검.
   - 아이콘 lazy-load: 뷰포트 밖 아이콘은 IntersectionObserver로 지연 로드(ItemIcon).

2) N세대 백업 회전 (ARCHITECTURE §14)
   - 현재 일별 스냅샷(7일)에 더해 config.json.bak.1~.5 세대 회전을 config_store 저장 경로에 추가. 원자적 쓰기(atomicwrites) 흐름 유지.

3) 파일 기반 로깅
   - log crate만 초기화된 상태 → 롤링 파일 로깅 도입(%APPDATA% 하위). 콘솔+파일 동시.

제약:
- 저장 경로/원자성(tmp→rename) 로직 회귀 금지. 스냅샷 프루닝(7일) 동작 유지.
- 성능 최적화가 드래그 60fps·config_load<50ms 예산을 깨지 않도록.

검증: 대량 아이템 seed config로 스크롤·드래그 60fps 확인. 저장 후 .bak 세대 파일 생성 확인. 로그 파일에 기록되는지 확인.
문서: CLAUDE.md 저장/백업/로깅 섹션 갱신.
```

---

## Phase 5 — 보안 강화

```
[Phase 5: 보안 강화]  브랜치: feature/security-hardening

목표: 기존 보안 경계를 유지·강화하고, 미구현 TODO(로그 redaction)를 해소한다.

1) 로그 redaction (문서상 미구현 TODO)
   - URL query string, 앱 실행 인자(arguments), 파일 경로 등 민감 데이터가 로그에 평문 노출되지 않도록 마스킹 유틸을 domain에 추가하고 launcher/icon 경로 로그에 적용.

2) 화이트리스트 경계 재검증
   - path_validator(DENIED_EXTENSIONS 절대 블랙리스트 + 사용자 화이트리스트)와 scheme_whitelist(http/https/file/ms-*)가 launch_app/launch_url의 모든 경로에서 우회 없이 강제되는지 재점검. 심볼릭 링크/UNC/상대경로 우회 여지 점검.
   - 확장자 추가 UI(validate_extension_addable)가 블랙리스트를 항상 거부하는지 재확인.

3) CSP 재점검
   - tauri.conf.json CSP가 여전히 최소 권한인지(외부 img-src는 Simple Icons CDN만). 새로 추가된 기능이 CSP를 넓혔다면 원복.

제약:
- 사용자 편집 가능한 화이트리스트는 유지하되 DENIED 블랙리스트는 사용자 설정과 무관하게 항상 거부(불변).
- 기능 회귀 없이 방어만 강화.

검증: 차단 대상(javascript: URL, .scr/.hta 등) 실행 시도가 거부되는지, 로그에 민감정보가 마스킹되는지 확인. security-review 스킬로 변경 diff 점검 권장.
문서: CLAUDE.md Security Model, docs/ARCHITECTURE.md 보안 섹션 갱신.
```

---

## 실행 순서 & 검증 요약

1. **Phase 1 → 2 → 3 → 4 → 5** 순서 권장(비주얼로 체감 효과 먼저, 기능·성능·보안으로 마감).
2. 각 Phase: 별도 브랜치 → 계획 보고 → 작은 커밋 → `npm run build`(타입) → `npm run tauri dev`(실동작) → 문서 갱신 → PR/머지.
3. Phase 간 독립적이므로 필요 시 우선순위 재배치 가능. 단 Phase 3의 스키마 변경은 마이그레이션 무손실을 최우선으로 검증.

## 손댈 대표 파일

- 비주얼/모션: `src/lib/tokens.ts`, `src/index.css`, `src/components/*`(SortableItem/CategoryCard/SectionCard/ItemIcon), `src/hooks/useTheme.ts`
- 접근성/키보드: `src/App.tsx`(단축키·센서), `src/components/*`(ARIA/포커스), `KeyboardHelpDialog.tsx`
- 기능: `src/state/configStore.ts`, `src/ipc/{commands,types}.ts`, `src-tauri/src/{commands,domain}/*`, `App.tsx`(페이지 탭)
- 성능/안정성/보안: `src-tauri/src/domain/{config_store,snapshot,path_validator,scheme_whitelist,logging}.rs`, `src/components/ItemIcon.tsx`, `src-tauri/tauri.conf.json`
