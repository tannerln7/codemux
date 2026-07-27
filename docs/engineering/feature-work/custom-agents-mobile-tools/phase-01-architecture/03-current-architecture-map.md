# Current Architecture Map
Status: Complete
Owner: Co-Engineer
Last updated: 2026-07-27
Phase: 1B - Current architecture map
Depends on: 01-repository-baseline.md
Supersedes: None

## Scope

**Verified fact:** This report describes the checkout at `f6bd74361c57479798a0c893117857063ad44703`. It is the authoritative present-state map; proposed behavior belongs in `04-proposed-architecture.md`.

## Copilot lifecycle and gateway flow

| Concern | Current behavior | Evidence |
| --- | --- | --- |
| Adapter startup and capabilities | `CopilotSdkAdapter.getCapabilities()` advertises dynamic modes, models, image attachments, session loading/listing, enqueue, and slash commands. It has no custom-agent capability. | `electron/main/engines/copilot/index.ts`: `getCapabilities()` |
| Copilot session creation | `createSession(directory)` uses SDK `createSession()` with streaming, current model, permission/input callbacks, the CodeMux identity prompt, `enableSkills`, and `enableConfigDiscovery`; it initializes the mode to `autopilot`, stores in-memory maps, and fetches commands. | `electron/main/engines/copilot/index.ts`: `createSession`, `fetchCommands` |
| Conversation creation | `EngineManager.createSession()` first creates a CodeMux conversation, then immediately creates the engine session and persists engine session ID/meta. An engine failure deletes the orphan conversation. | `electron/main/gateway/engine-manager.ts`: `createSession`; `electron/main/services/conversation-store.ts`: `create`, `setEngineSession` |
| Resume | The adapter's `ensureActiveSession()` resumes an inactive SDK session with working directory, model, callbacks, identity prompt, skills, and config discovery. If a “not found” error occurs, it creates a replacement SDK session mapped to the existing CodeMux session ID. | `electron/main/engines/copilot/index.ts`: `ensureActiveSession` |
| Config updates | `EngineManager.updateSessionConfig()` persists mode/model/reasoning/service-tier to the conversation, then calls the active adapter. Copilot `sendMessage()` also applies changed model, reasoning, and mode before sending. | `electron/main/gateway/engine-manager.ts`: `updateSessionConfig`; `electron/main/engines/copilot/index.ts`: `sendMessage`, `setMode`, `setModel`, `setReasoningEffort` |
| Gateway flow | Renderer `gateway` methods call `GatewayClient`; `GatewayServer` routes request types to `EngineManager`; manager resolves the CodeMux conversation to an adapter/engine-session ID. Adapter events flow back through manager and WebSocket notifications. | `src/lib/gateway-api.ts`, `src/lib/gateway-client.ts`; `electron/main/gateway/ws-server.ts`: request switch and notification wiring; `electron/main/gateway/engine-manager.ts` |
| Conversation persistence | `ConversationStore` maintains a debounced index plus per-conversation message/step files with per-conversation write locks and atomic rename writes. `engineMeta` is an opaque merged record, but no selected-agent field exists. | `electron/main/services/conversation-store.ts`: `ConversationStore`, `setEngineSession`, `updateSessionConfig`, `atomicWrite` |

**Strong inference:** A custom-agent selection must be persisted as explicit session configuration or typed engine metadata, not as an in-memory adapter map, because active SDK sessions are deliberately resumable after application restart.

## Renderer session configuration and labels

**Verified fact:** `SessionInfo` contains `mode`, `modelId`, `reasoningEffort`, and `serviceTier`, but no custom-agent selection. `configStore` persists engine-level model, reasoning, service-tier, enabled/default-engine settings, not per-session custom-agent configuration. See `src/stores/session.ts` and `src/stores/config.ts`.

**Verified fact:** `Chat.tsx` derives `currentAgent()` from `EngineCapabilities.availableModes` and the selected session’s `mode`; `handleAgentChange()` writes `mode` through `handleSessionConfigChange()`. The title bar renders this same mode as the second badge. See `src/pages/Chat.tsx`: `currentAvailableModes`, `currentAgent`, `handleAgentChange`, title-bar badge.

**Verified fact:** `PromptInput` accepts `currentAgent`, `availableModes`, and `onAgentChange`; its terminology and visual treatment are mode-specific. See `src/components/PromptInput.tsx`: `PromptInputProps`, `getModeDisplayName`, `getModeColor`, `getModeAccentRing`.

**Decision:** The existing `AgentMode`/`mode` UI and badge are reserved for engine operating modes. A custom agent requires a separate normalized type, selected state, control, and badge.

## Slash-command discovery and invocation

**Verified fact:** New Copilot sessions call `fetchCommands()`, which calls `skills.ensureLoaded()`, `commands.list({ includeBuiltins, includeSkills, includeClientCommands })`, and optionally `skills.list()`. The result is a single cached `EngineCommand[]`. `listCommands()` may activate a resumed session to populate that cache. See `electron/main/engines/copilot/index.ts`: `fetchCommands`, `listCommands`.

**Verified fact:** `PromptInput` parses a leading `/`, presents matching `availableCommands`, and calls its `onCommandInvoke` callback. `Chat.tsx` routes it to `gateway.invokeCommand`. `GatewayServer` routes `COMMAND_LIST` and `COMMAND_INVOKE`; `EngineManager.invokeCommand()` persists the literal command as a user message, calls `adapter.invokeCommand()`, and otherwise falls back to a prompt. See `src/components/PromptInput.tsx`: `commandQuery`, `filteredCommands`; `src/pages/Chat.tsx`: command handlers; `electron/main/gateway/ws-server.ts`; `electron/main/gateway/engine-manager.ts`: `listCommands`, `invokeCommand`.

**Verified fact:** Copilot invokes commands through `session.rpc.commands.invoke()`, and may retry by enabling a same-named skill. Existing slash commands are therefore engine commands/skills, not session custom-agent selectors. See `electron/main/engines/copilot/index.ts`: `invokeCommand`.

## Terminology boundaries

| Term | Current CodeMux representation | Boundary |
| --- | --- | --- |
| Agent mode | `AgentMode`, `UnifiedSessionConfig.mode`, `EngineCapabilities.availableModes` | Configures operating behavior of the already selected engine session. |
| Custom agent | No normalized type, state, capability, gateway request, or UI exists. | Must not be stored in `mode` or presented as a mode. |
| Subagent | Cross-engine team/orchestration sessions are grouped by `teamId` in `SessionInfo`. | A child orchestration session is not a Copilot custom agent. |
| Skill | Copilot loads skills and merges them into cached slash commands. | A skill may provide a command; it is not a selected session agent. |
| Slash command | `EngineCommand` routed through `COMMAND_INVOKE`. | `/agent` must be handled before generic command dispatch if it is introduced as a CodeMux command. |

## Terminal lifecycle

**Verified fact:** The terminal is a gateway-routed, browser-client-owned PTY surface, not an Electron-only feature. `TerminalService` validates CWD, applies client/session limits, spawns `node-pty`, routes data and exit events by WebSocket client ID, and destroys all owner terminals on disconnect. See `electron/main/services/terminal-service.ts`: `TerminalService.create`, `write`, `resize`, `destroy`, `list`, `destroyByOwner`.

**Verified fact:** `terminalStore` owns only per-session open state and panel height. `TerminalPanel` owns xterm instances, tab lists, active tab per session, and PTY bindings; it intentionally keeps tabs mounted across session changes. `Chat.tsx` always mounts `TerminalPanel` but collapses its parent with `display: none` and zero height when closed. See `src/stores/terminal.ts`; `src/components/TerminalPanel.tsx`: `TerminalPanel`, `destroyInstance`, `fitTab`, `startPtyForTab`; `src/pages/Chat.tsx`: terminal render block.

**Verified fact:** xterm fitting uses `FitAddon`, an element `ResizeObserver` delayed by 50 ms, and `requestAnimationFrame` on visibility/active-tab changes. A fit triggers the gateway PTY resize. The panel retries PTY startup on gateway reconnect and buffers keystrokes before the PTY ID exists. See `src/components/TerminalPanel.tsx`: `fitTab`, `startPtyForTab`, `initTab`, reconnect and visibility effects.

**Verified fact:** Desktop terminal controls and title-bar button are `hidden md:inline-flex`, so the terminal has no mobile entry point. `Chat.tsx` uses `window.innerWidth < 768` for local mobile state.

## File-browser lifecycle

**Verified fact:** `fileStore` owns panel visibility, persisted widths/tab selection, one root directory, directory expansion/loading state, preview, open tabs, git status, and search. `setRootDirectory()` unwatches the old root, clears cache/in-flight state and browser state, then loads directory/git status and begins watching the new root. See `src/stores/file.ts`: `FileStoreState`, `setRootDirectory`, cache helpers.

**Verified fact:** `FileExplorer` composes `FileTree`, tabs, preview, git status, and search. `TerminalPanel` file links call `openFileTab()` and `openFilePanel()`. See `src/components/FileExplorer.tsx`, `src/components/FileTree.tsx`, `src/components/FilePreview.tsx`, `src/components/FileTabs.tsx`, and `src/components/TerminalPanel.tsx`: file-link provider.

**Verified fact:** The gateway exposes file list/read/git-status/git-diff/watch/unwatch request types. The singleton `file-service` starts at most one watcher; it only watches directories inside a Git repository and maps Parcel watcher events into a shared callback. See `electron/main/gateway/ws-server.ts`: `FILE_*` cases; `electron/main/services/file-service.ts`: `watchDirectory`, `startWatcher`, `unwatchDirectory`, `unwatchAll`.

**Verified fact:** On desktop, `Chat.tsx` conditionally mounts the file panel only when open, renders it as `hidden md:flex`, and gives it a resize handle. Therefore it is absent at mobile breakpoints and its component state is lost when the panel closes. See `src/pages/Chat.tsx`: file explorer render block.

## Responsive and mobile patterns

**Verified fact:** `Chat.tsx` has one mobile overlay pattern: a backdrop at `z-20` and a fixed sidebar drawer at `z-30`; `isMobile` is updated only from the window `resize` event. The sidebar is closed after selecting or creating a session. See `src/pages/Chat.tsx`: `isMobile`, `isSidebarOpen`, `handleResize`, mobile sidebar render.

**Verified fact:** The chat root is a fixed `h-screen` flex layout with `overflow-hidden`. The title-bar file and terminal controls are desktop-hidden. There is no shared overlay state, route/back integration, safe-area styling, `visualViewport` listener, or tool-specific mobile navigation.

**Recommendation:** Phase 2 must introduce one shared overlay shell that owns mobile presentation only. It must avoid moving the terminal component between DOM parents and must provide a deliberate state-preservation contract for the conditionally mounted file explorer.

## Existing test surface

**Verified fact:** Relevant unit coverage already exists for Copilot adapter/converters, engine manager, terminal/file stores, terminal service/profiles, and file service. Relevant paths include `tests/unit/electron/engines/copilot/index.test.ts`, `tests/unit/electron/gateway/engine-manager.test.ts`, `tests/unit/src/stores/terminal.test.ts`, `tests/unit/src/stores/file.test.ts`, `tests/unit/electron/services/terminal-service.test.ts`, and `tests/unit/electron/services/file-service.test.ts`.

**Verified fact:** `tests/e2e/specs/file-explorer.spec.ts` exercises the desktop title-bar control, file panel, tree, preview, tabs, and resize. `playwright.config.ts` defines a Pixel 5 project but restricts it to `remote-auth.spec.ts`; it does not cover terminal or file browser on mobile.

**Open question:** The practical feasibility of preserving a terminal DOM instance while presenting it full screen on iOS requires a browser/prototype check in a later implementation phase.
