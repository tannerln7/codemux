# Phase 2A Runtime-Preflight Evidence
Status: Blocked — Copilot authentication unavailable
Owner: Implementation Engineer
Last updated: 2026-07-27
Phase: 2A - Agent backend runtime preflight
Depends on: `00-phase-plan.md`
Supersedes: None

**Decision:** Blocked before runtime-probe execution. The lock-resolved Copilot
runtime reports unauthenticated, so `AGENT-001` is not authorized to run.

## Preflight record

### Checkout and process isolation

- **Verified runtime fact:** The checkout root is `<repo>`, not
  `<external-installation>`.
- **Source/type evidence:** `pwd -P` reported `<repo>`; initial Git state was
  `main` at `33ab411b5f6411e66ee1f5c89cecb63435225d1d`, with remote
  `origin https://github.com/tannerln7/codemux` for fetch and push.
- **Verified runtime fact:** A new local branch,
  `feat/copilot-custom-agent-preflight`, was created from that unchanged HEAD.
  Its HEAD remains `33ab411b5f6411e66ee1f5c89cecb63435225d1d`.
- **Source/type evidence:** `git switch -c
  feat/copilot-custom-agent-preflight` exited `0`. The branch did not exist
  before creation.
- **Verified runtime fact:** Safe `/proc/<pid>/cwd` and command-line sampling
  found a separate existing development process tree rooted at
  `<external-installation>` (including `bun run dev`, Electron, and its
  platform Copilot CLI). It was neither inspected beyond cwd/command evidence
  nor modified, restarted, or interrupted.
- **Source/type evidence:** The process sample was read-only. No process
  rooted at `<external-installation>` was signalled or otherwise acted upon.
- **Verified runtime fact:** Before this preflight, the working tree already
  contained modifications to seven Phase 1/feature-work documentation files
  and an untracked `phase-02-agent-backend/` directory. The lockfile and both
  manifests were clean.
- **Source/type evidence:** `git status --short --branch`, `git diff --
  bun.lock package.json website/package.json`, and tracked-file checks were
  captured before switching branches. Those pre-existing documentation changes
  were preserved.

### Locked dependency and runtime identity

- **Verified runtime fact:** Bun `1.3.14` documents
  `--frozen-lockfile` as “Disallow changes to lockfile.”
- **Source/type evidence:** `bun --version` and `bun install --help` (exit
  `0`).
- **Verified runtime fact:** The locked install command was `bun install
  --frozen-lockfile`; it exited `0` and installed 710 packages. It did not
  rewrite a manifest or `bun.lock`.
- **Source/type evidence:** The command reported `bun install v1.3.14` and
  `710 packages installed [2.49s]`.
- **Verified runtime fact:** `bun.lock` stayed at SHA-256
  `a773f9029085da77b11b2bdbea5421f73ac78075bf62432f6544a04d35ee928c`.
  The root `package.json` and `website/package.json` stayed respectively at
  SHA-256
  `648d2d2f42ef0dcff16f0a7d1a894cabb8950e08ba38dbdf784bc279f22f7b07`
  and
  `65b605d7c64800d81847d9da35b8b6688c66b2aa8af1839ea63235b55cdad0ee`.
- **Source/type evidence:** Pre- and post-install `sha256sum` values matched;
  `git diff --exit-code -- bun.lock package.json website/package.json` exited
  `0`, and `git status --short --` for those files was empty.
- **Verified runtime fact:** Runtime platform is Linux `6.8.0-136-generic`
  on `x86_64`; Node is `v24.18.0`; resolved Electron is `40.8.3`;
  `@github/copilot-sdk` is `1.0.0`; and the installed platform package is
  `@github/copilot-linux-x64@1.0.59`.
- **Source/type evidence:** `uname -srm`, `node --version`,
  `bun pm ls`, and installed package metadata. Package declarations remain
  `electron: ^40.6.1` and `@github/copilot-sdk: 1.0.0`.
- **Verified runtime fact:** On Linux x64, CodeMux's
  `resolvePlatformCli()` selects
  `<repo>/node_modules/@github/copilot-linux-x64/copilot`; the installed
  executable is a Linux x86-64 ELF.
- **Source/type evidence:** `electron/main/engines/copilot/config.ts` builds
  `@github/copilot-${process.platform}-${process.arch}`, resolves it with
  `import.meta.resolve`, and returns the existing binary. A non-executing
  `require.resolve("@github/copilot-linux-x64")` resolved that path; `file`
  identified the executable. `electron/main/engines/copilot/index.ts` passes
  it to `RuntimeConnection.forStdio`.
- **Inference:** The above static resolver and installed package evidence
  establish the exact binary CodeMux would use for this platform. No CodeMux
  application service was started.

### Authentication gate

- **Verified runtime fact:** The installed SDK runtime started only for its
  status RPC, reported CLI version `1.0.59` and negotiated protocol version
  `3`, then stopped cleanly with zero stop errors.
- **Source/type evidence:** Sanitized exact command:
  `node --input-type=module -e '<create CopilotClient with
  RuntimeConnection.forStdio({ path: <resolved-cli>, args:
  ["--no-auto-login"] }); await client.start(); await client.getStatus();
  await client.getAuthStatus(); await client.stop()>'`. It exited `0`.
  The SDK source identifies these as `status.get` and `auth.getStatus`.
- **Verified runtime fact:** `auth.getStatus` returned
  `isAuthenticated: false`, no authentication type, and the sanitized status
  message `Not authenticated`.
- **Source/type evidence:** The status command used the installed
  `@github/copilot-sdk@1.0.0` with `--no-auto-login`, emitted no device/login
  prompt, and printed only the sanitized boolean/type/message fields. It did
  not provide a token or alter credentials.
- **Unavailable evidence:** An authenticated runtime tuple, custom-agent
  session behavior, and probe fixture results are unavailable. No probe
  source, fixture, application service, test suite, or E2E flow was created
  or run.
- **Pass/fail criterion:** `AGENT-001` may run only with a successful
  non-interactive authenticated SDK status result against this locked runtime.
- **Decision:** **Fail/block.** Authentication is unavailable; therefore the
  runtime probe is not authorized and was not executed.
- **Open question:** After a separately authorized, non-interactive
  authentication remediation, does the same locked runtime report
  `isAuthenticated: true` without exposing credentials?

## Runtime identity

- **Verified runtime fact:** Lock-resolved SDK `1.0.0` reached bundled CLI
  `1.0.59` and negotiated protocol version `3`.
- **Source/type evidence:** The non-interactive SDK status command recorded in
  the authentication gate.
- **Unavailable evidence:** No authenticated session or fixture root exists;
  the custom-agent probe was intentionally not run.

## Probe results

| Probe | Pass/fail criterion | Result | Source/type evidence |
| --- | --- | --- | --- |
| Create/list/default current | Supplied `customAgents` session lists the agent and reports default current state | Not run — authentication gate blocked execution | No probe fixture was created |
| Select/deselect/current | Selected identity is verified, then default state is restored | Not run — authentication gate blocked execution | No probe fixture was created |
| Reload | Returned list is recorded without asserting definition replacement | Not run — authentication gate blocked execution | No probe fixture was created |
| Resume | Supplied configuration and current-state behavior are verified after resume | Not run — authentication gate blocked execution | No probe fixture was created |
| Negative case | Unsupported or unknown operation is diagnosable and never silently selects another agent | Not run — authentication gate blocked execution | No probe fixture was created |
| Unsupported discovery calls | No SDK 1.0.0 global discovery call is used | Not run — authentication gate blocked execution | No probe source was created |
| Cleanup | Preflight-created dependency-install artifacts, temporary resources, and untracked probe artifacts are removed | Pass — the ignored dependency-install artifact was removed after independent review; no probe artifacts were created | `node_modules/` was confirmed ignored before removal; the exact inspected directory was removed, then absence and ignored-artifact checks were verified |

## Repository checks

- **Verified cleanup fact:** The preflight-created ignored dependency artifact
  `<repo>/node_modules` was removed after the independent review identified
  the incomplete cleanup claim. The post-removal check found no
  `node_modules/` directory and no ignored artifacts in this checkout.
- **Source/type evidence:** Before removal, `git check-ignore -v
  <repo>/node_modules` identified the repository `node_modules/` ignore rule.
  The exact inspected directory was then removed; a post-removal existence
  check and `git clean -ndX -- <repo>` produced no remaining ignored artifact.
- **Verified runtime fact:** `bun run lint` exited `0` with 553 warnings and
  zero errors; 44 warnings were potentially auto-fixable. `bun run typecheck`
  (`tsc --noEmit`) exited `0`.
- **Source/type evidence:** Both commands ran after the locked installation.
  The lint warnings are in existing application and test files; the initial
  and final status checks show no source, test, manifest, or lockfile change
  from this preflight.
- **Inference:** The warnings are pre-existing relative to this preflight, not
  introduced by the allowed documentation-only change.
- **Pass/fail criterion:** Lint and typecheck must exit `0`; both passed.

## Assessment

- **Inference:** Dependency, resolver, and static runtime compatibility are
  prepared, but the authentication gate prevents any conclusion about
  custom-agent runtime support.
- **Pass/fail criterion:** All criteria in `00-phase-plan.md` must pass on the
  recorded exact runtime tuple; mock-only results fail.
- **Open question:** Whether the exact authenticated runtime supports the
  required session-agent path remains untested.
- **Decision:** Keep `AGENT-001` blocked and do not authorize `AGENT-101`.
