# Custom Agents and Mobile Tools Feature Work
Status: Active — Phase 2A failed/blocked
Owner: Co-Engineer
Last updated: 2026-07-27
Phase: 2A - Agent backend runtime preflight
Depends on: Repository baseline
Supersedes: None

This knowledge base is the authoritative planning record for the planned CodeMux feature tracks:

1. Selecting discovered, user-invocable GitHub Copilot custom agents.
2. Rendering the terminal and file browser as full-screen mobile overlays without unmounting the chat.

**Verified fact:** This work is planning-only through Phase 1. Application source changes are not authorized.

**Recommendation:** Read `STATUS.md` before using the phase reports. Durable architecture decisions live only in `DECISIONS.md`; durable risks live only in `RISKS.md`.

## Document map

| Document | Authority |
| --- | --- |
| `STATUS.md` | Current phase, ownership, and next gate |
| `DECISIONS.md` | Accepted and proposed architecture decisions |
| `RISKS.md` | Open and accepted risks |
| `GLOSSARY.md` | Shared terminology |
| `phase-01-architecture/` | Evidence, architecture, task graph, test plan, review, and gate |
| `phase-02-agent-backend/` | Phase 2A runtime-preflight plan, evidence, review, and gate |

## Scope boundaries

**Decision:** Phase 1 created and updated planning documents only. The Phase 2 authorization boundary is `phase-01-architecture/08-phase-gate.md`; no application source changed during Phase 1.

**Open question:** Whether the exact locked SDK/CLI/protocol tuple supports the
required custom-agent RPCs remains untested. It can be reconsidered only after
separately authorized, noninteractive authentication remediation and a fresh,
isolated `AGENT-001` rerun; custom-agent application implementation remains
deferred until that rerun passes.

## Phase 2A

**Decision:** Phase 2A failed/blocked because the status-only runtime record
was unauthenticated and no custom-agent lifecycle behavior was run or passed.
It is pending separately authorized, noninteractive authentication remediation
and a fresh, isolated `AGENT-001` rerun. `AGENT-101` is not authorized.
`MOB-301` remains independently available under the Phase 1 gate. The
authoritative plan, evidence, review, and failed gate are in
[`phase-02-agent-backend/`](phase-02-agent-backend/). Phase 1 conclusions,
including the conditional custom-agent authorization in
[`phase-01-architecture/08-phase-gate.md`](phase-01-architecture/08-phase-gate.md),
remain in force.
