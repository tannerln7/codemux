# Phase 2A Runtime-Preflight Review Findings
Status: Complete — blocked; `AGENT-101` is not authorized
Owner: Reviewer
Last updated: 2026-07-27
Phase: 2A - Agent backend runtime preflight
Depends on: `00-phase-plan.md`, `01-runtime-preflight.md`
Supersedes: None

**Decision:** The evidence-gathering attempt is complete but blocked before the
custom-agent probe. `AGENT-001` has not passed. **The Co-Engineer must not
authorize `AGENT-101`.**

## Review record

- **Verified fact:** The current worktree changes only feature-work
  documentation. No changed application source, configuration, tests,
  manifests, or lockfiles were found. There is no probe source or fixture in
  the worktree; the only untracked Phase 2 files are the four
  `phase-02-agent-backend/` records.
- **Source/type evidence:** `git diff --name-status`, `git ls-files --others
  --exclude-standard`, and the scoped source/config diff were empty outside
  `docs/engineering/feature-work/custom-agents-mobile-tools/`. The current
  branch is at `33ab411b5f6411e66ee1f5c89cecb63435225d1d`, equal to
  `origin/main`; it has no configured upstream. `package.json` and `bun.lock`
  resolve `@github/copilot-sdk` to `1.0.0`; the installed package is also
  `1.0.0`, with `@github/copilot-linux-x64` `1.0.59`.
- **Verified fact:** The installed platform is Linux `6.8.0-136-generic`
  x86_64 with Node `v24.18.0` and Bun `1.3.14`. The installed CLI is an x86-64
  Linux ELF. CodeMux's `resolvePlatformCli()` resolves the matching
  `@github/copilot-${process.platform}-${process.arch}` package, and the
  Copilot adapter passes that path to `RuntimeConnection.forStdio`.
- **Source/type evidence:** `electron/main/engines/copilot/config.ts`,
  `electron/main/engines/copilot/index.ts`,
  `node_modules/@github/copilot-sdk/package.json`, the platform package
  metadata, `bun pm ls`, and `file` corroborate the recorded SDK/CLI/platform
  tuple. The installed SDK declares protocol constant `3`, exposes
  `customAgents` on session create/resume, and types the session-scoped
  `agent.list`, `agent.getCurrent`, `agent.select`, `agent.deselect`, and
  `agent.reload` RPCs.
- **Inference:** The resolver and installed artifacts support the static
  identity portion of the record, but cannot establish authenticated
  custom-agent behavior.
- **Unavailable evidence:** The sanitized status record is the only evidence
  of a *negotiated* protocol version `3`, CLI status `1.0.59`, and
  `isAuthenticated: false`; the review did not replay it because that would
  re-enter the authentication-sensitive runtime. No raw status output,
  authenticated session, fixture, session ID, or lifecycle output is retained.

## Documentation reconciliation

- **Verified fact:** The decision-register namespace is consistently migrated
  to `DEC-ARCH-*`, `DEC-AGENT-*`, `DEC-MOB-*`, and `DEC-FILE-*`. The task graph
  now depends on `DEC-ARCH-001`/`DEC-ARCH-002` where applicable.
- **Verified fact:** `FILE-503` depends only on `FILE-501`; the separate
  `DEC-FILE-002` rationale and both dependency-graph lines preserve its
  decoupling from `AGENT-202`. No contrary `FILE-503` dependency was found.
- **Verified fact:** Every required positive and negative custom-agent
  scenario in `01-runtime-preflight.md` is explicitly recorded as **Not run**,
  not as passing. This includes create/list/default current,
  select/deselect/current, reload, resume, the negative case, and unsupported
  discovery calls.
- **Source/type evidence:** `DECISIONS.md`,
  `phase-01-architecture/05-implementation-task-graph.md`,
  `00-phase-plan.md`, and the `Probe results` table in
  `01-runtime-preflight.md`.

## Material findings

### AGENT-REV-2A-001 — Blocker — Required authenticated lifecycle evidence is absent

- **Severity:** Blocker.
- **Confidence:** High.
- **Evidence:** `01-runtime-preflight.md` records a status-only client that
  reported unauthenticated and then stopped; it records no `createSession` or
  `resumeSession` call and no custom-agent RPC call after that result.
- **Source/type evidence:** The recorded command uses a separate stdio runtime
  with `--no-auto-login`, calls only `start`, `getStatus`, `getAuthStatus`, and
  `stop`, and records zero stop errors. The installed SDK source maps the
  status calls to `status.get` and `auth.getStatus`.
- **Unavailable evidence:** There is no authenticated result for supplied
  `customAgents`, create, list, default current state, select, deselect,
  reload, resume, or the unknown/unsupported-operation negative case.
- **Pass/fail criterion:** `00-phase-plan.md` requires every one of those
  runtime scenarios to pass against the recorded SDK/CLI/negotiated-protocol
  tuple. A static type contract or a status-only result cannot satisfy it.
- **Impact:** The exact runtime may still reject the configuration or implement
  different selection/reload/resume semantics. Authorization would violate
  `DEC-AGENT-005` and the Phase 1 gate.
- **Required correction:** After separately authorized, non-interactive
  authentication remediation, obtain a sanitized `isAuthenticated: true`
  status result without exposing credentials. Then run a new isolated
  `AGENT-001` fixture against the same lock-resolved tuple and record every
  mandatory positive and negative result, exact command, fixture roots,
  negotiated protocol, and cleanup before requesting another review.
- **Decision:** **Fail/block. `AGENT-101` is not authorized.**

### AGENT-REV-2A-002 — Blocker — Dependency-install cleanup criterion fails

- **Severity:** Blocker.
- **Confidence:** High.
- **Evidence:** `01-runtime-preflight.md` records a successful
  `bun install --frozen-lockfile` that installed 710 packages. The current
  ignored `node_modules/` directory is approximately 2.0G, and `git clean
  -ndX` identifies it as removable.
- **Source/type evidence:** The Phase 2 plan requires removal of
  dependency-install artifacts not already tracked before review. The evidence
  table instead marks cleanup as pass because no probe fixture was created;
  that does not account for the dependency-install artifact.
- **Impact:** The cleanup claim is not true under the plan's stated criterion.
  The retained artifact also prevents a clean handoff and could mask the
  provenance of a later runtime result.
- **Required correction:** The probe owner must remove the preflight-created
  ignored dependency-install artifact, then record a post-cleanup
  `git status` and ignored-artifact check. If it genuinely predates this work,
  record contemporaneous pre-install baseline evidence and explicit retention
  authorization instead. Correct the cleanup result in
  `01-runtime-preflight.md` before the next gate review.
- **Decision:** **Fail/block until cleanup is evidenced.**

### AGENT-REV-2A-003 — Major — Isolation and noninteractive acquisition evidence is incomplete

- **Severity:** Major.
- **Confidence:** High.
- **Evidence:** The lockfile and both manifests are unchanged, and the
  resolved package/CLI/platform values in the evidence agree with the current
  installed artifacts. The root package has no install lifecycle script; Bun's
  help states that `--frozen-lockfile` disallows lockfile changes and that
  dependency lifecycle scripts are not run.
- **Source/type evidence:** The status command records `--no-auto-login` and
  reports no login/device prompt. The SDK type declaration states that an
  omitted `baseDirectory` defaults the runtime's data home to `~/.copilot`;
  the recorded sanitized command does not establish a temporary
  `baseDirectory`/`COPILOT_HOME` or an isolated status-client root.
- **Unavailable evidence:** There is no pre/post hash or metadata evidence
  for user custom-agent files, no reproducible record proving that the
  external development process was untouched, and no retained registry/cache
  or noninteractive-install transcript. Current read-only inspection shows
  the external development process still running, but cannot prove its
  historical state. No private path or credential value appears in the
  feature-work diff.
- **Inference:** `--no-auto-login` prevents an interactive login path, but
  alone does not prove that the status client could not read or write the
  default Copilot home. The current record therefore cannot substantiate its
  stronger isolation/cleanup claims, even though no repository or user-agent
  modification is evidenced.
- **Required correction:** For the rerun, record a dedicated temporary data
  root and fixture root, the noninteractive controls, and sanitized before/after
  evidence that user-agent files and the external process were not changed.
  Record the install's registry/cache policy or a verified local-cache
  procedure; retain only non-secret command output and hashes.

### AGENT-REV-2A-004 — Major — Phase-status documents still direct blocked work to run

- **Severity:** Major.
- **Confidence:** High.
- **Evidence:** `01-runtime-preflight.md` says authentication blocks
  `AGENT-001` and says not to authorize `AGENT-101`. In contrast, `README.md`
  and `STATUS.md` describe Phase 2A as in progress and list executing the
  scoped probe as the next action; `03-phase-gate.md` remains wholly pending.
- **Impact:** A reader can mistake the blocked preflight for an executable
  next step rather than an authentication-remediation hold, undermining the
  hard Phase 1 authorization boundary.
- **Required correction:** Within the authorized documentation scope, the
  Co-Engineer must reconcile `README.md`, `STATUS.md`, and
  `03-phase-gate.md` to state “blocked pending separately authorized
  authentication remediation and cleanup,” retain the independent mobile
  authorization, and state that `AGENT-101` is not authorized. Do not change
  the correct DEC namespace or the `FILE-503` decoupling.

## Validation gaps

- **Unavailable evidence:** No authenticated, isolated runtime probe covers
  any mandatory custom-agent lifecycle or negative scenario.
- **Unavailable evidence:** No post-cleanup proof establishes removal (or
  authorized pre-existence) of the ignored dependency-install artifact.
- **Unavailable evidence:** No before/after isolation record can prove user
  custom agents and the external installation/process were unchanged. The
  review found no leaked private paths or secrets in the feature-work diff, but
  that does not replace the missing mutation evidence.

## Residual risk

- **Accepted risk:** No runtime-support risk is accepted for authorization.
  Static SDK types show that the intended methods exist, but experimental
  session RPC typing is not runtime proof.
- **Question:** After authorized authentication remediation, does the exact
  locked SDK `1.0.0` / CLI `1.0.59` / negotiated protocol `3` tuple complete
  the required lifecycle without selecting an unintended default or treating
  reload as parser-definition replacement?

## Verdict

**Changes required.** `AGENT-101` cannot be authorized.

## Handoff

- **Outcome:** Phase 2A is blocked; the status-only attempt did not pass
  `AGENT-001`.
- **Paths consulted/changed:** Consulted the Phase 1 gate/research/task graph,
  Phase 2 plan/evidence/gate, decision register, package/lockfile, Copilot
  resolver, installed SDK/CLI types, and Git state. Changed only this review
  record: `phase-02-agent-backend/02-review-findings.md`.
- **Evidence:** Static lock/package/resolver evidence corroborates the recorded
  SDK `1.0.0`, CLI `1.0.59`, Linux x64, and protocol-constant `3` tuple; no
  positive or negative custom-agent result was run.
- **Blockers/unknowns:** Authentication prevented the lifecycle probe; the
  ignored dependency-install artifact remains; isolated home/process
  non-mutation evidence is incomplete.
- **Required Co-Engineer decision:** Keep `AGENT-101` unauthorized. Require
  documented cleanup and separately authorized noninteractive authentication
  remediation, then authorize only a fresh isolated `AGENT-001` rerun and
  independent re-review.
