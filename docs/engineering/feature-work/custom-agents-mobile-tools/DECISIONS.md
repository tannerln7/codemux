# Custom Agents and Mobile Tools Decisions
Status: Active
Owner: Co-Engineer
Last updated: 2026-07-27
Phase: 1F - Synthesis and gate
Depends on: README.md
Supersedes: None

This is the sole durable decision register for the feature project. Proposed decisions remain provisional until the Phase 1 gate accepts them.

| ID | Status | Decision | Rationale |
| --- | --- | --- | --- |
| DEC-ARCH-001 | Accepted | Phase 1 is planning-only; no application source or runtime configuration may change. | The requested work authorizes only knowledge-base creation and architecture planning. |
| DEC-ARCH-002 | Accepted | Existing agent modes, custom agents, subagents, skills, and slash commands are separate concepts. | Current CodeMux uses `AgentMode` for engine operating modes; conflating selections would corrupt persistence and UI semantics. See `03-current-architecture-map.md`. |
| DEC-ARCH-003 | Accepted | Phase 2 cannot begin until `08-phase-gate.md` records a passing gate. | Prevents unverified SDK assumptions or mobile lifecycle changes from entering implementation. |
| DEC-AGENT-001 | Accepted | Use conservative local user/project profile discovery for the first release. | SDK 1.0.0 lacks global discovery and current discovery metadata cannot construct `CustomAgentConfig`; local parsing supplies required prompt/config while avoiding unverified calls. See `02-copilot-agent-research.md` and `04-proposed-architecture.md`. |
| DEC-AGENT-002 | Accepted | Treat duplicate agent names as unselectable conflicts rather than choosing user/project precedence. | Official GitHub documentation conflicts on precedence, so implicit selection is unsafe. |
| DEC-AGENT-003 | Accepted | Keep custom-agent selection independent from engine mode and persist only verified selection intent/fingerprint. | Modes, skills, subagents, and custom agents have distinct semantics and stale profile content must not persist. |
| DEC-AGENT-004 | Accepted | Disallow custom-agent selection changes during active turns. | SDK semantics cover subsequent turns only; steering is not an agent switch. |
| DEC-AGENT-005 | Accepted | Custom-agent implementation is blocked on an isolated runtime probe of the exact SDK/CLI/protocol tuple. | Source-tag types are insufficient proof for experimental RPCs. If the probe fails or is unavailable, defer the track. |
| DEC-AGENT-006 | Accepted | First-release parser-supplied agent sets are immutable for an active SDK session. | No-argument runtime reload cannot be assumed to replace parser-provided prompt/configuration. |
| DEC-AGENT-007 | Accepted | Use normalized filename key for identity and SDK selection; frontmatter `name` is display-only. | It matches documented filename deduplication and avoids ambiguous display-name selection. |
| DEC-AGENT-008 | Accepted | Defer per-agent MCP and skills; enforce path redaction and project-fingerprint consent. | Prevents unreviewed capability expansion and remote disclosure until a dedicated trust model exists. |
| DEC-MOB-001 | Accepted | Use one shared mobile overlay shell that leaves chat mounted and keeps terminal host stable. | Prevents chat/PTY state loss while retaining unchanged desktop behavior. |
| DEC-MOB-002 | Accepted | Overlay navigation uses tagged history state, accessible dialog semantics, safe-area handling, and visual-viewport updates. | Mobile browser back, focus, iOS keyboard, and viewport behavior need a single contract. |
| DEC-FILE-001 | Accepted | Same-root file explorer initialization is state-preserving and watcher operations are generation-bound. | Remount/rapid root switches otherwise erase UI state or permit an obsolete watcher. |
| DEC-FILE-002 | Accepted | Correct the FILE-503 dependency to FILE-501 only; it does not depend on AGENT-202. | File-root state and watcher generations are owned by the file store and file service, while custom-agent reconciliation is independent. This preserves the gate's independent mobile-work authorization. |
| DEC-MOB-003 | Accepted | A session switch closes an open mobile tool overlay instead of retargeting it. | Avoids wrong-session terminal/root, history, and focus state. |

**Open question:** A future direct SDK discovery-to-session path remains deferred until its exact SDK/CLI/protocol probe passes; the first release does not depend on it.
