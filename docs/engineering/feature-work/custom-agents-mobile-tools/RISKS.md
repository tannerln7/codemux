# Custom Agents and Mobile Tools Risks
Status: Active
Owner: Co-Engineer
Last updated: 2026-07-27
Phase: 2A - Agent backend runtime preflight
Depends on: README.md
Supersedes: None

This register contains only durable project risks. Evidence and mitigations will be linked to the authoritative phase reports when available.

| ID | Status | Risk | Treatment |
| --- | --- | --- | --- |
| AGENT-901 | Open | Installed `@github/copilot-sdk` version 1.0.0 may differ from current upstream custom-agent APIs and CLI discovery behavior. | Run and record the exact SDK/CLI/protocol preflight before authorizing custom-agent implementation. |
| AGENT-902 | Open | Persisting a selected custom agent could fail on resume if its source file becomes malformed, unavailable, moved, or superseded by a higher-precedence definition. | Define explicit stale-selection validation and a recoverable deselection state. |
| MOB-901 | Open | Moving terminal or file-browser content into a mobile overlay can unmount the active component and destroy terminal, editor, or watcher state. | Require a mounting contract that preserves component instances and desktop behavior. |
| TERM-901 | Open | iOS visual viewport changes, safe areas, and keyboard animation can create terminal-fit races or an unusable viewport. | Specify visual-viewport handling and test on a real iPhone before release. |
| FILE-901 | Open | Full-screen mobile file navigation can lose tree expansion, preview history, or open-tab state during project/session changes. | Preserve state ownership in the existing file store and define explicit root-switch behavior. |
| HYGIENE-901 | Open | This checkout has no `node_modules/` or build output, blocking lint, typecheck, build, unit/E2E, and browser smoke evidence. | Treat Phase 1 validation as documentation-only and require a dependency-installed environment before Phase 2 approval or release validation. See `01-repository-baseline.md`. |
| AGENT-903 | Accepted | Current GitHub documentation conflicts on user-versus-project same-name precedence. | The first release never picks a duplicate name; it withholds it with a diagnostic. See `04-proposed-architecture.md`. |
| AGENT-904 | Open | Parsing local Markdown/YAML definitions may diverge from the Copilot CLI's undocumented edge behavior. | Use a maintained parser, strict supported subset, isolated fixtures, and explicit scope; do not claim remote/plugin/org discovery. |
| MOB-902 | Open | Browser history and visual-viewport behavior can differ between Chromium and iOS Safari. | Use tagged history state, feature-detect `visualViewport`, and require real-iPhone smoke before release readiness. |
| AGENT-905 | Accepted | First release excludes profiles declaring per-agent MCP or skills. | This avoids unreviewed external configuration/capability expansion; future support requires a dedicated trust design. |
| AGENT-906 | Open | A noninteractive custom-agent runtime probe can read or write the default Copilot data home, or remain unauthenticated, preventing reproducible lifecycle evidence and risking interference with another installation. | Require separately authorized noninteractive authentication remediation, a dedicated temporary data root and fixture root, and sanitized before/after isolation evidence before a fresh `AGENT-001` rerun. |

**Accepted risks:** `AGENT-903` (duplicate user/project precedence) and `AGENT-905` (per-agent MCP/skills exclusion) are accepted for the first release; their treatments are recorded above.
