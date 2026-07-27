# Phase 1 Architecture Gate
Status: Passed with conditional custom-agent authorization
Owner: Co-Engineer
Last updated: 2026-07-27
Phase: 1F - Synthesis and gate
Depends on: 01-repository-baseline.md, 02-copilot-agent-research.md, 03-current-architecture-map.md, 04-proposed-architecture.md, 05-implementation-task-graph.md, 06-test-strategy.md, 07-review-findings.md
Supersedes: None

## Gate decision

**Decision:** Phase 1 passes as an architecture and planning phase. The mobile-overlay implementation track is authorized for Phase 2 after normal task ownership begins. The custom-agent application implementation track is conditionally deferred: only `AGENT-001` runtime preflight is authorized until it records a passing exact SDK/CLI/protocol result.

**Verified fact:** `07-review-findings.md` identified one blocker and four major findings. The blocker is resolved by making the preflight a hard authorization boundary; the major findings are resolved in `04-proposed-architecture.md`, `05-implementation-task-graph.md`, and `06-test-strategy.md` through immutable active definitions, filename-key identity, first-release trust/redaction scope, and same-root/generation-bound file lifecycle.

## Accepted architecture

| Area | Accepted contract |
| --- | --- |
| Custom-agent discovery | Conservative parser for user and project `.agent.md` files only; unsupported global SDK discovery RPCs are never called on SDK 1.0.0. |
| Custom-agent identity | NFC/lowercase filename-derived profile key is selection/SDK identity; frontmatter name is display-only; collisions are unselectable. |
| Custom-agent lifecycle | Complete validated config set is supplied on create/resume; runtime current state is verified; active sets are immutable and changed definitions require restart. |
| Custom-agent safety | Per-agent MCP/skills are excluded; tools only restrict existing policy; model must be available; project fingerprint selection requires consent; wire/persistence data is redacted. |
| Generic integration | Capability-driven normalized types, gateway operations, UI dropdown, local `/agent` command, and distinct badge preserve future engine compatibility. |
| Mobile overlays | Shared presentation store and accessible overlay keep chat mounted; terminal host stays stable; tagged browser history, safe area, focus, and visual viewport are managed centrally. |
| Mobile terminal | Fit events are coalesced after measurable layout; existing PTY/tab/reconnect ownership remains unchanged. |
| Mobile file browser | Same-root initialization preserves state; root generations prevent obsolete delayed watchers/events; session switches close overlays rather than retargeting them. |

## Review disposition

| Review item | Disposition |
| --- | --- |
| AGENT-REV-001 | Resolved by `AGENT-001` as a hard preflight. Custom-agent source changes are prohibited until it passes; failure defers the track. |
| AGENT-REV-002 | Resolved: parsed definition sets are immutable in active SDK sessions; changed definitions require restart rather than an assumed dynamic reload. |
| AGENT-REV-003 | Resolved: filename-derived normalized profile key, opaque composite identity, and collision fixtures are specified. |
| AGENT-REV-004 | Resolved by scope reduction: MCP/skills are excluded, project fingerprints require consent, and all source/private data is server-only/redaction-tested. |
| FILE-REV-001 | Resolved: same-root store initialization is idempotent and watcher/store operations are generation-bound. |
| MOB-REV-001 | Resolved: session switches close the active overlay and clean tagged history/focus. |
| DOC-REV-001 | Resolved by synchronized status and register metadata in this gate update. |

## Unresolved risks and deferred questions

**Accepted risk:** `AGENT-903` and `AGENT-905` remain accepted: conflicting upstream precedence is handled by no implicit duplicate selection, and MCP/skills are intentionally excluded from the first release.

**Open question:** `AGENT-901`, `AGENT-902`, `AGENT-904`, `HYGIENE-901`, `TERM-901`, `FILE-901`, and `MOB-902` remain open in `RISKS.md`. They do not block Phase 1 planning, but the preflight, focused tests, dependency-installed validation, and real-iPhone evidence are required at their respective gates.

**Open question:** Direct selection of globally discovered SDK agents remains deferred until the versioned probe criteria in `02-copilot-agent-research.md` pass. It is not part of the first-release contract.

## Authorized Phase 2 scope

1. `AGENT-001` is the exact first custom-agent task. It may create an isolated runtime-probe fixture and evidence only. It must not implement application feature code until it passes.
2. If `AGENT-001` passes, authorize `AGENT-101` through `AGENT-104`, then `AGENT-201` and `AGENT-202` in graph order.
3. Independently authorize mobile work in graph order: `MOB-301`, `MOB-302`, `TERM-401` through `TERM-403`, then `FILE-501` through `FILE-503`.
4. Complete `TEST-601`, `TEST-602`, `DOC-601`, and `HYGIENE-601` before release readiness.

## Phase 2 file boundaries

| Scope | Files/directories Phase 2 may modify |
| --- | --- |
| Custom-agent preflight | Isolated test/probe harness and Phase 2 evidence location only until `AGENT-001` passes. |
| Custom-agent foundation | `electron/main/engines/copilot/`, `electron/main/gateway/`, `electron/main/services/conversation-store.ts`, `src/types/unified.ts`, `src/lib/gateway-client.ts`, `src/lib/gateway-api.ts`, matching tests, and manifest/lock only if an approved parser is introduced. |
| Custom-agent UI | `src/pages/Chat.tsx`, `src/components/`, `src/stores/`, `src/locales/`, matching renderer/E2E tests. |
| Mobile overlays | `src/pages/Chat.tsx`, `src/components/TerminalPanel.tsx`, `src/components/FileExplorer.tsx`, `src/components/FilePreview.tsx`, `src/components/FileTree.tsx`, `src/stores/terminal.ts`, `src/stores/file.ts`, new overlay state/components, relevant styles/locales, and matching tests. |
| Watcher hardening | `electron/main/services/file-service.ts`, gateway wiring only when required, and matching tests. |

## Required Phase 2 tests

**Decision:** Execute the task-level tests in `06-test-strategy.md`, then canonical lint, typecheck, build, unit, desktop E2E, mobile E2E, headless Linux smoke, and real-iPhone smoke. The custom-agent runtime preflight records exact SDK, CLI, and negotiated protocol versions; mock-only results do not close `AGENT-901`.

## Explicit prohibitions

- Do not begin custom-agent application implementation if `AGENT-001` is unavailable or fails.
- Do not call `client.rpc.agents.discover` or `getDiscoveryPaths` on SDK 1.0.0.
- Do not infer user/project duplicate precedence, use raw frontmatter as SDK config, or switch agents during active turns.
- Do not support agent MCP/skills, expose profile paths/prompts/MCP values, or broaden tool permissions in the first release.
- Do not unmount/move the terminal host during mobile overlay presentation, silently retarget an open overlay to another session, or regress desktop tool behavior.
- Do not commit, push, merge, publish, deploy, or open a pull request as part of Phase 2 without separate explicit authorization.

## Gate outcome

**Decision:** Phase 1 is complete. The authoritative next task is `AGENT-001`; the mobile track may begin with `MOB-301` under the file and test boundaries above. No Phase 2 implementation occurs in this orchestration run.
