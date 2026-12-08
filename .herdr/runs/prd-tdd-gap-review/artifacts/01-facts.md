# 01-facts.md — PRD & TDD Gap Review Fact Sheet

- **Task ID**: `prd-tdd-gap-review`
- **Role**: `research`
- **Target Repository**: `YongsDevStudy/agents-usage-mac-wiki` (Local: `/Users/yong/Projects/gdtknight/agents-usage-mac`)
- **Review Target Documents**:
  - `wiki/syntheses/prd-agents-usage-mac.md` (PRD v1.2, Design-Ready Freeze)
  - `wiki/syntheses/tdd-agents-usage-mac.md` (TDD v1.0)
  - `wiki/concepts/adr-core-decisions.md` (ADR-001 ~ ADR-005)
  - Supporting: `wiki/concepts/*.md`, `wiki/sources/*.md`, `raw/*.md`
- **Status**: Complete / Objective Verified Facts Only

---

## 1. Scope & Entrypoints

### 1.1 저장소 분리 및 범위 경계
- **2-저장소 역할 분리** ([`README.md:7-10`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/README.md#L7-L10)):
  - 본 저장소(`agents-usage-mac-wiki`): 기획, 아키텍처(ADR/TDD), 단가 카탈로그 리서치, 스키마 검증 전용.
  - 구현 저장소(`agents-usage-mac`): Swift/macOS 실제 구현체 (기획·설계 프리즈 후 착수 예정).
- **진입 문서 및 핵심 명세**:
  - 제품 기획서: [`wiki/syntheses/prd-agents-usage-mac.md:1-316`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/prd-agents-usage-mac.md#L1-L316) (v1.2)
  - 기술 설계서: [`wiki/syntheses/tdd-agents-usage-mac.md:1-267`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L1-L267) (v1.0)
  - 아키텍처 의사결정: [`wiki/concepts/adr-core-decisions.md:1-88`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/concepts/adr-core-decisions.md#L1-L88) (ADR-001 ~ ADR-005)

### 1.2 모듈 및 코드 진입점 구조
TDD v1.0 기준 SwiftPM 4-모듈 분리 설계 ([`wiki/syntheses/tdd-agents-usage-mac.md:32-59`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L32-L59)):

1. **`AgentsCore`** ([`tdd-agents-usage-mac.md:38-43`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L38-L43)):
   - 순수 비즈니스 로직 및 저장소 (macOS UI 비의존, `swift test` 대상).
   - 진입점: `Models/`, `Storage/` (GRDB DatabasePool WAL, Re-pricing), `Pricing/` (PricingCatalogLoader, CostCalculator, Opt-in Sync), `Analytics/` (EfficiencyScorer, CompactionDetector, AdaptiveBaseline, ROIEngine), `Snapshot/` (WidgetSnapshotPayload, WidgetReloadBudgetGuard).
2. **`AgentsParsers`** ([`tdd-agents-usage-mac.md:44-48`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L44-L48)):
   - CLI 로그 증분/상태 델타 파서 어댑터 (12종 골든 픽스처 검증 대상).
   - 진입 파일: `CLIParserProtocol.swift`, `GeminiCLIParser.swift`, `ClaudeCodeParser.swift`, `CodexCLIParser.swift`.
3. **`AgentsApp`** ([`tdd-agents-usage-mac.md:49-52`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L49-L52)):
   - macOS SwiftUI + FSEvents + SMAppService 메인 실행 타깃 (Non-Sandboxed + Hardened Runtime).
   - 진입 파일: `Services/IngestionCoordinator.swift` (actor), `FSEventsWatcher.swift`, `SleepWakeObserver.swift`, `MenuBar/` (`MenuBarExtra`, PopoverView), `Dashboard/` (`Overview`, `PromptEfficiency`, `Sessions`, `Settings`).
4. **`AgentsWidget`** ([`tdd-agents-usage-mac.md:53-55`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L53-L55)):
   - WidgetKit Extension 타깃 (Sandboxed, App Group 읽기 전용).
   - 진입 파일: `AgentsTimelineProvider.swift`, `Views/` (`SmallWidgetView`, `MediumWidgetView`, `LargeWidgetView`).

---

## 2. Data & Interface Contracts

### 2.1 SQLite 물리 스키마 (GRDB WAL, 9개 테이블)
TDD v1.0 Section 2.1 ([`wiki/syntheses/tdd-agents-usage-mac.md:67-187`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L67-L187)):

- `ingestion_cursors` ([lines 72-82](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L72-L82)): `file_path`(PK), `agent` (`gemini|claude|codex`), `parser_mode` (`byte_offset|snapshot_delta`), `byte_offset`, `last_mtime_ns`, `last_file_size`, `last_turn_count`, `file_hash`, `updated_at`.
- `projects` ([lines 84-92](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L84-L92)): `id`(PK, `<agent>:<canonical_key>`), `agent`, `project_hash` (Gemini SHA-256), `resolved_path`, `display_name`, `alias_source` (`cli_meta|workspace_hash|manual|hash_fallback`), `created_at`.
- `sessions` ([lines 94-105](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L94-L105)): `id`(PK, `<agent>:<uuid>`), `agent`, `project_id`(FK projects), `source_file`, `auth_mode` (`subscription|api_key|unknown`), `auth_source` (`cli_config|default_mode|manual`), `kind` (`main|subagent`), `started_at`, `last_activity_at`, `is_archived`.
- `user_turns` ([lines 107-120](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L107-L120)): `id`(PK), `session_id`(FK sessions CASCADE), `turn_index`, `started_at`, `model_primary`, `prompt_byte_len` (원문 0바이트 저장 원칙), `compaction_detected`, `uncompacted_streak`, `context_bloat_ratio`, `cache_hit_rate`, `efficiency_score` (Cold-Start 시 NULL), `confidence_flag` (`exact|low_confidence`).
- `api_requests` ([lines 122-140](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L122-L140)): `id`(PK, `<agent>:<dedup_id>`), `session_id`(FK), `user_turn_id`(FK user_turns CASCADE), `turn_class` (`user_prompt|agent_loop|system_overhead`), `model`, `input_tokens`, `output_tokens`, `cache_write_tokens`, `cache_read_tokens`, `thinking_tokens`, `tool_tokens`, `context_window_cap`, `estimated_cost_usd`, `pricing_version`, `is_unlisted_model`, `confidence_flag`, `timestamp`.
- `daily_rollups` ([lines 142-158](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L142-L158)): `(bucket_date, timezone_mode, agent, project_id, auth_mode, model)`(PK), `timezone_mode` (`vendor_pt|local`), `api_request_count`, `user_turn_count`, `input_tokens`, `output_tokens`, `cache_write_tokens`, `cache_read_tokens`, `thinking_tokens`, `estimated_cost_usd`.
- `rate_limit_events` ([lines 160-168](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L160-L168)): `id`(PK), `agent`, `source` (`codex_log|statusline_v2|http_429|manual`), `window_kind` (`five_hour|seven_day|daily`), `remaining_pct`, `reset_at`, `observed_at`.
- `ingest_errors` ([lines 170-176](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L170-L176)): `file_path`(PK), `agent`, `error_message`, `is_ignored`, `last_failed_at`.
- `app_metadata` ([lines 178-181](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L178-L181)): `key`(PK), `value`.

### 2.2 CLI 파서 계약 (`CLIParserProtocol`)
- **공통 프로토콜** ([`tdd-agents-usage-mac.md:200-205`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L200-L205)):
  ```swift
  public protocol CLIParserProtocol: Sendable {
      var agent: AgentKind { get }
      var parserMode: ParserMode { get } // .byteOffset or .snapshotDelta
      func parseIncremental(fileURL: URL, cursor: IngestionCursor?) throws -> ParsedLogDelta
  }
  ```
- **온디맨드 미리보기 계약 (`OnDemandPromptReader`)** ([`tdd-agents-usage-mac.md:207-208`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L207-L208)):
  DB 저장 없이 UI 요청 시 원본 파일에서 스트리밍으로 첫 80자(`String(prefix(80))`)만 메모리에 반환하고 즉시 폐기.
- **App Group 위젯 스냅샷 계약 (`widget-snapshot.json`)** ([`tdd-agents-usage-mac.md:235-238`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L235-L238)):
  - 경로: `group.dev.yongsdevstudy.agents-usage-mac` App Group 컨테이너 루트.
  - 필드: `generatedAt`, `primaryAgent`, `agents: [AgentWidgetSummary]`, `activeAlertBadge`, `sevenDayCostsUsd`. 프롬프트/코드 텍스트 필드 완전 제외(0바이트).

---

## 3. Call Flow & Dependencies

### 3.1 런타임 수집 호출 흐름 (Call Chain)
```
[파일 시스템 변경: ~/.gemini, ~/.claude, ~/.codex]
       │
       ▼
[CoreServices FSEvents]
       │
       ▼
[FSEventsWatcher (AgentsApp)]
       │ (1.5초 파일 단위 디바운스 — *KPI 충돌 지점*)
       ▼
[actor IngestionCoordinator (AgentsApp)]
       │
       ▼
[CLIParserProtocol / Parser Adapters (AgentsParsers)]
  - GeminiCLIParser / ClaudeCodeParser / CodexCLIParser
       │
       ▼ (ParsedLogDelta)
[GRDB DatabasePool (AgentsCore/Storage)]
  - user_turns & api_requests INSERT/UPSERT
  - daily_rollups 원자적 증분 갱신
  - Re-pricing 엔진 트리거 (단가 변경 시)
       │
       ├────────────────────────────────────────┐
       ▼                                        ▼
[SwiftUI Main Thread / ViewModels]     [WidgetReloadBudgetGuard]
  - MenuBarExtra & PopoverView           - 15분 쿨다운 & 48회/일 캡 점검
  - DashboardWindow (4 Tabs)                    │
                                                ▼
                                       [widget-snapshot.json 쓰기]
                                                │
                                                ▼
                                       [AgentsTimelineProvider (AgentsWidget)]
                                         - WidgetKit Views 렌더링
```

### 3.2 크로스 모듈 결합도 (Coupling Invariants)
- `AgentsCore`: OS UI 프레임워크(SwiftUI, AppKit)에 비의존하며 순수 Swift 표준 라이브러리 및 GRDB.swift만 참조.
- `AgentsParsers`: `AgentsCore/Models`에만 의존하며 UI 및 DB 직접 접근 금지.
- `AgentsApp`: `AgentsCore` 및 `AgentsParsers`를 총괄 조합하는 메인 애플리케이션 계층.
- `AgentsWidget`: `AgentsCore` 또는 SQLite DB 파일에 직접 접근하지 않고, 오직 App Group의 `widget-snapshot.json` 파일만 단방향 읽기 수행 (ADR-001, [`wiki/concepts/adr-core-decisions.md:28-34`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/concepts/adr-core-decisions.md#L28-L34)).

---

## 4. Existing Tests & Tooling

### 4.1 본 저장소의 현재 테스트 & CI 툴링
- **저장소 CI 파이프라인**: [`.github/workflows/wiki-check.yml:1-135`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/.github/workflows/wiki-check.yml#L1-L135)
  - GitHub Actions 기반 Python 3.12 스크립트.
  - 위키 무결성 검증: 필수 파일 존재 여부(`WIKI_SCHEMA.md`, `wiki/index.md`, `wiki/log.md`, `wiki/overview.md`), YAML Frontmatter 필수 키(`id`, `type`, `tags`, `updated`), Excalidraw JSON 유효성, 양방향 위키링크(`[[target]]`) 및 고아 페이지(Orphan page) 탐지.
- **Git 브랜치 보호 정책**: `main` 브랜치 직접 푸시 차단, GitHub Ruleset(`active`), PR 머지 시 `wiki-check` 필수 통과 ([`README.md:25-33`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/README.md#L25-L33)).

### 4.2 TDD에 정의된 구현 저장소 테스트 계획 (12종 골든 픽스처)
[`wiki/syntheses/tdd-agents-usage-mac.md:244-258`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L244-L258):
1. Gemini `.jsonl` `$set` 패치 + 구버전 `.json` 델타 중복 적재 방지 테스트.
2. Gemini SHA-256 `projectHash` + TCC 거부 시 폴백 테스트.
3. Gemini 일일 `API Request` 총합 vs `User Prompt Turn` 분리 및 PT 자정 리셋 경계 테스트.
4. Claude `requestId` 5중 중복 제거 + 플레이스홀더 `low_confidence` 플래그 테스트.
5. Claude `isSidechain` + `tool_result` + `isCompactSummary` 3분류 테스트.
6. Codex `last_token_usage` vs `total_token_usage` 비합산 + `rate_limits` 캡처 테스트.
7. Cold-Start(1~2턴 `Warming Up`), `<4,096` 캐시 예외, Thinking 미지원 가중치 재정규화(`43.75/31.25/25.00`) 테스트.
8. 입력 `40%` 이상 급감 `/compact` 자동 감지(`T=0` 리셋) 테스트.
9. 단가표 `effective_from`(`2026-12-01`) + Re-pricing 배치 재계산 테스트.
10. 프로젝트/세션 Cascade 삭제 및 Factory Reset 무결성 테스트.
11. `WidgetReloadBudgetGuard` 15분 쿨다운 및 48회 캡 테스트.
12. `ccusage` JSON 출력 대비 토큰 합계 1% 이내 교차 검증 테스트.

---

## 5. Constraints & Risks

### 5.1 플랫폼 및 보안 제약
1. **최소 OS 지원 정책**: `macOS 15.0 Sequoia` 최소 지원 (2026말~2027상 기준 Apple 3-OS 보안 지원 정책; [`wiki/syntheses/prd-agents-usage-mac.md:250-252`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/prd-agents-usage-mac.md#L250-L252), [`raw/05-macos-architecture-constraints.md:18-22`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/raw/05-macos-architecture-constraints.md#L18-L22)).
2. **비샌드박스 메인 앱 + 샌드박스 위젯**: 메인 앱은 숨김 CLI 디렉터리 상시 감시를 위해 비샌드박스+Hardened Runtime 유지, 위젯은 macOS 정책상 강제 샌드박스 실행 (ADR-001, [`wiki/concepts/adr-core-decisions.md:28-34`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/concepts/adr-core-decisions.md#L28-L34)).
3. **Zero-Storage On-Demand 프라이버시 원칙**: SQLite DB 및 스냅샷 JSON에 프롬프트·코드 텍스트 0바이트 저장 (ADR-004, [`wiki/concepts/adr-core-decisions.md:59-66`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/concepts/adr-core-decisions.md#L59-L66)).
4. **OAuth / ToS 스크래핑 영구 배제**: 개인 소비자 구독 대상 웹 OAuth 토큰 가로채기 및 비공식 쿼터 API 스크래핑 금지 ([`wiki/sources/oauth-tos-constraints.md:9-13`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/sources/oauth-tos-constraints.md#L9-L13), [`raw/06-oauth-tos-constraints.md:9-13`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/raw/06-oauth-tos-constraints.md#L9-L13)).
5. **GUI 앱 환경변수 상속 불가 (P0-A)**: macOS `launchd` GUI 앱 특성상 셸 환경변수 상속 불가 → 비민감 CLI 설정 메타데이터(`selectedAuthType` 등) 기반 Auth 모드 판별 ([`wiki/sources/oauth-tos-constraints.md:42-46`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/sources/oauth-tos-constraints.md#L42-L46)).

---

## 6. PRD 요구사항 ID별 TDD 대응 설계 추적 표 (Traceability Matrix)

| PRD 요구사항 ID / 영역 | PRD 핵심 내용 | TDD 대응 설계 위치 및 심볼 | 대응 상태 | 비고 / 갭 요약 |
| :--- | :--- | :--- | :---: | :--- |
| **FR-01** | 다중 CLI 로컬 로그 이원화 수집·정규화 (JSONL 증분 vs Snapshot Delta) | `tdd:44-48`, `tdd:72-187`, `tdd:200-226` (`CLIParserProtocol`, `IngestionCoordinator`) | **부분 대응** | 최신 Gemini `.jsonl`($set 패치) 반영되었으나 PRD FR-01 본문(Full-JSON)과 사양 불일치 존재 |
| **FR-01 (복구)** | Sleep/Wake Catch-up (`NSWorkspace.didWakeNotification`) | `tdd:50`, `tdd:233-234` (`SleepWakeObserver`, `runCatchUpScan()`) | **대응** | 2초 이내 복구 스캔 설계 반영 |
| **FR-01 (분류)** | 3분류 (`User Prompt Turn`, `Agent Loop Step`, `System Overhead`) | `tdd:126` (`turn_class` CHECK 제약) | **대응** | DDL 및 3사 파서 매핑 규칙 반영 |
| **FR-01 (Auth)** | 비민감 CLI 설정 기반 Auth 모드 (`Subscription` vs `API Key`) | `tdd:99-100` (`auth_mode`, `auth_source`) | **대응** | DDL 및 벤더 파서 반영 |
| **FR-01 (해시 매핑)**| Gemini `<project_hash>` 3단계 역매핑 (TCC 폴백 포함) | `tdd:87-90` (`alias_source`), `tdd:214` | **대응** | DDL 및 파서 알고리즘 명세 |
| **FR-01 (삭제권)**| 프로젝트/세션 삭제, 전체 초기화, JSON/CSV 내보내기 | `tdd:191-194` (`ON DELETE CASCADE`, Factory Reset) | **부분 대응** | DB Cascade 삭제는 명세되었으나 JSON/CSV 내보내기 인터페이스 부재 |
| **FR-02 (메뉴 막대)**| 초컴팩트 모드 + 폭 ~360pt 팝오버 + Adaptive Baseline | `tdd:51` (`MenuBarExtra`, `PopoverView`), `tdd:42` (`AdaptiveBaseline`) | **대응** | 뷰 및 분석 모듈 배치 완료 |
| **FR-02 (배지 우선순위)**| 멀티 세션 우선순위 (30분 내 경고 세션 > 최근 세션) | 언급 없음 (`tdd:51` PopoverView 파일만 기재) | **미대응** | 30분 내 경고 발생 세션 필터링 쿼리/알고리즘 명세 누락 |
| **FR-02 (알림)** | Once-per-window 임계치 알림 (`70%`, `90%`) | 언급 없음 (`tdd:49-52` AgentsApp 서비스에 없음) | **미대응** | `UNUserNotificationCenter` 및 알림 발송 이력 영속 상태 부재 |
| **FR-02 (위젯)** | WidgetKit S/M/L 3종 + 15분 쿨다운/48회 캡 | `tdd:53-55`, `tdd:235-242` (`WidgetReloadBudgetGuard`) | **대응** | 스냅샷 계약 및 쿨다운 가드 명세 완료 |
| **FR-03 (효율 분석)**| 6대 지표 + 통일 임계치 + 정규화 (0-100점) | `tdd:42` (`EfficiencyScorer`), `tdd:107-120` (`user_turns`) | **대응** | DDL 컬럼 및 계산기 명세 완료 |
| **FR-03 (컴팩션)** | `/compact` 40% 이상 급감 자동 감지 ($T=0$ 리셋) | `tdd:42` (`CompactionDetector`), `tdd:114-115`, `tdd:218` | **대응** | DDL 및 감지 로직 명세 완료 |
| **FR-03 (온디맨드)** | Zero-Storage 첫 80자 온디맨드 미리보기 | `tdd:207-208` (`OnDemandPromptReader`) | **대응** | 메모리 스트리밍 추출 명세 완료 |
| **FR-04 (통합 대시보드)**| 기간·에이전트·Auth 필터, 결제일 설정, Top-N, USD/KRW | `tdd:52` (`Dashboard/`), `tdd:142-158` (`daily_rollups`) | **부분 대응** | 뷰 구조는 있으나 KRW 환율 계산 서비스 및 필터 상태 관리 인터페이스 누락 |
| **FR-05 (단가 카탈로그)**| 번들 단가표 + 로컬 오버라이드 + Re-pricing + Opt-in 동기화 | `tdd:41` (`PricingCatalogLoader`, `CostCalculator`), `tdd:189-191` | **부분 대응** | Re-pricing 파이프라인은 있으나 `pricing-catalog.json` 스키마 및 원격 URL 미정 |
| **FR-06 (ROI 분석, v2)**| $V_{\text{adj}}$ 반사실적 절감 모델 & 플랜 변경 추천 | `tdd:42` (`ROIEngine`) | **부분 대응** | v1.0 TDD 모듈 레이아웃에 `ROIEngine` 파일만 기재, 상세 DDL 연계 부재 |
| **FR-07 (Tier 2, v2)**| Claude Statusline Bridge / Codex Probe / GCP OAuth | `tdd:163` (`rate_limit_events.source = 'statusline_v2'`) | **부분 대응** | DDL 소스 값만 존재하며 실제 브리지 프로세스 및 IPC 설계 부재 |
| **PRD 1.3 (KPI)** | 로그-UI 반영 지연 P95 < 500ms | `tdd:232` (1.5초 디바운서) | **모순/불일치** | 1.5초 디바운스로 인해 P95 < 500ms 달성 물리적 불가능 |
| **PRD 6.4 (온보딩)** | 최초 실행 온보딩 플로우 (경로 스캔, 요금제/결제일 선택) | 언급 없음 | **미대응** | 온보딩 완료 상태(`is_onboarding_completed`) 및 초기 설정 저장소 부재 |
| **PRD 6.5 (빈 상태/오류)**| CLI 미설치 가이드 및 손상 로그 격리/재시도 UX | `tdd:170-176` (`ingest_errors` DDL) | **부분 대응** | 테이블 DDL은 있으나 사용자 재시도/무시 처리 파이프라인 부재 |
| **PRD 10 (착수 게이트)**| 로컬 픽스처 3사 실물 검증 및 Developer Team ID 확정 | `raw/07-cli-schema-validation.md:28-29` | **오픈 상태** | 로컬 트랜스크립트 0건으로 실물 스모크 검증 미완료 |

---

## 7. 상세 불일치 및 결함 분석 (Discrepancies by Severity)

### 7.1 High Severity (치명적 모순 및 아키텍처 결함)

#### [HIGH-01] FSEvents 1.5초 디바운서와 로그-UI 지연 KPI(P95 < 500ms) 정면 충돌
- **원문 인용**:
  - `wiki/syntheses/prd-agents-usage-mac.md:52-53`:
    > "로그-UI 반영 지연 | CLI 턴 종료 후 메뉴 막대·대시보드 반영까지 소요 시간 | P95 < `500ms` (FSEvents 증분/델타 파싱)"
  - `wiki/syntheses/prd-agents-usage-mac.md:262`:
    > "증분/델타 파싱 지연 | P95 `< 500ms` (일반 턴 추가 시) | 10MB JSONL & 대형 Gemini JSON 벤치마크"
  - `wiki/syntheses/tdd-agents-usage-mac.md:231-232`:
    > "`FSEventsWatcher`가 감시 경로... 이벤트를 수집해 파일 단위 **1.5초 디바운서** 통과 후 `IngestionCoordinator.enqueue(urls:)` 호출."
- **결함 분석**:
  `FSEventsWatcher`가 파일 변경 이벤트를 1.5초(1,500ms) 동안 디바운스한 뒤 인큐하므로, 파일 쓰기 종료 시점부터 IngestionCoordinator에 도달하는 데 최소 1,500ms가 소요됨. 이는 PRD의 북극성 검증 KPI인 "P95 < 500ms"를 명백히 초과하여 달성 불가능함.
- **영향**: 실시간 메뉴 막대 반영 지연 및 검증 테스트(KPI) 통과 불가.

#### [HIGH-02] Gemini CLI 로그 포맷 명세 불일치 (PRD Full-JSON vs TDD/Sources JSONL + $set)
- **원문 인용**:
  - `wiki/syntheses/prd-agents-usage-mac.md:139`:
    > "Full-JSON Snapshot Delta (`mtime` + `file_size` + `messages.count`/턴 ID 델타): Gemini CLI (`~/.gemini/tmp/<project_hash>/chats/session-*.json`)."
  - `wiki/syntheses/tdd-agents-usage-mac.md:46`, `210-213`:
    > "`GeminiCLIParser.swift` # .jsonl ($set 패치 포함) + 구버전 .json + SHA-256 projectHash"
    > "최신 `.jsonl`: Line 1 `SessionMetadataRecord`에서 `sessionId`, `projectHash`, `kind`... 후속 라인의 `{\"$set\": ...}` 패치는 메타데이터 갱신으로 처리하고 메시지 턴만 `ParsedTurn`으로 적재. 구버전 `.json`: `messages` 배열 전체 파싱..."
  - `wiki/concepts/adr-core-decisions.md:50-53`:
    > "Gemini `.jsonl`(`$set` 포함)/`.json`은 `mtime`/`file_size` 변경 시 상태 델타 파서 적용."
  - `wiki/sources/cli-schema-validation.md:36`, `raw/07-cli-schema-validation.md:36-39`:
    > "경로·포맷: `~/.gemini/tmp/<project_hash>/chats/session-<timestamp>-<shortId>.jsonl` (최신 JSONL 전환, 구버전 `.json` 폴백 유지 필요)."
- **결함 분석**:
  TDD, ADR-003, Source-07은 모두 Gemini CLI의 최신 주력 포맷이 `.jsonl`(`SessionMetadataRecord` + `$set` 패치)이며 구버전 `.json`이 폴백이라고 명시하고 있으나, PRD FR-01 본문(line 139) 및 PRD 리스크 R-02(line 298)에는 여전히 구버전 단일 `.json` 덮어쓰기 형태로만 기술되어 있음. PRD v1.2 명세가 최신 업스트림 스키마 조사 결과를 완전히 반영하지 못함.

#### [HIGH-03] `daily_rollups`의 다중 에이전트 Timezone 모델 모호성 및 듀얼 집계 파이프라인 부재
- **원문 인용**:
  - `wiki/syntheses/prd-agents-usage-mac.md:148`:
    > "Gemini CLI 일일 쿼터는 **Pacific Time(PT) 자정** 기본 적용 + 로컬 자정 토글 지원."
  - `wiki/syntheses/tdd-agents-usage-mac.md:142-158`:
    ```sql
    CREATE TABLE daily_rollups (
        bucket_date         TEXT NOT NULL, -- YYYY-MM-DD (Gemini PT 자정 / 로컬 토글 반영 전 UTC 또는 dual key)
        timezone_mode       TEXT NOT NULL CHECK (timezone_mode IN ('vendor_pt', 'local')),
        agent               TEXT NOT NULL,
        project_id          TEXT NOT NULL,
        auth_mode           TEXT NOT NULL,
        model               TEXT NOT NULL,
        ...
        PRIMARY KEY (bucket_date, timezone_mode, agent, project_id, auth_mode, model)
    );
    ```
- **결함 분석**:
  1. DDL 주석 자체에 `UTC 또는 dual key`라고 미정 상태(TBD)로 표기되어 있음.
  2. Claude Code 및 Codex CLI의 일일 롤업도 동일 테이블에 적재되는데, Claude/Codex에 대해 `timezone_mode`를 `'vendor_pt'`로 넣을 것인지, `'local'`로 넣을 것인지 정의되지 않음.
  3. 만약 모든 세션을 `vendor_pt`와 `local` 듀얼 키로 동시 INSERT한다면 쓰기 오버헤드와 레코드 수가 2배로 증가하며, UI 조회 쿼리에서 `timezone_mode` 필터를 누락할 경우 토큰 집계가 2배로 뻥튀기되는 치명적 버그가 발생할 수 있음.

#### [HIGH-04] 온보딩 플로우(PRD 6.4) 및 사용자 초기 설정 영속 스키마 누락
- **원문 인용**:
  - `wiki/syntheses/prd-agents-usage-mac.md:235-239`:
    > "6.4 최초 실행 온보딩 플로우: 1. 자동 경로 스캔... + 워크스페이스 루트 폴더 지정... 2. 프로바이더별 현재 요금제·결제일·기본 Auth 모드 선택. 3. 메뉴 막대... 안내 → 백그라운드 초기 적재 시작."
- **결함 분석**:
  TDD v1.0에는 온보딩 완료 플래그(`is_onboarding_completed`), 사용자 지정 워크스페이스 루트 경로 목록(`workspace_roots`), 프로바이더별 구독 플랜(Pro, Max, Ultra 등) 및 결제일(Billing Cycle Day)을 저장할 테이블 또는 `app_metadata` 키 스키마가 전혀 정의되어 있지 않음. 온보딩 UI 상태 머신 및 Core 연계 설계 누락.

#### [HIGH-05] 임계치 알림 엔진 및 Once-per-window 영속 상태 설계 부재
- **원문 인용**:
  - `wiki/syntheses/prd-agents-usage-mac.md:167-168`:
    > "임계치 알림(`70% 주의`, `90% 임박`)은 **동일 윈도우당 단계별 1회(Once-per-window)** 발송 및 macOS 집중 모드(Focus/DND) 존중."
- **결함 분석**:
  1. TDD 모듈 레이아웃([`tdd-agents-usage-mac.md:49-52`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L49-L52))에 알림 서비스(`NotificationManager` 등)가 누락됨.
  2. "동일 윈도우당 단계별 1회" 발송 여부를 판단하려면 현재 활성 윈도우(일일 또는 5시간 블록)에서 70% 또는 90% 알림이 이미 전송되었는지를 기록하는 상태(예: `last_notified_window_id`, `notified_threshold_level`)가 필요하나, DDL(`app_metadata` 또는 별도 알림 로그 테이블)에 해당 상태 저장 설계가 전무함. 앱 재시작 시 알림이 중복 발송될 위험 존재.

---

### 7.2 Medium Severity (기능적 모호성 및 스펙 불일치)

#### [MED-01] Cache Hit Rate 및 루프 경제성 정량 임계치 수치 불일치
- **원문 인용**:
  - `wiki/syntheses/prd-agents-usage-mac.md:54`: "목표치: Cache Hit Rate ≥ `75%`"
  - `wiki/concepts/prompt-efficiency-scoring.md:41, 61`:
    - 100점(정상) 기준: $H \ge 85\%$
    - 선형 감점 구간: $30\% < H < 85\%$
    - 비효율 경고: "프리픽스 연속 2턴 미스 또는 $H < 50\%$ 급락"
    - 0점 하한: $H \le 30\%$
  - `wiki/concepts/plan-roi-recommendation.md:46`:
    - "$\Delta C_{\text{cache}}$: 캐시 적중률 `80%` 미만 장기 세션"
  - `wiki/concepts/prompt-efficiency-scoring.md:43, 63`:
    - 루프 경제성: 정상 $L \le 3$, 비효율 경고 $L \ge 10$, 0점 하한 $L \ge 12$.
- **결함 분석**:
  동일한 캐시 효율에 대해 PRD KPI는 75%, 프롬프트 채점 엔진은 85%/50%/30%, ROI 추천 엔진은 80%로 서로 다른 기준값을 명시함. 코딩 시 `EfficiencyScorer`와 `ROIEngine`의 임계치 상수가 파편화될 위험.

#### [MED-02] WidgetKit 리로드 예산(48회/일)의 스코프 단위 모호성
- **원문 인용**:
  - `wiki/syntheses/prd-agents-usage-mac.md:168`: "15분 쿨다운(5% 급변 예외)으로 40~70회/일 예산 준수."
  - `wiki/syntheses/prd-agents-usage-mac.md:264`: "WidgetKit 리로드 예산: 일일 `< 48회` (시스템 상한 40~70회 이내)"
  - `wiki/syntheses/tdd-agents-usage-mac.md:240`: "일일 리로드 횟수(`app_metadata.widget_reloads_today`) `48회` 소프트 캡 관리"
- **결함 분석**:
  사용자가 Small, Medium, Large 위젯을 복수로 등록했을 때, `WidgetCenter.shared.reloadAllTimelines()`를 호출하면 등록된 모든 위젯 패밀리의 타임라인이 동시에 재계산됨. `48회` 캡이 `reloadAllTimelines()` 호출 횟수인지, 개별 위젯 타깃 단위인지 모호함. Apple OS 레벨의 배터리 정책과 충돌 위험.

#### [MED-03] TDD v1.0과 v2.0 로드맵 경계 혼선 (`ROIEngine` 및 `rate_limit_events`)
- **원문 인용**:
  - `wiki/syntheses/prd-agents-usage-mac.md:114-115`, `198-213`:
    FR-06(Plan ROI) 및 FR-07(Tier 2 Statusline Bridge)은 명백히 **v2.0** 스코프.
  - `wiki/syntheses/tdd-agents-usage-mac.md:42`:
    `AgentsCore/Analytics/` 하위에 `ROIEngine` 포함.
  - `wiki/syntheses/tdd-agents-usage-mac.md:163`:
    `rate_limit_events` 테이블의 `source`에 `statusline_v2` 포함.
- **결함 분석**:
  TDD v1.0 문서에 v2.0 파일인 `ROIEngine`과 `statusline_v2` DDL 체크 제약이 포함되어 있으나, 정작 v2.0 기능에 필요한 Claude Statusline Bridge IPC 프로세스 구조, GCP OAuth 연동, Codex 프로브 파서는 TDD 3~4장에 일절 기술되어 있지 않음. v1.0 구현 시 `ROIEngine`의 구현 범위가 스텁인지 실제인지 혼선 초래.

#### [MED-04] 외부 단가 카탈로그 스키마 (`pricing-catalog.json`) 및 원격 동기화 엔드포인트 미정
- **원문 인용**:
  - `wiki/syntheses/prd-agents-usage-mac.md:192-195`:
    "번들 `pricing-catalog.json`(`effective_from`/`effective_until`, 캐시 배수, 장문 `>272K` 할증) + Sparkle 갱신 + 사용자 `pricing-overrides.json` + Opt-in 정적 단가 JSON 동기화"
  - `wiki/syntheses/tdd-agents-usage-mac.md:41`, `189-191`:
    `PricingCatalogLoader`, `CostCalculator`, `Opt-in Sync`, `Re-pricing 파이프라인`.
- **결함 분석**:
  `pricing-catalog.json`의 구체적인 JSON 스키마(키 명칭, 모델 패밀리 정규식, 버전 번호 필드 등)와 Opt-in 동기화 시 요청할 원격 정적 JSON 호스팅 엔드포인트(GitHub Releases asset? 커스텀 CDN?)가 명시되지 않음. 사용자 `pricing-overrides.json` 파일의 저장 디렉터리 경로 및 우선순위 충돌 해결 규칙 누락.

#### [MED-05] 데이터 내보내기(Export) 및 삭제권 서비스 인터페이스 부재
- **원문 인용**:
  - `wiki/syntheses/prd-agents-usage-mac.md:151`:
    "Settings에서 **특정 프로젝트/세션 영구 삭제·전체 DB 초기화·JSON/CSV 내보내기** 제공."
  - `wiki/syntheses/tdd-agents-usage-mac.md:191-194`:
    "삭제권 (P0-C): 특정 프로젝트/세션 삭제: `ON DELETE CASCADE`... 전체 초기화(Factory Reset)..."
- **결함 분석**:
  TDD DDL 레벨의 CASCADE 삭제와 TRUNCATE는 정의되었으나, JSON/CSV 내보내기를 수행하는 서비스 계층 인터페이스, 내보내기 파일 포맷 스키마(어떤 테이블의 어떤 필드를 추출하는지)가 정의되지 않음.

---

### 7.3 Low Severity (단순 표기 및 경미한 갭)

#### [LOW-01] `README.md` 내 PRD 버전 표기 불일치
- **원문 인용**:
  - `README.md:20`: "제품 기획서 (PRD v1.0): [wiki/syntheses/prd-agents-usage-mac.md]"
  - `wiki/syntheses/prd-agents-usage-mac.md:6`, `26`: "문서 버전: **v1.2 (Design-Ready Freeze)**"
- **결함 분석**:
  README.md의 링크 설명이 v1.0으로 레거시 표기되어 있음 (실제 파일은 v1.2).

#### [LOW-02] Claude Code 5시간 블록 카운트다운의 슬라이딩 vs 고정 윈도우 근거 부재
- **원문 인용**:
  - `wiki/syntheses/prd-agents-usage-mac.md:164`: "경과·리셋 카운트다운(`2h 14m 남음`)"
- **결함 분석**:
  Anthropic 공식 문서에 5시간 윈도우가 첫 요청 시점 기준 고정 블록인지 슬라이딩 윈도우인지 명시되지 않음. 로컬 로그만으로 리셋 시점을 정확히 계산하는 것은 불가능하며, `추정(첫 요청 mtime + 5h)`에 불과함을 UI 및 주석에 명문화 필요.

#### [LOW-03] Codex CLI `payload.rate_limits` 출현 빈도 미검증
- **원문 인용**:
  - `raw/07-cli-schema-validation.md:56`, `wiki/syntheses/tdd-agents-usage-mac.md:225`:
    "`payload.rate_limits` 비어 있지 않으면 `rate_limit_events (source = 'codex_log')`로 기회적 기록."
- **결함 분석**:
  로컬 머신에 Codex 실물 세션 로그가 0건인 상태에서 수립된 가설(`추정`). 실제 모든 턴에 출현하는지, 429 오류 시에만 출현하는지 미검증.

#### [LOW-04] Gemini Free Tier API Key (250 req/day) 쿼터 분기 처리 누락
- **원문 인용**:
  - `raw/03-pricing-quotas-2026.md:17`: "Gemini API Key (Free Tier): 250 req/day"
  - `wiki/syntheses/prd-agents-usage-mac.md:143`: "Gemini CLI 일일 한도(`1,000/1,500/2,000 req/day`)"
- **결함 분석**:
  PRD 및 TDD에서 유료/구독 티어 한도(1,000/1,500/2,000)만 명시하고, 무료 키(250 req/day) 설정 시의 카운터 분기 처리가 누락됨.

---

## 8. Unmeasurable or Ambiguous Requirements & Missing Acceptance Criteria

### 8.1 측정 불가능하거나 모호한 요구사항
1. **Gemini `<project_hash>` 2단계 역매핑의 탐색 범위 모호성** ([`prd:147`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/prd-agents-usage-mac.md#L147), [`tdd:214`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/tdd-agents-usage-mac.md#L214)):
   - "사용자 지정 워크스페이스 루트(예: `~/Projects`) 하위 폴더의 `SHA256(absPath).hex` 계산 매칭".
   - 하위 폴더 탐색 깊이(depth limit: 1레벨인지 재귀인지), 심볼릭 링크 처리, 수천 개 레포지토리가 있을 때의 I/O 블로킹 방어 기준 미기재.
2. **팝오버 1줄 효율 배지의 멀티 세션 우선순위 알고리즘 모호성** ([`prd:165`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/prd-agents-usage-mac.md#L165)):
   - "① 경고 발생 활성 세션(최근 30분 내 이벤트) 최우선 → ② 가장 최근 이벤트 세션".
   - 복수 세션에서 동시에 경고가 발생했을 때의 우선순위(경고 심각도 기준인지, 발생 시각 기준인지) 기준 부재.
3. **Adaptive Baseline의 '피크 대비 바' 산출 기준 모호성** ([`prd:164`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/prd-agents-usage-mac.md#L164)):
   - "과거 5시간 최대 피크 대비 상대 바".
   - "과거"의 기간 범위(최근 7일인지, 30일인지, 전체 영구 DB인지)가 정의되지 않음.

### 8.2 수용 기준(Acceptance Criteria) 부재 항목
1. **JSON/CSV 데이터 내보내기 수용 기준 부재** ([`prd:151`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/prd-agents-usage-mac.md#L151)):
   - Given-When-Then 형식의 내보내기 파일 포맷, 인코딩(UTF-8 BOM), 날짜 포맷(ISO-8601), 포함 컬럼에 대한 인수 조건 전무.
2. **손상 로그 격리 및 재시도 수용 기준 부재** ([`prd:243-244`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/prd-agents-usage-mac.md#L243-L244)):
   - `ingest_errors`에 격리된 파일을 사용자가 "재시도"했을 때 커서가 어떻게 리셋되고 재파싱되는지에 대한 인수 조건 부재.
3. **`/compact` 오탐 방지 수용 기준 부재** ([`prd:177`](file:///Users/yong/Projects/gdtknight/agents-usage-mac/wiki/syntheses/prd-agents-usage-mac.md#L177)):
   - 사용자가 새로운 짧은 질문을 하거나 다른 도구를 호출해 일시적으로 토큰이 줄어든 경우와 실제 컨텍스트 압축을 구분하는 경계 조건 부재.

---

## 9. Open Decisions, TBD, and TODO Items

| 번호 | 미정 항목 / 열린 결정 | 출처 위치 | 현재 상태 | 해결 필요 사항 |
| :---: | :--- | :--- | :---: | :--- |
| **1** | Apple Developer Team ID 및 App Group 문자열 확정 | `prd:316`, `raw/07:29`, `tdd:236` | **TBD / Open** | Apple Developer Portal에 `group.dev.yongsdevstudy.agents-usage-mac` 등록 및 프로비저닝 프로파일 매칭 확인 필요 |
| **2** | 로컬 머신 3사 세션 로그 실물 스모크 검증 | `raw/07:28-31`, `prd:309-315` | **Open** | 현재 머신 세션 0건 상태. 각 CLI 1회 실행 후 실제 생성 파일 구조 검증 필요 |
| **3** | `daily_rollups` 듀얼 키 vs 온디맨드 뷰 결정 | `tdd:143` | **TBD** | DDL 주석 "UTC 또는 dual key" 확정 필요 |
| **4** | `pricing-catalog.json` 스키마 및 호스팅 엔드포인트 | `prd:192-197`, `tdd:41` | **TBD** | JSON 필드 스키마 및 GitHub 원격 정적 배포 URL 확정 필요 |
| **5** | `pricing-overrides.json` 저장 위치 및 병합 규칙 | `prd:194` | **TBD** | `Application Support` 디렉터리 경로 및 오버라이드 유효성 검증 실패 시 동작 확정 필요 |
| **6** | v2.0 Tier 2 IPC 브리지 프로세스 구조 | `prd:207-213`, `tdd:163` | **v2 TBD** | Claude Code statusline 헬퍼 바이너리 및 메인 앱 간 통신 방식(UNIX Domain Socket vs Local HTTP) 확정 필요 |

---

## 10. Unverified Assumptions & Claims Lacking Source Grounding

1. **Claude Code 5시간 블록 카운트다운 (`추정`)**:
   - `prd:164`, `two-tier:48`에서 5시간 카운트다운을 표시한다고 주장하나, Anthropic은 5시간 윈도우의 시작점과 리셋 메커니즘을 외부에 공개하지 않음. 로컬 로그 파싱만으로 남은 시간을 초 단위로 표시하는 것은 `추정`에 불과함.
2. **Codex CLI `payload.rate_limits`의 상시성 (`추정`)**:
   - `raw/07:56`, `tdd:225`에서 `payload.rate_limits`를 기회적 수집한다고 명시했으나, 실제 일반 정상 호출 시에도 해당 페이로드가 포함되는지 실증되지 않음 (`추정`).
3. **`/compact` 40% 이상 급감 감지 휴리스틱의 정확도 (`추정`)**:
   - `prd:177`, `prompt-scoring:48`에서 40% 이상 급감을 압축 이벤트로 단정하나, 긴 프롬프트 이후 짧은 코드 수정 요청이 들어오는 정상 케이스와의 오탐률 검증 데이터가 raw 소스에 없음 (`추정`).
4. **Gemini CLI 단일 JSON 덮어쓰기 위험성 (`추정`)**:
   - `prd:298` (R-02)에서 단일 JSON 덮어쓰기로 인한 데이터 유실 위험을 강조했으나, 최신 Gemini CLI는 이미 `.jsonl` 증분 로깅으로 전환되었으므로 구버전 덮어쓰기 빈도는 과대 추정되었을 가능성 존재 (`추정`).

---

## 11. Non-Functional Requirements (NFR) Coverage & Gaps

| NFR 영역 | PRD 명세 기준 | TDD 대응 상태 | 갭 및 리스크 분석 |
| :--- | :--- | :---: | :--- |
| **성능 (지연)** | 로그-UI 반영 지연 P95 < 500ms (`prd:52, 262`) | **결함** | TDD 1.5초 디바운스 적용으로 P95 < 500ms 달성 불가능 (정면 충돌) |
| **성능 (CPU/RAM)** | 유휴 CPU < 1%, 메뉴 막대 RAM < 80MB (`prd:55, 260-261`) | **미흡** | 메모리 및 CPU 모니터링/프로파일링 방어 코드 설계 부재 |
| **위젯 리로드** | 40~70회/일 준수, 일일 < 48회 (`prd:168, 264`) | **대응** | `WidgetReloadBudgetGuard` 15분 쿨다운 및 48회 캡 명세 완료 |
| **권한 (TCC)** | 워크스페이스 폴더 접근 거부 시 우아한 폴백 (`prd:147`) | **부분 대응** | 해시 폴백 로직은 있으나 FSEventsWatcher의 `EPERM` I/O 에러 핸들링 부재 |
| **개인정보/보안** | 프롬프트 0바이트 저장, 온디맨드 80자 (`prd:179, 284`) | **대응** | DDL 원문 미저장, `OnDemandPromptReader` 스트리밍 추출 명세 완료 |
| **네트워크 격리** | v1 100% 오프라인 (Opt-in 정적 단가 GET 제외) (`prd:286`) | **대응** | 오프라인 격리 원칙 명세 완료 |
| **자격증명 보호** | v2 API/OAuth 토큰 Keychain 저장 (`prd:210, 287`) | **대응** | `kSecAttrAccessibleAfterFirstUnlock` 명세 완료 |
| **오류 격리/복구** | 파싱 오류 파일 격리 및 재시도 (`prd:152, 244`) | **부분 대응** | `ingest_errors` DDL은 있으나 재시도/무시 파이프라인 부재 |
| **데이터 보존** | SQLite 무제한 영구 보관 (`prd:150`) | **미흡** | 장기 데이터 누적에 따른 VACUUM, 인덱스 비대화, 롤업 아카이빙 정책 부재 |
