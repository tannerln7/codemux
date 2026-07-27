# Copilot Custom-Agent Research
Status: Complete
Owner: Co-Engineer
Last updated: 2026-07-27
Phase: 1A - Copilot research
Depends on: `../README.md`, `../STATUS.md`, `package.json`
Supersedes: None

## Scope and evidence rules

**Decision:** This report distinguishes the CodeMux-declared SDK version from current upstream behavior. It is authoritative only for the evidence retrieved on 2026-07-27; it does not authorize an SDK upgrade or application implementation.

**Verified fact:** The checkout declares the exact dependency `"@github/copilot-sdk": "1.0.0"` in [`package.json`](../../../../../package.json#L51). `node_modules/@github/copilot-sdk` is absent, so no locally installed package declaration, generated `.d.ts`, or bundled CLI could be inspected. Installed-version conclusions below are therefore based on the official `v1.0.0` source tag, not an executable artifact from this checkout.

**Recommendation:** Treat the SDK's generated RPC types as the compatibility contract. Treat documentation for the standalone CLI as product behavior evidence, but do not assume it is exposed by the pinned SDK.

## Version and evidence matrix

All web sources below were retrieved on **2026-07-27**. “Current” means the then-current upstream `main` or the newest published release visible in that source, not a dependency available to CodeMux.

| Surface | Installed declaration / source examined | Current upstream on retrieval | Material evidence and exact URL | Confidence |
| --- | --- | --- | --- | --- |
| CodeMux dependency | [`package.json`](../../../../../package.json#L51): exact `@github/copilot-sdk` `1.0.0`; package absent from `node_modules` | N/A | Local manifest inspection | High for declaration; no executable-install evidence |
| Node SDK custom-agent types | Official [`v1.0.0` `types.ts`](https://github.com/github/copilot-sdk/blob/v1.0.0/nodejs/src/types.ts) and [`client.ts`](https://github.com/github/copilot-sdk/blob/v1.0.0/nodejs/src/client.ts) | SDK changelog identifies [`v1.0.7` (2026-07-16)](https://github.com/github/copilot-sdk/releases/tag/v1.0.7); current [`types.ts`](https://github.com/github/copilot-sdk/blob/main/nodejs/src/types.ts) and [`client.ts`](https://github.com/github/copilot-sdk/blob/main/nodejs/src/client.ts) | The `v1.0.0` and current source types, plus [SDK changelog](https://github.com/github/copilot-sdk/blob/main/CHANGELOG.md) | High |
| Session-agent RPCs | Official [`v1.0.0` generated RPC](https://github.com/github/copilot-sdk/blob/v1.0.0/nodejs/src/generated/rpc.ts) and [its E2E contract test](https://github.com/github/copilot-sdk/blob/v1.0.0/nodejs/test/e2e/agent_and_compact_rpc.e2e.test.ts) | Current [`generated RPC`](https://github.com/github/copilot-sdk/blob/main/nodejs/src/generated/rpc.ts) and [E2E contract test](https://github.com/github/copilot-sdk/blob/main/nodejs/test/e2e/agent_and_compact_rpc.e2e.test.ts) | Exact JSON-RPC names, parameters, and return shapes | High |
| Discovery RPCs | `v1.0.0` generated RPC has no `agents.discover` or `agents.getDiscoveryPaths` surface | Current generated RPC adds both, marked experimental | [Current generated RPC](https://github.com/github/copilot-sdk/blob/main/nodejs/src/generated/rpc.ts) | High |
| Current SDK behavior guidance | N/A | Current SDK custom-agent guide | [Custom agents and sub-agent orchestration](https://github.com/github/copilot-sdk/blob/main/docs/features/custom-agents.md), [session persistence](https://github.com/github/copilot-sdk/blob/main/docs/features/session-persistence.md) | High for current upstream only |
| CLI custom-agent behavior | No Copilot CLI binary was installed or run | CLI changelog current through `1.0.75` (2026-07-24) | [CLI changelog](https://github.com/github/copilot-cli/blob/main/changelog.md), [create custom agents for CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli), [invoke custom agents](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/invoke-custom-agents) | High for documented/current CLI; not proof of pinned-SDK runtime behavior |
| Profile/frontmatter interoperability | N/A | GitHub Docs reference | [Custom agents configuration](https://docs.github.com/en/copilot/reference/custom-agents-configuration), [CLI feature comparison](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/comparing-cli-features) | High for documented configuration; see conflicts below |
| Trust, paths, and MCP | N/A | GitHub Docs current CLI | [CLI configuration](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/configure-copilot-cli), [CLI configuration directory](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference), [MCP servers](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers) | High |

## Material findings

### Discovery locations, traversal, precedence, and invalid definitions

**Verified fact:** Copilot CLI custom-agent profiles use the `.agent.md` extension. The CLI creation guide names the user location `~/.copilot/agents/` and project location `.github/agents/`; the configuration-directory reference describes `~/.copilot/agents/` as personal agent definitions. Organization and enterprise agents can additionally come from the appropriate `.github` or `.github-private` repository `agents/` directory. [CLI creation guide](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli), [invocation guide](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/invoke-custom-agents), [configuration-directory reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference).

**Verified fact:** CLI `1.0.11` (2026-03-23) changed discovery so “custom instructions, MCP servers, skills, and agents” are discovered at every directory level from the working directory to the Git root, expressly for monorepo support. CLI `1.0.65` (2026-06-24) says `/cd` discovers custom agents in the new directory. [CLI changelog](https://github.com/github/copilot-cli/blob/main/changelog.md).

**Strong inference:** For an interactive CLI session, nested working directories can contribute agent definitions and changing the working directory changes the candidate set. The changelog does not specify the exact ordering among duplicate nested definitions, nor whether every traversed level uses only `.github/agents`; CodeMux must not reconstruct that ordering from path order alone.

**Verified fact:** Current upstream SDK discovery has explicit global RPCs:

```ts
await client.rpc.agents.discover({
  projectPaths?: string[],
  excludeHostAgents?: boolean,
}); // Promise<{ agents: AgentInfo[] }>

await client.rpc.agents.getDiscoveryPaths({
  projectPaths?: string[],
  excludeHostAgents?: boolean,
}); // Promise<{ paths: AgentDiscoveryPath[] }>
```

`discover` says it covers user, project, plugin, and remote sources. With no `projectPaths`, it returns only user/plugin/remote-independent agents, not a project scan. `excludeHostAgents: true` omits the user directory and plugin agents for multitenant deployments. `getDiscoveryPaths` returns canonical directories in priority order, including directories not yet present; each result carries `path`, `scope` (`user` or `project`), `preferredForCreation`, and optional `projectPath`. [Current SDK RPC source](https://github.com/github/copilot-sdk/blob/main/nodejs/src/generated/rpc.ts).

**Verified fact:** These two discovery RPCs do **not** exist in the official SDK `v1.0.0` generated RPC. They are therefore unsupported API calls for the CodeMux-pinned dependency.

**Decision:** Do not call `client.rpc.agents.discover` or `client.rpc.agents.getDiscoveryPaths` while CodeMux is pinned to SDK `1.0.0`. A future SDK upgrade may enable capability-detected use of them; it must be separately verified against the shipped package and runtime protocol.

**Conflicting evidence:** Two current GitHub Docs pages disagree on a same-name user-versus-project override:

* The CLI creation and invocation guides state that a user-level agent overrides a repository-level agent.
* The configuration-directory reference states that a project-level agent takes precedence over a personal agent.

The generic configuration reference separately says filename-based deduplication uses “the lowest level configuration,” but discusses repository/organization/enterprise rather than the personal-CLI tier. No source retrieved resolves this contradiction for the exact CLI version that CodeMux will launch.

**Recommendation:** Do not implement independent user/project precedence. Preserve every source/path returned by a runtime list or discovery call, and use the runtime-selected identifier. If CodeMux must parse profiles on SDK `1.0.0`, surface duplicate names as an ambiguity/diagnostic instead of silently choosing user or repository precedence.

**Verified fact:** CLI `0.0.412` (2026-02-19) hides `user-invocable: false` definitions from the `/agents` picker. CLI `1.0.70` and `1.0.71` improved the real parse/load error surfaced for malformed custom agents, including when `--agent` selects one. The changelog also records rejection of custom-agent names that would create hidden files. [CLI changelog](https://github.com/github/copilot-cli/blob/main/changelog.md).

**Open question:** The retrieved official sources do not state whether a malformed file is excluded from a normal discovery/list result, whether it blocks sibling definitions, or which structured error a session RPC returns. They establish diagnostics for direct selection, not a safe discovery-result error contract.

**Recommendation:** Represent a saved selection as stale until the currently active runtime confirms it. On reload/resume, if a profile is missing, malformed, changed identity, or no longer user-invocable, clear selection locally and offer the default agent; preserve only a safe diagnostic string for the UI.

### Profile format, target, and user/model invocation

**Verified fact:** A profile is Markdown with YAML frontmatter and a Markdown body that supplies the prompt/instructions. `description` is required; `name` is optional and otherwise the filename provides identifier/display name. The documented prompt limit is 30,000 characters. [Configuration reference](https://docs.github.com/en/copilot/reference/custom-agents-configuration).

**Verified fact:** The documented profile properties are:

| Property | Documented behavior relevant to CodeMux |
| --- | --- |
| `name` | Optional string display name. The filename is still the deduplication key. |
| `description` | Required string describing capability/purpose. |
| `target` | `vscode` or `github-copilot`; absent means both. |
| `tools` | Comma-separated string or YAML string list. Omitted means all; `[]` means none; unrecognized names are ignored. |
| `model` | Optional model override; absent inherits the default model. |
| `user-invocable` | Defaults `true`; `false` prevents manual selection and is documented as programmatic-only. |
| `disable-model-invocation` | Defaults `false`; documented as preventing automatic context-based invocation. It takes precedence over `infer`. |
| `infer` | Retired; default `true`; `false` requires manual selection. |
| `mcp-servers` | Per-agent MCP-server object. |
| `metadata` | Arbitrary string-to-string annotations. |

[Configuration reference](https://docs.github.com/en/copilot/reference/custom-agents-configuration).

**Verified fact:** The same reference says `target` is an environment/context selector and defaults to both targets. Thus a CLI-facing candidate should have unset `target` or `target: github-copilot`; `target: vscode` is not targeted at the GitHub Copilot environment.

**Recommendation:** Filter CodeMux’s **user-selectable** list to agents whose target is absent or `github-copilot`, and whose `user-invocable` is absent/true. Keep `user-invocable: false`, `target: vscode`, invalid target values, and malformed definitions out of the picker; retain source metadata/diagnostics for troubleshooting.

**Verified fact:** The CLI supports three distinct paths: a user selects an agent with `/agent` (or `--agent` in prompt mode), asks for a named agent in a prompt, or lets Copilot infer an agent from its description. The CLI feature comparison says a custom agent with `infer` not set to `false` may be selected by the main agent as a subagent. [CLI creation guide](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli), [CLI invocation guide](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/invoke-custom-agents), [feature comparison](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/comparing-cli-features).

**Strong inference:** `user-invocable` governs direct human selection, while `infer`/`disable-model-invocation` govern automatic delegation. They are not interchangeable. A profile that is user-invocable but inference-disabled remains suitable for CodeMux’s explicit picker; a profile that is inference-enabled but not user-invocable is subagent/programmatic-only and must not appear there.

**Open question:** GitHub’s reference phrases `disable-model-invocation` in terms of Copilot cloud agent and does not publish a CLI/SDK wire-level mapping for it. Mapping `disable-model-invocation: true` to SDK `infer: false` is consistent with the documentation but is not directly verified for SDK `1.0.0`.

### SDK `CustomAgentConfig` and profile conversion

**Verified fact:** In official SDK `v1.0.0`, `CustomAgentConfig` is:

```ts
interface CustomAgentConfig {
  name: string;
  displayName?: string;
  description?: string;
  tools?: string[] | null;   // null/omitted: all tools
  prompt: string;
  mcpServers?: Record<string, MCPServerConfig>;
  infer?: boolean;           // defaults true
  skills?: string[];
  model?: string;
}
```

[`v1.0.0` type source](https://github.com/github/copilot-sdk/blob/v1.0.0/nodejs/src/types.ts).

**Verified fact:** Current upstream retains those fields and adds `reasoningEffort?: ReasoningEffort`. Its source says no per-agent effort override is sent if omitted, the backend chooses the default, and the parent-session effort is not inherited. CLI `1.0.66` (2026-06-30) says custom agents can set reasoning effort in their definitions. [Current SDK type source](https://github.com/github/copilot-sdk/blob/main/nodejs/src/types.ts), [CLI changelog](https://github.com/github/copilot-cli/blob/main/changelog.md).

**Decision:** Do not serialize or claim a per-agent `reasoningEffort` SDK override while CodeMux uses `@github/copilot-sdk` `1.0.0`; the installed tag does not declare that field. Per-agent model remains declared in `1.0.0`.

**Verified fact:** The SDK’s `createSession` and `resumeSession` forward `customAgents` and `agent` to their respective runtime requests. The SDK conversion passes ordinary agent fields through and only transforms nested `mcpServers[*].workingDirectory` to wire `cwd`. [v1.0.0 client source](https://github.com/github/copilot-sdk/blob/v1.0.0/nodejs/src/client.ts).

**Strong inference:** A safe profile-to-SDK adapter needs to: derive the required SDK `name` from a validated profile identifier/filename when the profile omits its display `name`; map the Markdown body to required `prompt`; map `mcp-servers` to `mcpServers`; normalize the documented string-or-list `tools` form to `string[]`; preserve `model`; and map only the documented/installed intersection. Profile-only `target`, `user-invocable`, `metadata`, and malformed-source diagnostics are discovery/UI metadata, not `v1.0.0` `CustomAgentConfig` fields.

**Recommendation:** Keep the parsed profile and its SDK config as separate types. Never pass arbitrary frontmatter through as an SDK config; it would conflate discovery policy with a stable session contract.

### Create, resume, select, and reload APIs

**Verified fact:** SDK `v1.0.0` accepts `customAgents` and an optional `agent` name on both `SessionConfig` and `ResumeSessionConfig`. The `agent` name must match an entry in `customAgents`; it preselects that agent at session start. [`v1.0.0` types](https://github.com/github/copilot-sdk/blob/v1.0.0/nodejs/src/types.ts), [`v1.0.0` client](https://github.com/github/copilot-sdk/blob/v1.0.0/nodejs/src/client.ts).

**Verified fact:** SDK `v1.0.0` exposes these **experimental**, session-scoped calls under `session.rpc.agent`—not `customAgent.*`:

| TypeScript call | Wire RPC | Parameters | Return behavior | `v1.0.0` availability |
| --- | --- | --- | --- | --- |
| `session.rpc.agent.list()` | `session.agent.list` | none | `{ agents: AgentInfo[] }`; E2E test confirms `[]` if no configured custom agents | Yes |
| `session.rpc.agent.getCurrent()` | `session.agent.getCurrent` | none | `{ agent?: AgentInfo \| null }`; E2E test confirms `null` when default agent is active | Yes |
| `session.rpc.agent.select({ name })` | `session.agent.select` | `{ name: string }` | `{ agent: AgentInfo }`; selects for **subsequent turns** | Yes |
| `session.rpc.agent.deselect()` | `session.agent.deselect` | none | `Promise<void>`; returns the session to default agent | Yes |
| `session.rpc.agent.reload()` | `session.agent.reload` | none | `{ agents: AgentInfo[] }`, described as refreshed definitions from disk | Yes |

[`v1.0.0` generated RPC contract](https://github.com/github/copilot-sdk/blob/v1.0.0/nodejs/src/generated/rpc.ts), [`v1.0.0` E2E test](https://github.com/github/copilot-sdk/blob/v1.0.0/nodejs/test/e2e/agent_and_compact_rpc.e2e.test.ts).

**Verified fact:** The same five session RPCs remain in current upstream. The current SDK additionally publishes experimental global `client.rpc.agents.discover()` and `client.rpc.agents.getDiscoveryPaths()`; those are not aliases for `session.rpc.agent.list()` and are unavailable in `v1.0.0`. [Current generated RPC contract](https://github.com/github/copilot-sdk/blob/main/nodejs/src/generated/rpc.ts).

**Open question:** `v1.0.0` proves that `reload()` is callable and returns agents, including agents passed through `customAgents` in its E2E test. It does not prove how a running SDK session discovers on-disk profiles initially, whether reload re-applies the current working-directory traversal, or whether it preserves/deselects an invalid current selection. The test does not cover those cases.

**Open question:** `SessionConfig.enableConfigDiscovery` in SDK `v1.0.0` is documented as discovering MCP configuration and skills (default `false`), not agent profiles. No retrieved `v1.0.0` source or guide documents it as an opt-in for CLI custom-agent traversal. Do not use it as evidence that `session.rpc.agent.list()` supplies the CLI’s complete on-disk agent set.

**Verified fact:** CLI `1.0.12` (2026-03-26) says a resumed CLI session restores the previously selected custom agent. Current SDK session-persistence documentation says `resumeSession(id, config)` accepts `customAgents` and `agent` in its resume options. [CLI changelog](https://github.com/github/copilot-cli/blob/main/changelog.md), [current SDK persistence guide](https://github.com/github/copilot-sdk/blob/main/docs/features/session-persistence.md).

**Accepted risk:** A persisted selection is not independently durable merely because the CLI restores it. File precedence, deletion, a parse failure, target filtering, or a model/tool policy change can make the restored selection unsuitable. CodeMux must validate with `getCurrent()` and the current candidate list before presenting it as active.

### Active turns, model, tools, skills, MCP, and security

**Verified fact:** `agent.select` is documented as selecting a custom agent for “subsequent turns.” The CLI steering guide says input while the agent is working is steering processed as part of the active task; it does not document an active-turn agent replacement. [SDK generated RPC](https://github.com/github/copilot-sdk/blob/v1.0.0/nodejs/src/generated/rpc.ts), [CLI steering guide](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/steer-agents).

**Decision:** Do not switch agents during an active turn. Disable/defer the picker until idle, then call `select`/`deselect` before the next user turn. Do not emulate a switch by sending a steering prompt.

**Verified fact:** SDK custom-agent `tools` limits the tools available to that agent; `null`/omitted means all session tools. CLI profile `tools: []` disables all tools, while omission or `["*"]` enables all available tools. Tool restrictions are not a permission grant: CLI trust, path, URL, and explicit deny rules still apply; `--deny-tool` overrides allow-all/allow rules. [SDK custom-agent guide](https://github.com/github/copilot-sdk/blob/main/docs/features/custom-agents.md), [configuration reference](https://docs.github.com/en/copilot/reference/custom-agents-configuration), [CLI configuration](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/configure-copilot-cli).

**Verified fact:** SDK per-agent `skills` are opt-in. When given, the skill contents are eagerly inserted into that agent’s context, resolved from session `skillDirectories`; custom subagents do not inherit parent skills. Per-agent `mcpServers` are accepted, and the SDK rewrites their `workingDirectory` field to wire `cwd`. [SDK custom-agent guide](https://github.com/github/copilot-sdk/blob/main/docs/features/custom-agents.md), [`v1.0.0` client conversion](https://github.com/github/copilot-sdk/blob/v1.0.0/nodejs/src/client.ts).

**Open question:** CLI `1.0.66` records support for per-agent reasoning effort, but the current public profile-property reference does not name a corresponding YAML key. The exact frontmatter spelling and its mapping to current SDK `reasoningEffort` were not authoritatively available. Do not parse or emit such a field without a versioned source or runtime probe.

**Recommendation:** Treat an agent’s tools, skills, MCP configuration, model, and future per-agent effort as part of the selection fingerprint. Changing any of them requires reload/selection reconciliation, not only a display-name comparison.

**Verified fact:** Current CLI trust applies to the launch directory and descendants; its path guard is heuristic rather than a guarantee. Project MCP configurations are skipped in untrusted directories. CLI `1.0.72` says command approvals no longer carry to another repository after `/cd`; CLI `1.0.69` says resuming a remote session from a different repository requires confirmation. [CLI security/configuration](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-copilot-cli), [CLI configuration](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/configure-copilot-cli), [CLI MCP guide](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers), [CLI changelog](https://github.com/github/copilot-cli/blob/main/changelog.md).

**Verified fact:** CLI `1.0.73` resolves relative links inside custom-agent instructions from the agent-file location. This makes the source path security-relevant when an agent profile moves between user, repository, or plugin locations. [CLI changelog](https://github.com/github/copilot-cli/blob/main/changelog.md).

**Recommendation:** Bind cached discovery/selection state to normalized working directory, Git root, and source path; invalidate it on repository or `/cd` equivalent changes. Do not upgrade a profile’s tool permissions, MCP server, or relative-resource access merely because its displayed name matches an earlier selection.

## Decision implications

**Decision:** The pinned SDK permits session-scoped list/select/deselect/get-current/reload and `customAgents` on both create and resume. It does **not** permit the current upstream’s standalone discovery RPCs.

**Decision:** The user-facing CodeMux picker must be explicit-selection-only: filter for target compatibility and `user-invocable !== false`; do not surface inference-only/subagent-only profiles as user choices.

**Decision:** The adapter must not use an unverified `customAgent.*` RPC namespace, unverified discovery calls, or an active-turn switch. Unsupported/ambiguous calls remain unsupported rather than being approximated by prompts.

**Recommendation:** Make agent-discovery compatibility an explicit architecture gate: either (1) upgrade to a verified SDK/runtime pair that exposes `client.rpc.agents.discover` and discovery paths, or (2) specify and test a conservative local discovery implementation, including traversal, duplicate-precedence ambiguity, symlink handling, malformed-file diagnostics, and repository trust boundaries.

**Recommendation:** Retain `AGENT-901` until a dependency-installed probe verifies the exact bundled Copilot CLI protocol. Retain `AGENT-902` until stale-selection recovery and reconciliation are included in the architecture/test plan.

## Handoff

**Outcome:** The `1.0.0` SDK supports the five session-agent RPCs and create/resume agent configuration, but not current upstream discovery RPCs; direct CLI behavior has material source-precedence and malformed-definition ambiguities.

**Sources and paths consulted:** Local `package.json`; official `github/copilot-sdk` `v1.0.0`/`main` source, docs, tests, and changelog; official `github/copilot-cli` changelog; current GitHub Docs pages cited above. `node_modules/@github/copilot-sdk` was absent.

**Verified evidence:** Exact RPC names/returns, `CustomAgentConfig` field delta, current CLI locations/traversal, user-invocable picker behavior, session restore behavior, and repository-switching security constraints are recorded above.

**Material unknowns/blockers:** Contradictory personal-versus-project precedence documentation; no `v1.0.0` on-disk discovery API; no installed runtime probe; no documented structured malformed-discovery result; no verified active-turn switching.

**Decisions requested:** Choose whether Phase 1 should require a verified SDK/runtime upgrade for discovery, or authorize a separately specified conservative local discovery strategy.

## Addendum — Current upstream discovery-to-session contract (2026-07-27)

**Verified fact:** Current upstream `client.rpc.agents.discover()` returns `Promise<ServerAgentList>`, where `ServerAgentList` contains only `agents: AgentInfo[]`. The current generated contract defines `AgentInfo` with exactly these declared fields:

| `AgentInfo` field | Meaning in the generated current SDK contract |
| --- | --- |
| `name: string` | Custom-agent identifier |
| `displayName: string` | Human-readable display name |
| `description: string` | Agent purpose |
| `path?: string` | Absolute path for a disk-based agent; absent for remote agents |
| `id: string` | Stable identifier; normally `name`, but potentially different for plugin/built-in agents |
| `source?: "user" \| "project" \| "inherited" \| "remote" \| "plugin" \| "builtin"` | Definition source |
| `userInvocable?: boolean` | Direct-user-selection eligibility; `false` means subagent-only |
| `tools?: string[]` | Empty means none; omitted inherits defaults |
| `model?: string` | Preferred model; omitted inherits outer model |
| `mcpServers?: Record<string, unknown>` | Agent MCP configuration |
| `skills?: string[]` | Preloaded skills |

The response contract has no `prompt`, `infer`, `reasoningEffort`, `target`, `metadata`, or raw profile/frontmatter/body field. It therefore does **not** provide enough typed data to reconstruct the required `CustomAgentConfig`, whose required members are `name` and `prompt`. [Current RPC contract](https://github.com/github/copilot-sdk/blob/main/nodejs/src/generated/rpc.ts), [current SDK types](https://github.com/github/copilot-sdk/blob/main/nodejs/src/types.ts).

**Verified fact:** Current `SessionConfig` and `ResumeSessionConfig` retain `customAgents?: CustomAgentConfig[]` and `agent?: string`; the type comment says `agent` “must match the `name` of one of the agents in `customAgents`.” The current client forwards `customAgents` and `agent` independently on both `session.create` and `session.resume`; it does not convert discovery results into configurations. [Current SDK types](https://github.com/github/copilot-sdk/blob/main/nodejs/src/types.ts), [current client implementation](https://github.com/github/copilot-sdk/blob/main/nodejs/src/client.ts).

**Decision:** Do not construct `CustomAgentConfig` from `AgentInfo`. Discovery metadata can drive a picker, source label, and eligibility filter, but the contract omits the required prompt and other behavior-bearing profile fields.

**Open question:** No current official SDK guide, generated type, or E2E test retrieved establishes that `createSession({ agent: discovered.name })` or `resumeSession(id, { agent: discovered.name })`, **without** a matching `customAgents` entry, selects an on-disk discovered agent. The current server-RPC E2E test verifies discovery and discovery paths only; its custom-agent selection tests use supplied `customAgents`. Accordingly, runtime discovery does not make `customAgents` unnecessary under the published SDK contract. [Current server-RPC E2E test](https://github.com/github/copilot-sdk/blob/main/nodejs/test/e2e/rpc_server.e2e.test.ts), [current custom-agent E2E test](https://github.com/github/copilot-sdk/blob/main/nodejs/test/e2e/agent_and_compact_rpc.e2e.test.ts).

**Recommendation — versioned runtime-probe acceptance criteria:** A future SDK/runtime upgrade may use direct disk-agent selection only after an isolated, automated probe records the exact SDK package version, CLI `getStatus().version`, and negotiated protocol version, then passes all of the following:

1. In an isolated `COPILOT_HOME` and fixture project, `client.rpc.agents.discover({ projectPaths: [fixtureRoot], excludeHostAgents: true })` returns the fixture profile with expected `name`, `id`, `source`, `path`, `userInvocable`, `tools`, `model`, `mcpServers`, and `skills`.
2. A newly created session with no supplied `customAgents` and `agent: discovered.name` succeeds; `session.rpc.agent.getCurrent()` returns the fixture’s expected stable identity/source/path and does not silently fall back to `null`/the default agent.
3. After disconnecting a persisted fixture session, `resumeSession(sessionId, { agent: discovered.name, ...requiredHandlers })` meets the same `getCurrent()` assertion.
4. `session.rpc.agent.reload()` after a fixture edit/delete returns a reconciled list, and CodeMux observes and safely clears any stale current selection rather than retaining the old fingerprint.
5. A negative probe using an unknown agent name and a non-user-invocable fixture fails or remains unselected in a documented, diagnosable way; the host must not silently select a different agent.

**Accepted risk:** Even a passing probe is an experimental, version-specific runtime capability rather than a `CustomAgentConfig` conversion contract. Gate it on the recorded SDK/CLI/protocol tuple and fall back to the documented explicit-`customAgents` path or disable direct selection on any version/probe mismatch.
