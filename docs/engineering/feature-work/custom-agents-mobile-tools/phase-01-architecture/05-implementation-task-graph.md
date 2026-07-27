# Implementation Task Graph
Status: Proposed
Owner: Co-Engineer
Last updated: 2026-07-27
Phase: 1D - Task graph
Depends on: 04-proposed-architecture.md
Supersedes: None

**Decision:** Tasks below are future implementation work only. No task authorizes work until `08-phase-gate.md` passes.

## Phase 2.1 - Copilot custom-agent backend foundation

| ID | Objective | Dependencies | Likely files | Tests | Failure modes | Definition of done |
| --- | --- | --- | --- | --- | --- | --- |
| AGENT-001 | Prove the locked SDK/CLI/protocol runtime contract in an isolated dependency-installed fixture before feature code. | ARCH-001 | Isolated test/probe harness and Phase 2 evidence; no application feature source before pass. | Exact SDK/CLI/protocol capture; supplied-`customAgents` create/resume/list/select/deselect/get-current/reload; unsupported-operation negative probe. | Runtime protocol/type mismatch, unsupported experimental RPC, false default selection. | A versioned, reproducible probe passes and records results, or custom-agent implementation is explicitly deferred. |
| AGENT-101 | Add validated local `.agent.md` discovery and parsing for supported user/project roots. | AGENT-001 | New `electron/main/engines/copilot/custom-agents.ts`; package manifest/lock if a YAML parser is needed. | Parser fixtures: filename-key normalization, same-key/different-label conflict, same-label/different-key, omitted names, target filter, user-invocable filter, malformed YAML/frontmatter, max prompt, symlink escape. | YAML coercion, path traversal, filename-key collision, malformed sibling behavior. | Returns internal profiles/candidates and safe diagnostics; never selects ambiguous/invalid definitions. |
| AGENT-102 | Introduce normalized custom-agent capability, types, gateway contracts, and typed persistence intent. | AGENT-101 | `src/types/unified.ts`, `electron/main/services/conversation-store.ts`, `electron/main/gateway/engine-manager.ts`, `electron/main/gateway/ws-server.ts`, `src/lib/gateway-client.ts`, `src/lib/gateway-api.ts`. | Type/protocol tests; conversation persistence/restart tests. | Raw profile leakage, non-Copilot breakage, stale state after restart. | Generic contracts compile; only selection identity/fingerprint persists. |
| AGENT-103 | Wire Copilot create/resume/list/reload/select/deselect/get-current behavior using the probed SDK contract. | AGENT-001, AGENT-101, AGENT-102 | `electron/main/engines/copilot/index.ts`, new adapter helper/tests. | Runtime-backed fixture plus mocked SDK tests; immutable-set reload/restart-required, resume/reconciliation/unknown agent/busy-session tests. | Calling unsupported discovery RPCs, selecting during turn, treating parser edits as live SDK reload. | Runtime state is verified; changed active definitions require restart; stale selection safely clears. |
| AGENT-104 | Enforce first-release trust/redaction policy and localized local-agent diagnostics. | AGENT-101, AGENT-103 | Adapter helper, gateway serialization, locales, relevant UI-facing types. | Remote gateway redaction, project-fingerprint consent, MCP/skills ineligibility, localization parity tests. | Prompt/path/MCP disclosure, capability escalation, untranslated errors. | No sensitive profile data crosses the wire or persistence; unsupported MCP/skills are excluded. |

## Phase 2.2 - Custom-agent persistence and UI

| ID | Objective | Dependencies | Likely files | Tests | Failure modes | Definition of done |
| --- | --- | --- | --- | --- | --- | --- |
| AGENT-201 | Add capability-driven dropdown, verified current badge, and `/agent` local command. | AGENT-102, AGENT-103, AGENT-104 | `src/components/PromptInput.tsx`, `src/pages/Chat.tsx`, new generic component, locales, session store. | Component tests and desktop E2E. | Conflating mode/custom agent, generic command collision, busy selection, stale badge. | Mode control is unchanged; selection is independently visible and disabled while busy. |
| AGENT-202 | Reconcile selection when sessions, directories, projects, or definitions change. | AGENT-103, AGENT-201 | Copilot adapter, manager, Chat/session selection paths. | Repository-switch, profile edit/delete/malformed, same-key/different-label, concurrent-session tests. | Cross-session cache leakage, privilege upgrade by same name, reload race. | Candidate caches are directory/root/path bound; active definition changes return restart-required; each session preserves only a verified matching selection. |

## Phase 2.3 - Shared mobile overlay shell

| ID | Objective | Dependencies | Likely files | Tests | Failure modes | Definition of done |
| --- | --- | --- | --- | --- | --- | --- |
| MOB-301 | Add capability-neutral mobile overlay state, shell, history/back behavior, focus, safe area, visual-viewport lifecycle, and session-switch closure. | ARCH-002 | New `src/stores/mobile-tool-overlay.ts`, new component/hook, `src/pages/Chat.tsx`, global styles/locales. | Store/component tests; mobile E2E back/close/focus/viewport/session-switch tests. | Unmounting chat, broken browser back, wrong-session retarget, z-index conflicts, scroll leaks. | Overlay closes predictably before a session switch and chat remains mounted with state intact. |
| MOB-302 | Add accessible mobile tool entry points without changing desktop controls. | MOB-301 | `src/pages/Chat.tsx`, shared tool controls/locales. | Responsive component/E2E tests. | Desktop control regression, inaccessible touch target, tool opens without session. | Mobile controls meet touch/accessibility requirements; desktop markup/behavior remains equivalent. |

## Phase 2.4 - Mobile terminal

| ID | Objective | Dependencies | Likely files | Tests | Failure modes | Definition of done |
| --- | --- | --- | --- | --- | --- | --- |
| TERM-401 | Present the stable terminal host in the shared full-screen overlay. | MOB-301, MOB-302 | `src/pages/Chat.tsx`, `src/components/TerminalPanel.tsx`, terminal store/styles. | Terminal component lifecycle tests; mobile E2E. | xterm/PTY destruction, duplicate host, data loss across close/reopen. | Existing PTY/tab survives overlay presentation and chat navigation as documented. |
| TERM-402 | Coalesce mobile layout/keyboard/visual-viewport terminal fitting. | TERM-401 | `src/components/TerminalPanel.tsx`, overlay hook. | Resize-unit tests, simulated visualViewport tests, real iPhone smoke. | Zero-size fit, resize storm, stale async fit, hidden canvas rendering. | Changed dimensions generate one safe fit/PTY resize after layout; desktop fit remains unchanged. |
| TERM-403 | Verify reconnect and tab behavior through overlay transitions. | TERM-401, TERM-402 | Terminal component/E2E tests. | Gateway reconnect, tab switch, close/reopen tests. | PTY ownership loss, buffered input loss, active-tab mismatch. | Reconnect behavior matches desktop and per-session terminal state remains correct. |

## Phase 2.5 - Mobile file browser

| ID | Objective | Dependencies | Likely files | Tests | Failure modes | Definition of done |
| --- | --- | --- | --- | --- | --- | --- |
| FILE-501 | Present file explorer in the shared full-screen overlay using existing file store. | MOB-301, MOB-302 | `src/pages/Chat.tsx`, `src/components/FileExplorer.tsx`, file store/styles. | Component/mobile E2E tree/preview tests. | Resetting root on overlay transition, watcher duplication, lost tabs/tree. | File state persists through overlay transitions and desktop split pane is unchanged. |
| FILE-502 | Add mobile tree/preview back navigation and overlay close semantics. | FILE-501 | `FileExplorer`, `FilePreview`, `FileTree`, local styles/locales. | Mobile E2E preview/back/close tests. | Browser back ambiguity, inaccessible preview close, state loss. | Preview back returns to same tree state; overlay close preserves chat and store state. |
| FILE-503 | Make same-root reopen idempotent and harden directory-watch/project-switch generation handling. | FILE-501, AGENT-202 | `src/stores/file.ts`, `electron/main/services/file-service.ts`, gateway notifications/tests. | Close/reopen same-root state, A-to-B delayed Git check/subscription, stale event tests. | UI reset on remount, old-root updates, leaked subscription, stale git status. | Exactly one current-generation watcher/root; same-root reopen retains UI state and stale events cannot mutate or broadcast. |

## Phase 2.6 - Integration, hardening, documentation, and upstream readiness

| ID | Objective | Dependencies | Likely files | Tests | Failure modes | Definition of done |
| --- | --- | --- | --- | --- | --- | --- |
| TEST-601 | Execute consolidated unit, adapter, gateway, component, desktop, and mobile suites. | All implementation tasks | Existing/new tests under `tests/unit` and `tests/e2e`. | Commands in `06-test-strategy.md`. | Coverage gaps hidden by mocks; environment-specific failures. | Required automated evidence is recorded with no known regression. |
| TEST-602 | Run headless Linux and real-iPhone smoke matrix. | TEST-601 | Test evidence only; no app source expected. | Manual/repeatable smoke checklist. | iOS keyboard/viewport behavior differs from Chromium. | Both environments meet defined behavior or documented release blockers exist. |
| DOC-601 | Update user/developer documentation and translation inventory. | AGENT-201, MOB-302, TERM-403, FILE-503 | Existing README/help/E2E docs/locales only as applicable. | Link, locale-parity, documented-command verification. | Claiming unsupported sources or SDK behavior. | Docs describe actual supported scope and recovery behavior. |
| HYGIENE-601 | Validate dependency lock, source policy, and upstream SDK compatibility record. | AGENT-103, TEST-601 | Manifest/lock if changed; engineering docs. | Dependency-installed runtime probe, lint/typecheck/build. | SDK/CLI drift, untracked artifacts, accidental secrets. | Exact package/runtime versions and probe evidence are recorded; tree is hygienic. |

## Dependency order

`AGENT-001 -> AGENT-101 -> AGENT-102 -> AGENT-103 -> AGENT-104 -> AGENT-201 -> AGENT-202`

`MOB-301 -> MOB-302 -> TERM-401 -> TERM-402 -> TERM-403`

`MOB-301 -> MOB-302 -> FILE-501 -> FILE-502 -> FILE-503`

`AGENT-202 + TERM-403 + FILE-503 -> TEST-601 -> TEST-602 + DOC-601 + HYGIENE-601`
