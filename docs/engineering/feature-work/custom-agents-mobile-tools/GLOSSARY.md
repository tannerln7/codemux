# Custom Agents and Mobile Tools Glossary
Status: Active
Owner: Co-Engineer
Last updated: 2026-07-27
Phase: 1F - Synthesis and gate
Depends on: README.md
Supersedes: None

| Term | Meaning |
| --- | --- |
| Agent mode | A CodeMux-selected operating mode such as agent, plan, or build. It is distinct from a Copilot custom agent. |
| Custom agent | A GitHub Copilot agent definition discovered from supported user or repository locations and selected for a Copilot session. |
| Subagent | An agent invoked by another agent for a bounded task; it is not the user-selected session custom agent. |
| Skill | A reusable packaged workflow or capability exposed to an agent; it is not a custom agent definition. |
| Slash command | A command discovered from the active coding engine and invoked from the chat input; it is distinct from an `/agent` selection command proposed for this feature. |
| User-invocable | A custom-agent property that permits direct user selection rather than model/inference-only invocation. Exact Copilot semantics remain subject to `02-copilot-agent-research.md`. |
| Mobile overlay | A full-screen mobile presentation layer for a tool that keeps the underlying chat route and tool state alive. |
| Terminal instance | One xterm frontend instance paired with a gateway-managed PTY. |
| File-browser state | The file-store-owned tree, preview, open-tab, directory, and git-status state. |

**Open question:** The precise terms Copilot uses for inference/model-invocable agent definitions will be normalized after external research.
