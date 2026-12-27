# Requirements completion register — quantum-leap-site

| Field | Value |
|---|---|
| Repository | [Souravsuvro/quantum-leap-site](https://github.com/Souravsuvro/quantum-leap-site) |
| Default branch | `master` |
| Visibility | public |
| Primary language | TypeScript |
| Last push seen | 2026-11-12 |
| Audit date | 2026-12-27 |
| Auditor | Requirements pass under the github-ops rules. Tree, README, and open PRs. Not a runtime test. |
| Source of truth | This file for scope. Existing non-boilerplate `AGENTS.md` / `CLAUDE.md` / `PLANNING.md` still win on contributor mechanics. |

## Purpose

Existing marketing/site build. Large tree, default branch `master`, Vercel project.

- **Live:** https://quantum-leap-site.vercel.app
- **Host:** Vercel.
- **Stack evidence:** TypeScript, Tailwind, config-overrides (CRA-style), `build/` checked in.

## How a human or an agent must use this file

1. Do not start work that has no requirement ID below.
2. If the task is missing, add a requirement with status `NOT_STARTED` in the same PR, before the code.
3. Do not move a requirement to `DONE` without evidence (path, test command, or URL).
4. Status values: `DONE`, `PARTIAL`, `NOT_STARTED`, `FROZEN`, `OUT_OF_SCOPE`, `OPEN`, `UNVERIFIED`.
5. `OPEN` means an existing branch or pull request already tracks it. Do not start a second solution.
6. Do not merge to the default branch unless the owner explicitly says to merge.
7. Bot branches are not product branches: `dependabot/*`, `imgbot`, `gh-pages`. Never commit product work onto them.

## Branches at audit time

Human or long-lived branches (this register is committed here):

- `master` **(default)**

Bot or publish branches (left untouched on purpose):

- `dependabot/npm_and_yarn/npm_and_yarn-c2ad79ffa4`

## Open pull requests (do not merge from a docs pass)

- #1 chore(deps): bump the npm_and_yarn group across 1 directory with 20 updates (`dependabot/npm_and_yarn/npm_and_yarn-c2ad79ffa4` → `master`)

## Register

### REQ-QL-001 — Do not re-platform

- **Status:** `PARTIAL`
- **Priority:** P0
- **Statement:** The site shall keep its current build (config-overrides, the committed tool chain). A framework migration is out of scope.
- **Rationale:** The tree is large and already deployed.
- **Acceptance:**
  - [x] `vercel.json`, `config-overrides.js`, and `src/` exist
  - [ ] README body was not a reliable feature list in the excerpt
- **Evidence:** Root tree; live URL.
- **Stop rule:** Do not migrate to Next or Vite in a cleanup. Do not commit new secrets. `.env.production` is present: do not add secrets to it.

### REQ-QL-002 — Checked-in build output

- **Status:** `PARTIAL`
- **Priority:** P1
- **Statement:** `build/` is already in the tree. Agents shall not add a second build directory or delete `build/` without a deploy check.
- **Rationale:** Deleting it can break a static deploy that expects it.
- **Acceptance:**
  - [x] `build/` exists
- **Evidence:** Root tree.
- **Stop rule:** Do not gitignore it as drive-by hygiene.

## Toolchain — what is allowed to touch this repository

These tools are connected to the owner. They are not all in scope here.

| Tool | Rule for this repo |
|---|---|
| GitHub (`github-ops`) | Source of truth. Read this register before editing. Do not merge to the default branch, force-push, delete branches, or close issues without an explicit instruction. |
| Python PEP 8 reviewer | Does not apply. Do not reformat this repo with PEP 8 or Black. |
| Vercel | In use (`vercel.json` or a known production URL). Do not add a second host. |
| Netlify | Not evidenced. Do not add Netlify beside an existing host. |
| Figma | Design reference only if a file URL is already in the repo. Do not redesign the UI from a blank file. |
| HyperFrames by HeyGen | Video only if a requirement ID in this register asks for video. |
| Metricool, Canva, Gamma | Marketing side-tools. Do not import their exports as application source, and do not put client tokens in git. |
| Whop | Not a payment rail unless a requirement names Whop. |
| ClickUp, Excalidraw, Google Drive | Notes, diagrams, and assets. They do not override this register. Do not dump Drive folders into the repo. |
| Wix | Only if this register or `wix.config.json` / `wix-blocks/` says this is a Wix app. |

If a tool is not named by a requirement, leave it alone.

## Verification note

This audit did not install dependencies, run test suites, or click through production. `DONE` means the repository already documents or contains the artifact. `PARTIAL` means the contract is written and the behavior was not re-executed. Re-check before telling a client the feature is finished.
