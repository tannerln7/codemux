# Test Strategy
Status: Accepted
Owner: Co-Engineer
Last updated: 2026-07-27
Phase: 1D - Test strategy
Depends on: 04-proposed-architecture.md, 05-implementation-task-graph.md
Supersedes: None

## Validation principle

**Decision:** The feature is not complete from a unit-test-only result. It requires adapter/gateway evidence for custom-agent lifecycle, component/mobile browser evidence for overlays, a headless Linux run, and real-iPhone smoke evidence before release readiness.

**Verified fact:** The current checkout lacks dependencies and built output, so Phase 1 cannot run the project validation commands. Baseline evidence and limitations are authoritative in `01-repository-baseline.md`.

## Automated matrix

| Layer | Required coverage | Primary locations |
| --- | --- | --- |
| Unit | Profile parser, frontmatter normalization, target/user-invocable filter, duplicate conflict, fingerprint, stale reconciliation, terminal/file/mobile overlay stores. | New Copilot parser tests; `tests/unit/src/stores/terminal.test.ts`; `tests/unit/src/stores/file.test.ts`. |
| Adapter | SDK 1.0.0 conversion, create/resume config, list/select/deselect/get-current/reload, busy rejection, runtime verification. | `tests/unit/electron/engines/copilot/index.test.ts` and new fixtures. |
| Gateway | Generic request authorization/routing, persisted intent, typed busy/stale/diagnostic errors, concurrent session isolation. | `tests/unit/electron/gateway/engine-manager.test.ts`, gateway server tests. |
| Component | Separate mode/custom-agent controls and badges, `/agent` interception, localization, overlay focus/back/close. | New renderer component tests. |
| Desktop E2E | Existing mode controls, terminal behavior, file explorer split pane, custom-agent selector and command, no mobile-only layout leakage. | New/extended Playwright specs. |
| Mobile E2E | Pixel 5 terminal/file entry, full-screen overlay, close/back, file preview/tree state, safe controls, viewport changes. | New Playwright mobile project/specs; current mobile project scope must expand beyond remote auth. |

## Custom-agent scenarios

| ID | Scenario | Expected result |
| --- | --- | --- |
| TEST-101 | Valid user and project profiles in isolated fixture. | Only compatible user-invocable profiles are exposed with stable identity/source. |
| TEST-102 | Nested project directories, filename-key normalization, and duplicates. | Same profile key is unavailable with a safe diagnostic; same display label but different keys remains unambiguous. |
| TEST-103 | `user-invocable: false`, `target: vscode`, invalid target, and inference-only-related frontmatter. | Candidates stay out of explicit picker; agent mode remains untouched. |
| TEST-104 | Malformed YAML, missing description/body, over-limit prompt, invalid MCP map, symlink escape. | Invalid profile cannot be selected; valid siblings remain available where parser policy permits; no crash or path escape. |
| TEST-105 | Select/deselect/reload while idle. | SDK RPC is called, `getCurrent()` verifies result, state/badge/persistence match. |
| TEST-106 | Select/deselect/reload while active, including queued turn. | Operation is rejected/deferred consistently; no steering-prompt approximation. |
| TEST-107 | Resume after app restart with unchanged profile. | Rebuilt config and verified current selection match persisted fingerprint. |
| TEST-108 | Reload after an unchanged or changed definition. | Unchanged static config uses verified SDK reload; changed/add/delete definitions return restart-required and never select an old runtime definition under a new UI fingerprint. |
| TEST-109 | Resume after deletion/edit/malformed/repository switch. | Selection clears safely; default agent continues; UI explains recovery without exposing body/secrets. |
| TEST-110 | Two concurrent Copilot sessions in different directories. | Candidate caches, selected agents, commands, and model/tool policy do not cross session boundaries. |
| TEST-111 | Project-root confirmation, MCP/skills profiles, and remote API/session responses. | Changed project fingerprints require consent; MCP/skills profiles are ineligible; prompts, paths, MCP values, and credentials never cross wire/persistence. |
| TEST-112 | `/agent`, `/agent list`, `/agent name`, `/agent none`, and `/agent reload`. | Local command intercepts correctly; non-agent engine command behavior remains unchanged. |

**Recommendation:** If a future direct-discovery SDK path is considered, run the exact SDK/CLI/protocol acceptance probe from `02-copilot-agent-research.md` in isolation. It is not a substitute for parser tests in the first release.

## Mobile-tool scenarios

| ID | Scenario | Expected result |
| --- | --- | --- |
| TEST-301 | Open/close terminal overlay on mobile. | Chat stays mounted; terminal instance/tab/PTY survives presentation changes. |
| TEST-302 | Mobile terminal reconnect, tab switch, queued early input, and overlay close/reopen. | Same lifecycle guarantees as desktop; no duplicate PTY or lost active tab. |
| TEST-303 | Keyboard open/close, visual viewport resize/scroll, orientation change, and safe-area viewport. | Coalesced post-layout fit with nonzero dimensions; usable input and terminal content. |
| TEST-401 | Open file overlay, expand tree, preview file, open tabs, close preview, close/reopen overlay. | Tree, preview, tabs, and scroll state remain as defined; chat remains unchanged. |
| TEST-402 | Browser back and close controls at tree and preview depth. | Back closes preview before overlay; tagged overlay history does not navigate away from chat. |
| TEST-403 | Close/reopen same root and A-to-B project/root switch with delayed A Git check/subscription/event. | State remains after same-root reopen; exactly one current-generation watcher/root; old events cannot update or broadcast to the active explorer. |
| TEST-405 | Session switch while terminal or file overlay is open. | Overlay closes and tagged history/focus are cleaned before a different session root/tab can render. |
| TEST-404 | Desktop viewport after mobile interactions. | Desktop terminal height, file split pane, resize handles, and title controls behave exactly as before. |

## Environment and commands

**Verified fact:** The repository declares `bun run lint`, `bun run typecheck`, `bun run build`, `bun run test:unit`, `bun run test:e2e`, and `bun run test`; see `package.json`. Exact canonical environment commands and current blockers remain in `01-repository-baseline.md`.

**Decision:** Phase 2 validation sequence is:

1. Focused unit/adapter/gateway/component tests for the task being implemented.
2. `bun run lint`, `bun run typecheck`, and relevant unit selection.
3. `bun run build` followed by focused desktop and mobile Playwright specs.
4. `bun run test:unit`, `bun run test:e2e`, and the repository's appropriate combined validation.
5. Headless Linux smoke from a dependency-installed environment, including disconnected/reconnected terminal behavior.
6. Real iPhone smoke on current supported iOS/Safari, covering keyboard, visual viewport, safe area, back/close, terminal fit, and file navigation.

**Open question:** The repository currently has no documented device-lab/iPhone automation. The Phase 2 owner must record the exact device, iOS/Safari version, access method, and observed limitations with the manual smoke result.

## Evidence requirements and pass criteria

**Decision:** A test report must record exact SDK/CLI/runtime versions, negotiated protocol version, fixture roots, desktop/mobile viewport/device, commands, pass/fail result, console errors, and any skipped scenario. A mock-only SDK result cannot close `AGENT-901`.

**Accepted risk:** Headless Chromium cannot prove iOS visual-viewport/keyboard behavior. Failure to obtain real-iPhone evidence leaves `TERM-901` open and blocks release readiness, even if desktop and emulator suites pass.
