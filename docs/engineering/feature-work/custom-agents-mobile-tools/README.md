# Custom Agents and Mobile Tools Feature Work
Status: Active
Owner: Co-Engineer
Last updated: 2026-07-27
Phase: 1F - Synthesis and gate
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

## Scope boundaries

**Decision:** Phase 1 created and updated planning documents only. The Phase 2 authorization boundary is `phase-01-architecture/08-phase-gate.md`; no application source changed during Phase 1.

**Open question:** Whether the installed Copilot SDK provides all required custom-agent RPCs is pending the authoritative research report.
