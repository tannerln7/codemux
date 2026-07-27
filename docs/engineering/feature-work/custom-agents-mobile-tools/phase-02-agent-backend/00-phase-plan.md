# Phase 2A Agent Backend Runtime-Preflight Plan
Status: In progress
Owner: Co-Engineer
Last updated: 2026-07-27
Phase: 2A - Agent backend runtime preflight
Depends on: `../phase-01-architecture/08-phase-gate.md`, `../phase-01-architecture/02-copilot-agent-research.md`
Supersedes: None

## Authorized scope

**Decision:** Phase 2A authorizes `AGENT-001` only: an isolated,
dependency-installed runtime probe and its evidence. It does not authorize
custom-agent application implementation.

## Assignments

| Role | Assignment |
| --- | --- |
| repository-steward | Maintain this evidence package, verify paths/links/diffs, and record the gate handoff. |
| implementation-engineer | Create and execute only the isolated probe fixture; record reproducible runtime evidence. |
| reviewer | Independently assess the recorded probe evidence against the criteria below. |
| Co-Engineer | Decide the Phase 2A gate and authorize `AGENT-101` only after a passing review. |

## Runtime-probe acceptance criteria

**Pass/fail criterion:** All of the following must pass against one recorded,
lock-resolved SDK package, the bundled CLI `getStatus().version`, and the
negotiated protocol version. Mock-only evidence does not pass.

1. Record the exact package resolution, CLI version, negotiated protocol
   version, probe command, and isolated fixture roots.
2. Create a session with a supplied valid `customAgents` configuration; verify
   `list()` exposes the configured agent and `getCurrent()` reports the default
   state before selection.
3. Select the configured agent; verify `getCurrent()` reports that same agent.
   Deselect it; verify `getCurrent()` returns the default state.
4. Run `reload()` and record its returned list without claiming that it replaces
   parser-supplied definitions.
5. Persist and resume the fixture session with the supplied `customAgents`;
   verify list/select/current behavior on the resumed session.
6. Exercise an unsupported operation or unknown-agent negative case and record
   the runtime's diagnosable failure; it must not silently select another agent.
7. Verify that unsupported SDK 1.0.0 global discovery calls are not used.

## Boundaries and cleanup

**Expected repository changes:** Phase 2A may change these documentation files
and an isolated probe fixture only. A dependency install is permitted solely to
run the probe and must not change manifests or lockfiles.

**Prohibited actions:** Do not modify application source, configuration, tests,
manifests, or lockfiles; do not implement `AGENT-101` or later work; do not
upgrade dependencies; do not run application services; and do not commit, push,
merge, publish, deploy, or open a pull request.

**Pass/fail criterion:** The probe owner must remove temporary fixture roots,
temporary `COPILOT_HOME` data, generated outputs, credentials, logs containing
sensitive data, and dependency-install artifacts not already tracked before
requesting review. The evidence must state the cleanup result.

## Gate behavior

**Decision:** A complete passing runtime record and independent passing review
allow the Co-Engineer to authorize `AGENT-101`; this is the only custom-agent
implementation authorization produced by Phase 2A. A failed, incomplete, or
unavailable probe defers the custom-agent track and does not authorize
`AGENT-101`. `MOB-301` remains independently available under the Phase 1 gate.
