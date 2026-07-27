# Proposed Architecture
Status: Proposed
Owner: Co-Engineer
Last updated: 2026-07-27
Phase: 1C - Proposed architecture
Depends on: 02-copilot-agent-research.md, 03-current-architecture-map.md
Supersedes: None

## Architecture boundary

**Decision:** CodeMux will implement conservative local discovery for supported disk-based Copilot profiles while pinned to `@github/copilot-sdk` 1.0.0. It will not call unavailable global discovery RPCs and will not assume that `agent: name` selects a discovered disk profile without a matching `customAgents` configuration. The evidence is authoritative in `02-copilot-agent-research.md`.

**Decision:** Before any custom-agent application code is authorized, an isolated dependency-installed runtime preflight must prove the exact lock-resolved SDK, bundled CLI, and protocol support create/resume with supplied `customAgents` plus list/select/deselect/get-current/reload. A failure or unavailable probe defers custom-agent implementation; it does not authorize a source-tag-only fallback.

**Decision:** The implementation will not reproduce undocumented user/project precedence. Duplicate canonical agent names are conflicts and are withheld from selection with a safe diagnostic. This favors an explicit, secure failure over silently selecting a definition whose precedence is contradicted by current GitHub documentation.

**Accepted risk:** Organization, enterprise, plugin, and remote agent sources are deferred. The first release supports only validated user and project disk profiles and must state that scope in UI/help documentation.

## Custom-agent contract

### Ownership and normalized types

**Decision:** Copilot-only discovery, parsing, SDK conversion, and session RPC calls remain in `electron/main/engines/copilot/`. Shared types and generic gateway/UI surfaces must not inspect Copilot `engineMeta` or engine names.

Proposed shared types:

```ts
interface CustomAgentCapabilities {
  discovery: boolean;
  selection: boolean;
  reload: boolean;
  selectionWhileBusy: false;
}

interface UnifiedCustomAgent {
  id: string;
  profileKey: string;
  displayName: string;
  description: string;
  source: "user" | "project";
  sourceLabel: string;
  userInvocable: boolean;
  fingerprint: string;
  tools?: string[];
  model?: string;
  hasMcpServers: boolean;
  skills?: string[];
}

interface CustomAgentSelection {
  id: string;
  profileKey: string;
  fingerprint: string;
}
```

**Recommendation:** `EngineCapabilities` gains an optional `customAgents` capability object. Non-Copilot engines report it absent/false. Generic renderer controls render only from the capability, so future engines can implement the same normalized contract without frontend engine-name branches.

**Decision:** `UnifiedCustomAgent` carries no prompt body, raw frontmatter, absolute source path, working directory, MCP values, or credentials. `sourceLabel` is only `Personal` or a project display name. Server-only identity retains canonical paths; a SHA-256 fingerprint covers normalized execution-relevant definition, including prompt, tools, model, skills, and MCP configuration.

### Discovery, filtering, and conflicts

**Decision:** A dedicated adapter-owned discovery module scans only these canonical locations:

1. User profiles: `~/.copilot/agents/*.agent.md`.
2. Project profiles: `.github/agents/*.agent.md` at each ancestor from the normalized session working directory through the resolved Git root.

The scanner accepts regular files only, canonicalizes with `realpath`, rejects a candidate resolving outside its declared user/project boundary, and binds results to normalized working directory, Git root, source path, and file fingerprint. It does not follow arbitrary symlink escapes.

**Decision:** The parser uses a maintained YAML parser and accepts only the documented frontmatter/body shape needed by SDK 1.0.0. It requires a nonempty description and prompt body, derives the identifier from a validated filename when `name` is omitted, normalizes string-or-list tools, validates nested MCP structure, and rejects unsupported YAML tags/ambiguous object shapes. The parser never forwards arbitrary frontmatter.

**Decision:** The picker and `/agent` expose only candidates with an absent or `github-copilot` target and `user-invocable` absent/true. `user-invocable: false`, `target: vscode`, invalid definitions, invalid target values, duplicate canonical names, and malformed files are diagnostics rather than choices.

**Decision:** `profileKey` is the filename without `.agent.md`, normalized to Unicode NFC and locale-independent lowercase. It is the discovery/deduplication key and SDK `CustomAgentConfig.name`; frontmatter `name` is a display label only. `id` is an opaque hash of source scope, canonical source path, and profile key. A duplicate `profileKey` across supported sources or project ancestors produces no selectable candidate. Different profile keys may share a display label and are disambiguated with non-path source labels. The list response never exposes source paths or resolves a conflict by path ordering.

**Decision:** The parser rejects an empty/hidden key, control characters, path separators, and a key that normalizes to a collision. Fixtures cover case and NFC-equivalent Unicode collisions, same filename with different frontmatter names, different filenames with one display name, and omitted frontmatter names.

### Trust and capability policy

**Decision:** The first release does not forward per-agent `mcp-servers` or `skills`. Profiles declaring either are shown as unsupported/ineligible with a localized diagnostic. This deliberately defers execution-capable external configuration until CodeMux has a separately reviewed trust/consent model.

**Decision:** An agent `tools` list is accepted only as a restriction of the already configured session tool policy; no profile can expand permissions. An agent `model` is accepted only when it is available in the current engine model list. Selecting a project-sourced agent requires an explicit per-project-root and per-fingerprint confirmation; selection itself is the consent record, and a changed fingerprint requires confirmation again. User profiles likewise require explicit selection and are never auto-restored without runtime verification.

**Decision:** Gateway/session responses and persistence expose only opaque IDs, profile keys, fingerprints, source scope/label, and safe diagnostics. Absolute paths, prompt text, raw frontmatter, MCP values, skills content, and credentials remain adapter-private and must be redaction-tested for remote clients.

### SDK conversion and lifecycle

**Verified fact:** SDK 1.0.0 requires `CustomAgentConfig.name` and `.prompt`, while an upstream discovery `AgentInfo` omits prompt and cannot be converted safely. See `02-copilot-agent-research.md`.

**Decision:** The adapter converts each validated internal profile to the SDK 1.0.0 intersection only:

| Profile value | SDK value | Rule |
| --- | --- | --- |
| Validated identifier | `name` | Required and unique per session. |
| Display name and description | `displayName`, `description` | Optional SDK metadata. |
| Markdown body | `prompt` | Required, exact validated body. |
| Normalized tools | `tools` | Omitted/null means all; empty list means none. |
| Agent model | `model` | Agent model wins when set; session model applies otherwise. |
| Agent MCP map | None in first release | Candidate is ineligible; MCP forwarding is deferred. |
| Explicit skills | None in first release | Candidate is ineligible; skill forwarding is deferred. |
| `infer` only when verified | `infer` | Do not map `disable-model-invocation` without a versioned proof. |

`target`, `user-invocable`, `metadata`, source paths, diagnostics, and future reasoning effort are discovery/UI metadata and are never sent as SDK configuration.

**Decision:** `createSession()` and `resumeSession()` receive the complete, currently validated `customAgents` set for the session directory. `agent` is set only when persisted `id`, `profileKey`, fingerprint, and source scope reconcile. Upon activation, `session.rpc.agent.list()` and `getCurrent()` verify the runtime-selected agent. A mismatch, missing profile, malformed profile, conflict, changed fingerprint, untrusted project profile, or non-user-invocable status causes safe deselection, persisted-selection clearing, and a user-visible recovery notice.

**Decision:** Gateway operations are generic but session-scoped:

| Operation | Contract |
| --- | --- |
| `custom-agent.list` | Discover/validate candidates for session working directory; return selectable agents plus safe diagnostics and current selection. |
| `custom-agent.reload` | Rediscover and compare the complete SDK configuration set. If it differs from an active session's immutable set, return `restartRequired` and do not call a no-argument RPC as if it applied parser-supplied definitions. If unchanged, call `session.rpc.agent.reload()` and verify its list/current state. |
| `custom-agent.select` | Reject busy sessions; validate requested ID/fingerprint against a fresh candidate set; call `session.rpc.agent.select({ name })`; verify `getCurrent()`; persist selection. |
| `custom-agent.deselect` | Reject busy sessions; call `session.rpc.agent.deselect()`; verify no current agent; clear selection. |
| `custom-agent.get-current` | Return verified runtime state, not merely persisted intent. |

**Decision:** `EngineManager` owns the busy-session restriction because it owns activity tracking. The adapter must not emulate an active-turn switch through steering or ordinary prompt text. A picker action while busy is disabled with an explanatory reason; a command returns a typed busy error.

### Persistence and repository switching

**Decision:** `ConversationMeta`/session configuration stores only `CustomAgentSelection` intent and versioned fingerprint, not parsed profile content. This selection is persisted atomically with other session configuration and exposed as a typed field in session responses.

**Decision:** A running SDK session's parser-supplied agent definitions are immutable. A changed, added, or removed profile becomes available only to a newly created or freshly resumed engine session with a rebuilt configuration set; an active session receives `restartRequired`. Resume rediscovery happens before configuration is supplied to the SDK. Selection mismatch clears stored intent rather than retaining a stale or privilege-changing choice.

**Decision:** A working-directory, project, or Git-root change closes the current agent selection and invalidates cached candidates before any new configuration is built. Candidate identity includes source scope and profile key; same display text never carries a selection across trust boundaries.

**Recommendation:** Treat profile tools, model, skills, MCP configuration, path, source, and prompt as fingerprint material. This prevents a same-name replacement from inheriting selection across a trust or capability boundary.

### UI, command, and badges

**Decision:** The generic prompt toolbar gains a separate custom-agent dropdown adjacent to, but never inside, the existing mode picker. It shows current/default state, source, description, reload action, and a safe diagnostic state. It is visible only when the active engine capability enables custom agents.

**Decision:** The title bar displays separate engine, mode, and custom-agent badges. The custom-agent badge uses the verified runtime current value, is absent for the default agent, and does not replace the existing mode badge.

**Decision:** `/agent` is a CodeMux-reserved local command intercepted before generic engine command dispatch, only when the active engine supports custom agents:

| Input | Behavior |
| --- | --- |
| `/agent` or `/agent list` | Render a local candidate/current summary; do not send a model prompt. |
| `/agent <name>` | Select the unambiguous matching candidate when idle. |
| `/agent none` | Deselect when idle. |
| `/agent reload` | Rediscover and reconcile when idle. |

Unknown names, ambiguity, malformed candidates, and busy-session changes return localized, non-sensitive local errors. The command does not invoke a Copilot skill or mutate agent mode.

## Mobile tool-overlay contract

### State, mounting, navigation, and layout

**Decision:** A shared `mobileToolOverlayStore` owns `active: "terminal" | "files" | null` and opening session ID. It is presentation state only; terminal tabs remain in `TerminalPanel` and file tree/preview/open tabs remain in `fileStore`.

**Decision:** `Chat.tsx` stays mounted beneath the overlay. A single stable host for each tool changes CSS presentation between desktop panel and mobile full-screen overlay; the terminal component must never be conditionally remounted or moved between parents when the overlay opens. Desktop breakpoints and resize behavior remain unchanged.

**Decision:** The overlay uses a single z-index tier above the mobile sidebar/backdrop, focus is moved to the overlay close control on open and restored to its invoking control on close, and background scroll is locked only while mobile overlay is active. It provides `role="dialog"`, `aria-modal="true"`, labelled title, Escape close where available, and safe-area padding using `env(safe-area-inset-*)`.

**Decision:** Opening an overlay adds a tagged history state. Browser back/popstate closes only the matching open overlay without navigating away from chat. Close uses the matching history entry where possible; if a navigation entry was not created, it closes state directly. The implementation must not consume unrelated browser history.

**Decision:** The shell listens to `visualViewport.resize` and `visualViewport.scroll` where supported, with a window-resize fallback. It writes a CSS viewport-height variable and schedules one animation-frame layout notification after viewport/keyboard transitions. It must remove listeners and body styles on close/unmount.

### Mobile terminal

**Decision:** Mobile title-bar/toolbar terminal controls open the shared overlay and ensure the existing per-session tab. The overlay supplies full viewport height after safe-area and visual-viewport adjustment; terminal tabs, PTY IDs, buffered input, reconnect behavior, and session ownership do not change.

**Decision:** `TerminalPanel` accepts a presentation-layout notification or observes its stable host. It coalesces `ResizeObserver`, visual-viewport, and overlay-transition events into one `requestAnimationFrame` fit after the host has measurable dimensions. It sends a PTY resize only for changed dimensions and never calls fit while hidden/zero-sized.

**Accepted risk:** iOS keyboard and browser chrome animation behavior varies by device/version. The desktop WebGL-to-Canvas-to-DOM renderer fallback remains unchanged; real-iPhone smoke is a release gate.

### Mobile file browser

**Decision:** Mobile file controls open the shared overlay and `fileStore` panel state. The `FileExplorer` uses the same store and one root-selection lifecycle as desktop; opening/closing the overlay must not call `setRootDirectory()` unless the active session directory actually changes.

**Decision:** Mobile file navigation has explicit back hierarchy: close preview to tree before closing the overlay, preserve tree expansion/search/open tabs/preview scroll in `fileStore`, and expose a close-overlay action. `setRootDirectory()` must be idempotent for the same canonical root: it reattaches a watcher if needed but never clears UI state. Root transitions carry a monotonically increasing generation through the file store and file service; delayed Git-root checks, subscriptions, and file events may mutate only the current generation. Desktop split-pane resize and panel behavior remain unchanged.

**Decision:** `FileExplorer` remains mounted throughout a mobile overlay transition. It may unmount only after close, because same-root initialization and watcher reattachment are idempotent; reopening the same root must restore store-owned state exactly. Tests must exercise close/reopen and delayed A-to-B watcher setup.

**Decision:** Switching sessions while either mobile overlay is open closes the overlay before selecting the new session, removes only its tagged history state, and restores focus to the new active-session control. It never silently retargets a terminal or file root to another session.

## Future compatibility

**Decision:** The generic protocol represents capabilities, normalized candidates, selection state, and local command semantics. Only engine adapters understand SDK configuration, profile files, or runtime RPC namespaces. Other engines may later opt in without frontend engine-specific conditionals.

**Open question:** A future verified SDK/runtime pair may offer direct disk-agent selection after discovery. That optimization is deferred until the five acceptance probes in `02-copilot-agent-research.md` pass for the exact SDK/CLI/protocol tuple; it does not replace the first-release local parser contract.
