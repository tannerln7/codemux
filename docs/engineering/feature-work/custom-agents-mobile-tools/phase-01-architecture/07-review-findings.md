# Phase 1 Review Findings
Status: Complete — changes required
Owner: Independent reviewer
Last updated: 2026-07-27
Phase: 1E - Independent review
Depends on: 01-repository-baseline.md, 02-copilot-agent-research.md, 03-current-architecture-map.md, 04-proposed-architecture.md, 05-implementation-task-graph.md, 06-test-strategy.md
Supersedes: None

## Review scope

This review checked the Phase 1 planning package against the cited checkout at
`f6bd74361c57479798a0c893117857063ad44703`. “Verified evidence” below is
directly supported by the cited planning document or checkout source.
“Inference” identifies the conclusion drawn from that evidence. No application
source, configuration, test, manifest, lockfile, or existing planning document
was changed by this review.

Phase 1 may pass **only after Blocker AGENT-REV-001 and all Major findings are
resolved in the planning package or explicitly accepted by the Co-Engineer with
an implementation-safe scope reduction and a recorded residual risk.** A
future implementation test result cannot retroactively make an unspecified
runtime or security contract safe.

## Material findings

### AGENT-REV-001 — Installed-runtime custom-agent contract is not a pre-gate

- **Category:** Blocker
- **Confidence:** High
- **Verified evidence:** `02-copilot-agent-research.md` records that
  `node_modules/@github/copilot-sdk` is absent and that the SDK 1.0.0
  conclusions are derived from the upstream tag, not the bundled executable
  (`Scope and evidence rules`). It retains `AGENT-901` as open and identifies
  the exact SDK/CLI/protocol runtime probe as necessary. In contrast,
  `05-implementation-task-graph.md` places that probe only in `HYGIENE-601`,
  after all feature tasks, while `AGENT-103` specifies mocked SDK contract
  tests. `04-proposed-architecture.md` makes experimental 1.0.0
  `session.rpc.agent.*` calls the required implementation path.
- **Impact:** The first-release architecture depends on the behavior of the
  resolved Copilot CLI protocol, not only TypeScript declarations. A mismatch
  can make create/resume, select, reload, or verification fail after
  implementation, with no specified safe capability fallback.
- **Required correction:** Add a Phase 1 gate/preflight that runs in an
  authorized dependency-installed environment before implementation approval.
  It must record the lock-resolved SDK package, `getStatus()` CLI version, and
  negotiated protocol version, and exercise 1.0.0 create/resume with supplied
  `customAgents`, list/select/deselect/get-current/reload, and an unsupported
  operation. If this cannot be run, record a decision to defer custom-agent
  selection rather than approve it on source-tag evidence alone.

### AGENT-REV-002 — Reload cannot yet update parser-supplied agent definitions

- **Category:** Major
- **Confidence:** High
- **Verified evidence:** `04-proposed-architecture.md` says the local parser
  supplies the complete `customAgents` set to `createSession()` and
  `resumeSession()`, but defines `custom-agent.reload` as rediscovery followed
  by the no-argument `session.rpc.agent.reload()`. `02-copilot-agent-research.md`
  explicitly says SDK 1.0.0 does not prove that a running session discovers
  on-disk profiles or re-applies working-directory traversal on reload; its
  documented `reload()` contract takes no replacement configuration. The same
  report states that `CustomAgentConfig` contains prompt/configuration while
  the runtime discovery information does not.
- **Impact:** After a file edit, deletion, or newly discovered agent, the
  parser’s candidate list can differ from the session’s static supplied
  configurations. A select can fail, or worse, select an old prompt/config
  under a newly fingerprinted UI candidate. This defeats the intended stale
  state and privilege-change protection.
- **Required correction:** Specify one verified refresh strategy before
  implementation: either prove, in AGENT-REV-001’s exact runtime probe, that
  reload refreshes the supplied definitions safely, or recreate/resume the
  engine session with the complete validated set and atomically reconcile the
  CodeMux-to-engine session mapping. If neither is viable, make the agent set
  immutable for a session and remove/relabel reload. Add tests for edit,
  deletion, and addition after session creation, verifying runtime prompt,
  tools, MCP, selected state, and persistence—not only `getCurrent()`.

### AGENT-REV-003 — Profile identity and duplicate policy conflicts with the documented filename key

- **Category:** Major
- **Confidence:** High
- **Verified evidence:** `02-copilot-agent-research.md` states that the
  filename remains the CLI deduplication key, even when frontmatter `name` is
  present. `04-proposed-architecture.md` instead withholds a “duplicate
  canonical agent name,” derives an identifier from the filename only when
  `name` is omitted, and requires the resulting SDK `name` to be unique. It
  never defines canonicalization, the relationship between filename key,
  display name, SDK selection name, and persisted `id`, or collision handling
  when those differ. `05-implementation-task-graph.md` and
  `06-test-strategy.md` request generic duplicate-name tests only.
- **Impact:** Same-filename definitions from different scopes can evade the
  intended conflict rule when their display names differ, while different
  filenames with the same explicit name can produce an invalid or
  nondeterministic `customAgents` set. The user/project precedence safeguard
  therefore does not cover the documented deduplication behavior.
- **Required correction:** Define a single normalized filename-based profile
  key, a separate display label, and a session-unique SDK selection identifier.
  Persist an unambiguous composite identity rather than an unspecified
  “canonical name.” State exactly how case and Unicode normalization are
  treated. Expand fixtures to cover same filename/different frontmatter name
  across user/project and ancestor roots, different filenames/same explicit
  name, omitted names, and selection/resume of each non-conflicting case.

### AGENT-REV-004 — Trust, capability escalation, and remote-path disclosure have no enforceable policy

- **Category:** Major
- **Confidence:** High for the missing contract; Medium for the resulting
  exposure because it depends on deployment and runtime behavior.
- **Verified evidence:** `04-proposed-architecture.md` forwards validated
  `mcpServers` and skills into `CustomAgentConfig`, exposes `sourcePath` and
  `workingDirectory` in `UnifiedCustomAgent`, and persists `sourcePath` in
  `CustomAgentSelection`. Its conflict diagnostics also include source paths.
  `05-implementation-task-graph.md` limits parser security coverage to an
  invalid MCP map and symlink escape; `06-test-strategy.md` has no trust,
  capability-consent, path-redaction, or remote-client scenario.
  `02-copilot-agent-research.md` records that tools, skills, MCP, and relative
  resources are execution-relevant, and that CLI trust/project-MCP behavior is
  repository-sensitive. The current gateway is reachable by remote browser
  clients (`src/lib/gateway-client.ts`, `GatewayClient.connect`) and routes
  authenticated requests (`electron/main/gateway/ws-server.ts`,
  `GatewayServer.handleConnection`).
- **Impact:** **Inference:** selecting a repository profile can add
  execution-capable MCP/skill configuration without a documented CodeMux trust
  decision. Absolute user profile paths and host working directories can also
  be sent to a remote authenticated renderer despite the planned
  “source-safe” diagnostics. Structural YAML validation and fingerprints do
  not authorize an initial capability grant or prevent that disclosure.
- **Required correction:** Establish an adapter-owned trust policy before
  forwarding skills/MCP: at minimum define trusted-root requirements,
  explicit consent/review for an agent that expands tools, skills, or MCP,
  allowed path/URL/command semantics, and behavior after a repository switch.
  Prefer deferring per-agent MCP/skills from the first release if that policy
  cannot be verified. Split server-only source paths from wire-safe source
  labels/opaque IDs, and add gateway tests proving remote responses and
  persisted session responses contain no absolute profile path, prompt,
  frontmatter, MCP values, or credentials.

### FILE-REV-001 — The proposed file-overlay retention contract contradicts the current remount and watcher behavior

- **Category:** Major
- **Confidence:** High
- **Verified evidence:** `src/components/FileExplorer.tsx` calls
  `setRootDirectory(dir)` whenever it mounts/current-session directory is
  observed and unwatches the current root on unmount. `src/stores/file.ts`,
  `setRootDirectory()`, clears directories, preview, open tabs, search,
  caches, and in-flight work even when the requested directory equals the
  current root. `electron/main/services/file-service.ts`, `watchDirectory()`,
  starts its Git-root check asynchronously after `unwatchAll()`; a later root
  switch can therefore allow a delayed earlier callback to call
  `startWatcher()` after the newer request. `04-proposed-architecture.md`
  permits FileExplorer to unmount on close while promising retained state and
  requires one root lifecycle. `05-implementation-task-graph.md` requires
  exactly one watcher/root, but does not specify an idempotent same-root
  operation or cancellation/generation rule.
- **Impact:** Closing/reopening an overlay that unmounts FileExplorer will
  erase the very tree, preview, tab, search, and scroll state the design
  promises to preserve. Rapid A→B root changes can leave an old watcher
  subscribed and broadcasting old-root events, violating the one-watcher
  contract.
- **Required correction:** Choose and document one lifecycle: keep
  FileExplorer mounted for all overlay presentation transitions, or make
  same-root initialization a no-op and separate watcher attachment from state
  reset. Add a root generation/cancellation check to both the store and file
  service so delayed Git checks/subscriptions cannot install an obsolete
  watcher. Add focused tests for close/reopen of the same root and A→B with a
  delayed A Git check/subscription, asserting retained UI state, one watcher,
  and no stale event mutation or broadcast.

### MOB-REV-001 — Active-session changes while an overlay is open are unspecified

- **Category:** Minor
- **Confidence:** High
- **Verified evidence:** `04-proposed-architecture.md` gives the overlay an
  opening session ID, but does not state what happens if the current session
  changes. The mounted `TerminalPanel` is driven by its current `sessionId`
  prop and selects tabs by that prop (`src/components/TerminalPanel.tsx`).
  The file explorer similarly derives its root from the current session
  (`src/components/FileExplorer.tsx`). `06-test-strategy.md` tests a
  file-root switch but not a terminal overlay session switch, focus restore,
  or history behavior during that transition.
- **Impact:** **Inference:** an open overlay can silently change the displayed
  terminal/file root, restore focus to a control from the wrong session, or
  leave a tagged history entry describing a different tool/session.
- **Required correction:** Define whether a session switch closes the overlay,
  pins it to the opening session, or atomically retargets it. Include overlay
  history/focus cleanup in that contract and test terminal and file behavior
  for a session switch while open.

### DOC-REV-001 — Planning status metadata is internally stale

- **Category:** Minor
- **Confidence:** High
- **Verified evidence:** `STATUS.md` marks 1A–1D complete and 1E in progress,
  but its “Current next actions” still asks to receive/complete work now
  present in `02-copilot-agent-research.md` and
  `03-current-architecture-map.md`. `DECISIONS.md`, `RISKS.md`, and
  `GLOSSARY.md` retain `Phase: 0 - Workspace bootstrap` headers despite
  carrying Phase 1 decisions and terminology.
- **Impact:** The authoritative planning index can direct synthesis or a gate
  reviewer to already-completed work and obscures the state of unresolved
  Phase 1 risks.
- **Required correction:** During 1F, synchronize status headers, next
  actions, and risk/decision references with the review disposition and the
  eventual gate. Do not mark Phase 1 passed while AGENT-901 or the findings
  above are merely implied rather than dispositioned.

## Validation gaps

- **Blocker — runtime evidence:** No dependency-installed, exact
  SDK/CLI/protocol probe proves the 1.0.0 session-agent path
  (AGENT-REV-001).
- **Major — lifecycle fixtures:** The planned adapter tests do not demonstrate
  definition replacement after creation, or filename-key versus display-name
  collision behavior (AGENT-REV-002 and AGENT-REV-003).
- **Major — security tests:** No planned test verifies trusted/untrusted
  profile behavior, MCP/skill capability consent, or redaction of host paths
  from remote gateway/session responses (AGENT-REV-004).
- **Major — file lifecycle tests:** `TEST-401`/`TEST-403` do not explicitly
  cover FileExplorer remount of the same root or delayed watcher setup for an
  obsolete root (FILE-REV-001).

The planned desktop/mobile E2E matrix and real-iPhone release smoke remain
appropriate; their current absence is already accurately recorded as a
release-readiness limitation rather than a new Phase 1 finding.

## Residual risk

Even after the corrections, current upstream discovery remains distinct from
the pinned SDK 1.0.0 contract; organization, enterprise, plugin, and remote
sources should stay out of scope unless independently specified and probed.
Real iPhone/Safari keyboard and visual-viewport behavior cannot be established
from this dependency-free checkout and remains a release gate as documented in
`RISKS.md` and `06-test-strategy.md`.

## Verdict

**Changes required.** The package accurately identifies many uncertainties,
but it does not yet turn the installed-runtime dependency, dynamic reload,
filename-key semantics, capability trust, or file remount/watcher lifecycle
into implementable and testable contracts.

## Handoff

- **Outcome:** Phase 1 cannot pass yet; resolve or formally accept
  AGENT-REV-001 through FILE-REV-001 before the phase gate.
- **Paths consulted/changed:** Consulted the Phase 1 package, registers,
  `package.json`, Copilot adapter/config, gateway, file service/store/explorer,
  terminal panel, Chat page, Playwright configuration, and relevant E2E/CI
  files. Changed only this report.
- **Evidence:** Checkout source tracing plus the planning package’s cited
  SDK-1.0.0/current-upstream research; no dependencies, application build, or
  browser tests were run.
- **Material unknowns:** Exact bundled SDK/CLI/protocol behavior, dynamic
  reload of parser-supplied agents, final MCP/skill trust behavior, and
  real-iPhone viewport behavior.
- **Required Co-Engineer decisions:** Require the pre-gate runtime probe or
  defer custom agents; choose the dynamic refresh and filename-identity
  contracts; choose MCP/skills trust and path-redaction scope; choose the
  FileExplorer/watcher lifecycle and overlay session-switch behavior.
