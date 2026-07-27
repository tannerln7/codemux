# Repository Baseline
Status: Complete
Owner: Co-Engineer
Last updated: 2026-07-27
Phase: 0/1 - Repository baseline
Depends on: None
Supersedes: None

## Scope and evidence standard

**Verified fact:** This planning-only baseline covers `/srv/dev/repos/codemux` at the inspected `main` HEAD, `f6bd74361c57479798a0c893117857063ad44703`. No application source, configuration, tests, manifests, lockfiles, or existing planning files were edited by this report.

**Verified fact:** Claims marked **Verified fact** come from the cited checkout files or commands below. **Strong inference** is a conclusion from those facts. **Recommendation** and **Open question** are not implementation authorization.

## Repository identity and hygiene

**Verified fact:** `git rev-parse --show-toplevel` returned `/srv/dev/repos/codemux`. The checked-out branch is `main`, tracking `origin/main`, with no ahead/behind commits. `HEAD` is `f6bd74361c57479798a0c893117857063ad44703` (`fix(homebrew): use symbol form for depends_on macos to silence deprecation warning (#162)`, authored 2026-06-29T00:51:45+08:00).

**Verified fact:** The only configured remote is:

```text
origin https://github.com/tannerln7/codemux (fetch)
origin https://github.com/tannerln7/codemux (push)
```

GitHub reports that `tannerln7/codemux` is a fork whose parent and source are `realDuang/codemux`; no local `upstream` remote is configured. `package.json` also declares the upstream repository URL as `https://github.com/realDuang/codemux.git`.

**Verified fact:** The tree was not clean before this work. The initial status was `?? docs/engineering/`; its initially observed files were:

- `docs/engineering/feature-work/custom-agents-mobile-tools/README.md`
- `docs/engineering/feature-work/custom-agents-mobile-tools/STATUS.md`
- `docs/engineering/feature-work/custom-agents-mobile-tools/RISKS.md`
- `docs/engineering/feature-work/custom-agents-mobile-tools/GLOSSARY.md`

During the investigation, the separately authored untracked file `docs/engineering/feature-work/custom-agents-mobile-tools/phase-01-architecture/03-current-architecture-map.md` appeared. It was not created or modified by this report. The final status remains `?? docs/engineering/`; all of those files plus this report are untracked, and no tracked-file diff was present.

**Verified fact:** No CodeMux service for this checkout was started or left running. Ports 8233, 4200, 4096–4098 were occupied by a separate process rooted at `/home/tannerln7/codemux`; it was not touched.

## Toolchain and package baseline

**Verified fact:** `package.json` identifies CodeMux `1.7.1`, ESM (`"type": "module"`), and Bun scripts. `bun.lock` has `lockfileVersion: 1` and `configVersion: 1`.

**Verified fact:** Manifest-declared core versions include Electron `^40.6.1`, electron-vite `^3.1.0`, Solid `^1.8.0`, TypeScript `^5.3.0`, Vite `^6.4.2`, Vitest `^4.0.18`, Playwright `^1.58.2`, ESLint `^10.1.0`, `@github/copilot-sdk` `1.0.0`, and xterm `^6.0.0`. The lockfile resolves, among other packages, Copilot SDK `1.0.0` and Claude Agent SDK `0.2.137`.

**Verified fact:** Safely queried executable versions were Node `v24.18.0`, Bun `1.3.14`, npm/npx `11.16.0`, Git `2.43.0`, GitHub CLI `2.96.0`, and global `playwright-cli` `0.1.17`.

**Verified fact:** This checkout has neither `node_modules/` nor `out/`. Therefore the manifest and lockfile describe intended dependencies, but dependencies are not installed locally. `bun pm ls --depth 0` printed a lock-derived package listing; direct filesystem checks confirmed the absence of its reported package paths and `.bin` executables.

**Open question:** The project documents no pinned Bun runtime version: CI uses `bun-version: latest` in `.github/workflows/ci.yml`, while the present host has Bun 1.3.14. Phase implementation should set a supported-version policy if reproducibility becomes a requirement.

## Current commands

**Verified fact:** `package.json` defines the canonical commands:

| Purpose | Command | Baseline status |
| --- | --- | --- |
| Electron development | `bun run dev` | Unrun; requires local dependencies. |
| Isolated development | `bun run dev:isolated` | Unrun; requires local dependencies. |
| Standalone web startup | `bun run start` | Unrun; it also requires the OpenCode CLI and writes an ignored `.auth-code`; not appropriate without dependencies. |
| Managed headless server | `bun run server:dev` | Unrun; `scripts/server-dev.sh` requires `node_modules`, `xvfb-run`, and `dbus-run-session`. |
| Lint | `bun run lint` | Ran; failed before linting because `eslint` was absent (exit 127). |
| Type check | `bun run typecheck` | Ran; failed because `bun-types` and `vite/client` type definitions were absent (exit 1). |
| Build | `bun run build` | Ran; failed before building because `electron-vite` was absent (exit 127). |
| Unit tests | `bun run test:unit` | Unrun; `vitest` is unavailable without dependencies. |
| E2E tests | `bun run test:e2e` | Unrun; its build prerequisite cannot run without dependencies. |
| Combined tests | `bun run test` | Unrun; same missing dependencies. |

**Verified fact:** CI confirms `bun run lint`, `bun run typecheck`, `bun run build`, `bun run test:unit` (with coverage on Linux), `bun run test:e2e`, and `bun run test:web-api` as its relevant validation surface; see `.github/workflows/ci.yml`. `playwright.config.ts` runs `tests/e2e/specs`, starts/stops its mock server through `tests/e2e/global-setup.ts` and `global-teardown.ts`, and uses a Chromium project plus a Pixel 5 `mobile-chrome` project limited to `remote-auth.spec.ts`.

## Current terminal behavior

**Verified fact:** The desktop terminal entry control is in `src/pages/Chat.tsx`'s title-bar render and invokes `handleToggleTerminal()` → `toggleTerminal(sessionStore.current)`. Its `hidden md:inline-flex` class removes that entry point below Tailwind's `md` breakpoint.

**Verified fact:** `src/stores/terminal.ts` owns only `terminalStore.openBySession` and the global `terminalHeight` (default 250, minimum 120, maximum 70% of `window.innerHeight`). `toggleTerminal`, `openTerminal`, `closeTerminal`, `newTerminalTab`, `closeActiveTerminalTab`, and `switchTerminalTab` delegate tab actions through `registerTerminalActions`.

**Verified fact:** `src/pages/Chat.tsx` always renders `TerminalPanel`; its enclosing panel becomes `display: none` and zero-height when the current session is closed. `src/components/TerminalPanel.tsx` owns the xterm instances and tab list, creates PTYs through `gateway.createTerminal`, writes/resizes/destroys them through `gateway`, buffers early keystrokes, retries startup on gateway reconnect, and runs `fitTab()` after visibility changes. Its `ResizeObserver` delays fits by 50 ms; `fitTab()` calls `gateway.resizeTerminal`.

**Strong inference:** Hiding the existing terminal preserves the component instance while it remains mounted, but a mobile full-screen implementation must retain that mounting relationship rather than conditionally replacing the terminal with a separate tree.

## Current file-browser behavior

**Verified fact:** The desktop title-bar file control in `src/pages/Chat.tsx` invokes `src/stores/file.ts`'s `togglePanel()` and is also `hidden md:inline-flex`. When `fileStore.panelOpen` is true, Chat conditionally mounts a `hidden md:flex` panel with `aria-label="File explorer"`, a horizontal `ResizeHandle`, and lazy `FileExplorer`.

**Verified fact:** `src/stores/file.ts`'s `FileStoreState` owns persisted panel width/tree width/tab selection, root directory, tree expansion/loading, preview/open tabs, Git status, and search. `setRootDirectory()` unwatches the previous root, clears cache and in-flight work, resets file state, loads the new tree and Git status, then watches the new root.

**Verified fact:** `src/components/FileExplorer.tsx` renders Files/Changes selectors, search, `FileTree`, tabs, and `FilePreview`; it changes roots when the selected session directory changes and unwatches the current root on unmount. `src/components/TerminalPanel.tsx` imports `openTab` and `openPanel` from the file store for terminal file links.

**Strong inference:** Unlike the terminal, closing the file browser unmounts `FileExplorer`; presentation changes that require preservation must account for its component-local cleanup and the store's current state boundaries.

## Current mobile behavior

**Verified fact:** `src/pages/Chat.tsx` defines mobile as `window.innerWidth < 768`, updates that signal from a `resize` listener, and contains one mobile overlay pattern: an `isMobile() && isSidebarOpen()` backdrop at `z-20` plus a fixed sidebar drawer at `z-30`. It closes that drawer after session selection or creation.

**Verified fact:** Neither terminal nor file-browser controls are reachable from the current mobile Chat UI: both title-bar controls and the file panel are desktop-hidden. No mobile terminal/file-browser overlay state, safe-area rule, `visualViewport` listener, route/back behavior, or tool-specific mobile navigation appears in `src/pages/Chat.tsx`.

**Verified fact:** `tests/e2e/specs/file-explorer.spec.ts` has a mobile-viewport assertion at 375×667 that expects the desktop file toggle not to be visible. `tests/e2e/specs/remote-auth.spec.ts` is the only suite assigned to the configured Pixel 5 project and covers remote access-code/approval behavior, not mobile tools.

## Browser-smoke evidence

**Verified fact:** No representative desktop or mobile browser smoke test was run. The local test server requires built renderer files (`out/renderer`) in `tests/e2e/setup/test-server.ts`; this checkout has no `out/` and cannot execute `bun run build` because `electron-vite` is absent. The app's own starts are likewise blocked by absent project dependencies. No service was started, no browser session was opened, no route or viewport was exercised, and no console output was collected.

**Open question:** After dependencies are installed in an authorized environment, smoke the mock E2E server on desktop Chromium and Pixel 5. Record route, viewport/device, file/terminal reachability, tool-state preservation, console errors, and service cleanup. The present baseline cannot claim those checks passed.

## Planning knowledge-base validation

**Verified fact:** Existing planning documents (`README.md`, `STATUS.md`, `RISKS.md`, `GLOSSARY.md`, and `phase-01-architecture/03-current-architecture-map.md`) use the same seven-line header shape: H1 followed by `Status:`, `Owner:`, `Last updated:`, `Phase:`, `Depends on:`, and `Supersedes:`.

**Verified fact:** `README.md` declares the planning knowledge base authoritative and maps `STATUS.md`, `DECISIONS.md`, `RISKS.md`, `GLOSSARY.md`, and `phase-01-architecture/`. At validation time, `03-current-architecture-map.md` existed; `DECISIONS.md` and numbered reports `02`, `04`, `05`, `06`, `07`, and `08` did not. This report supplies `01`.

**Verified fact:** Markdown-link target validation of existing files found no syntactically linked local target missing. However, `README.md`, `STATUS.md`, and `GLOSSARY.md` use plain-code references to absent planned documents, so Markdown-link validation alone does not establish structural completeness.

**Recommendation:** Co-Engineer should create the referenced planning documents before relying on the README document map as a complete navigation contract, especially `DECISIONS.md` because README assigns it durable-decision authority.

## Commands executed

**Verified fact:** The following commands were executed from `/srv/dev/repos/codemux`; none installed packages, changed remote state, or started a service for this checkout.

| Command | Concise result |
| --- | --- |
| `git --no-pager status --short --branch; git rev-parse HEAD; git --no-pager log -1 --format='%H%n%h %s%n%an <%ae>%n%aI'; git remote -v; git rev-parse --show-toplevel; gh repo view --json nameWithOwner,isFork,parent,url` | Established branch, HEAD, remote, root, fork parent, and initial untracked `docs/engineering/`. |
| `sed -n '1,260p' package.json; node --version; bun --version; npm --version; npx --version; playwright-cli --version; git --version; gh --version; grep -nE '^(lockfileVersion|workspaces|name|version):' bun.lock` | Read scripts/manifest/lock metadata and host tool versions. |
| `find docs/engineering/feature-work/custom-agents-mobile-tools -maxdepth 4 -type f -print; find docs/engineering -type f -name '*.md' -print0 \| xargs -0 -r grep -nH -m 8 -E '^(# \|Status:\|Owner:\|Last updated:\|Phase:\|Depends on:\|Supersedes:)'` | Listed initial planning files and header convention. |
| `find src electron shared tests -maxdepth 2 -type f -print; find . -path './node_modules' -prune -o \( -name 'AGENTS.md' -o -name 'CLAUDE.md' -o -name 'CONTRIBUTING.md' -o -name '.gitignore' \) -type f -print` | Mapped source/test layout and repository guidance. |
| `bun pm ls --depth 0; find tests/e2e/specs -type f -maxdepth 2 -print; sed -n '1,160p' shared/ports.ts; ss -ltnp '( sport = :19190 or sport = :19191 or sport = :19192 or sport = :19193 )'` | Read lock-derived packages, E2E suites, ports, and found no listeners on the queried ports. |
| `git ls-tree -r --name-only HEAD -- docs/engineering/feature-work/custom-agents-mobile-tools; git ls-files --others --exclude-standard docs/engineering/feature-work/custom-agents-mobile-tools; grep -RInE '\]\([^)]*\)\|DECISIONS\.md\|phase-01-architecture\|0[1-8]-' docs/engineering/feature-work/custom-agents-mobile-tools; gh api repos/tannerln7/codemux --jq '{full_name, fork, parent: (.parent.full_name // null), source: (.source.full_name // null), default_branch}'; command -v xvfb-run; command -v dbus-run-session; command -v opencode; command -v cloudflared` | Confirmed untracked planning files, fork source, two headless prerequisites, and absent OpenCode/cloudflared paths. |
| `bun run lint` | Failed: `eslint: command not found` (127). |
| `bun run typecheck` | Failed: missing `bun-types` and `vite/client` definitions (1). |
| `bun run build` | Failed: `electron-vite: command not found` (127). |
| `ls -ld node_modules node_modules/.bin node_modules/eslint node_modules/electron-vite node_modules/typescript node_modules/bun-types node_modules/vite; find node_modules/.bin -maxdepth 1 -type l -printf '%f -> %l\n'; find out -maxdepth 3 -type f -print; find ~/.cache/ms-playwright -maxdepth 2 -type d -print; bun pm cache rm --help; ls -la .bunfig.toml bunfig.toml` | Confirmed absent project dependencies/build output; global Playwright cache exists. |
| `git --no-pager status --short --branch; git check-ignore -v node_modules out coverage test-results playwright-report .auth-code .codemux-dev; find docs/engineering/feature-work/custom-agents-mobile-tools -maxdepth 2 -type d -print` | Reconfirmed untracked docs and `.auth-code` ignore rule. |
| `git status --porcelain=v2 --branch; command -v playwright-cli; playwright-cli --version; for tool in eslint electron-vite tsc vitest playwright; do command -v "$tool"; done; ps -eo pid=,args= \| grep '[c]odemux'` | Confirmed final branch tracking, global Playwright CLI, absent local tools, and separate `/home/tannerln7/codemux` processes. |
| `ps -p 8091 -o pid=,args=; ss -ltnp '( sport = :8233 or sport = :8234 or sport = :4200 or sport = :4096 or sport = :4097 or sport = :4098 )'; test -d /srv/dev/repos/codemux/node_modules; test -d /srv/dev/repos/codemux/out; git --no-pager diff -- docs/engineering; git ls-files --others --exclude-standard docs/engineering` | Identified that listening services belong to another checkout; confirmed this checkout lacks dependencies/output and preserved untracked documentation. |
| `find docs/engineering/feature-work/custom-agents-mobile-tools -maxdepth 3 -type f -print; for p in DECISIONS.md phase-01-architecture/01-repository-baseline.md phase-01-architecture/02-copilot-agent-research.md phase-01-architecture/03-current-architecture-map.md phase-01-architecture/04-proposed-architecture.md phase-01-architecture/05-task-graph.md phase-01-architecture/06-test-plan.md phase-01-architecture/07-independent-review.md phase-01-architecture/08-phase-gate.md; do test -f "docs/engineering/feature-work/custom-agents-mobile-tools/$p"; done; python3 -c '<Markdown target validation>'; git status --short --ignored` | Checked required planning paths, found no broken Markdown-link targets, and reconfirmed hygiene. |
| `sed -n '1,12p' docs/engineering/feature-work/custom-agents-mobile-tools/phase-01-architecture/01-repository-baseline.md; python3 -c '<baseline-header and local-link validation>'; git --no-pager status --short --branch` | Final report-structure, local-link, and hygiene verification; results follow below. |

## Handoff

- **Outcome:** Phase 0/1 repository baseline completed; no application behavior was changed.
- **Paths inspected/changed:** Inspected repository configuration, workflows, E2E configuration, and the terminal/file/mobile paths cited above. Changed only `docs/engineering/feature-work/custom-agents-mobile-tools/phase-01-architecture/01-repository-baseline.md`.
- **Validation evidence:** Git/fork/planning structure verified. Lint, typecheck, and build were attempted and failed solely because this checkout has no dependencies. Unit/E2E/browser smoke tests were not run; no checks are reported as passed.
- **Blockers/unknowns:** Missing `node_modules/` and `out/` block validation and browser smoke testing. Current mobile tool behavior is source-traced only. The planning map is incomplete while its referenced reports and `DECISIONS.md` are absent.
- **Decisions requested of Co-Engineer:** Confirm the planned-document completion order and whether to add `DECISIONS.md` before Phase 1 decisions are recorded; provide an authorized dependency-installed environment before requesting browser or automated validation.
