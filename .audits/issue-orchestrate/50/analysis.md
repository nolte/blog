---
artifact-type: issue-orchestration-analysis
repo: "nolte/blog"
issue: "50"
classification: "infra"
secondary-classes: ["docs"]
route: "direct"
status: approved
created: "2026-12-18"
---

# Issue Orchestration — Pre-analysis

## Issue metadata

- **Repository**: nolte/blog
- **Issue**: #50 — ci: let Renovate update the Node.js version in workflows
- **URL**: https://github.com/nolte/blog/issues/50
- **Labels**: enhancement, cicd, dependencies
- **Linked items**: #48 (Astro 7, raised Node 22 → 24 by hand), Dependency Dashboard #32
- **Prior art checked**: no open PR references #50 (`gh pr list --search`); no `project/features/` or roadmap item; no requirement artefact under `project/requirements/`.
- **Working copy**: /home/nolte/repos/.worktrees/blog/node-version-file; detect=200 (no `worktree:add` task); created via fallback `git worktree add -b chore/node-version-file … origin/develop` (base f14e2da); ignore check on this path: not ignored.
- **Trust**: issue author `nolte` (repository owner, trusted); no comments.

## Classification

- **Primary class**: infra
- **Secondary class(es)**: docs
- **Rationale**: Dependency-update tooling for the CI/deploy runtime; no failing run, so no hand-off to `workflow-health-triage`.
- **Asserted cause verified**: refuted in part. The issue says Renovate "never proposed an update". Measured:
  - The `github-actions` manager does extract `node-version` of `actions/setup-node` (Renovate source `manager/github-actions/known-actions`: depName `node`, datasource github-releases `actions/node-versions`, node versioning). Dependency Dashboard #32 lists `node 24` three times today.
  - Dashboard edit history (GraphQL `userContentEdits`, 43 edits on 2026-12-18): from 08:58Z to 16:07:19Z it listed `node 22 → [Updates: 26]` with branch `renovate/node-26.x`, first under "Pending Approval", then "Rate-Limited". From 16:07:52Z on, the update offer is gone; that is right after #38 (16:06Z) switched the preset from gh-plumbing `v1.1.19` (`config:base`) to `v2.4.0` (`config:recommended`). Today `node 24` shows no update although Node 26 is LTS since 2026-10-28 (Renovate `data/node-js-schedule`).
  - Why the offer vanished under v2 is **unestablished**: settling it needs the Mend run log or a token-authenticated local dry-run of the github-actions lookup (the unauthenticated run skips it with `github-token-required`).
  - Measured alternative: a local `renovate@45.43.1 --platform=local --dry-run=lookup` with the gh-plumbing v2.4.0 preset inlined and `.nvmrc` = `24` yields depName `node`, datasource `node-version`, newValue `26`, updateType `major` via the `nvm` manager (no token needed).

## Scope

- **In scope**: single source of truth `.nvmrc`; `actions/setup-node` in `ci.yml` (lint, build) and `deploy.yml` reads it via `node-version-file`; README documents where the Node version lives and who bumps it.
- **Out of scope**: upstream regex manager in `nolte/gh-plumbing` (approach 3); root-causing the vanished github-actions offer (moot once no `node-version:` input remains); `engines.node` in `package.json` (optional in the issue; Renovate's npm manager would start proposing engine-range changes — separate decision); stale "Astro 5" wording in README/CLAUDE.md (noted as finding).

## Route

- **Decision**: direct
- **Rationale**: one outcome, one PR strand, no roadmap item.

## Work packages

### P1 — `.nvmrc` as single source of truth

- **Problem statement**: three workflow jobs each pin `node-version: 24`; drift is possible and the bump path runs through an extraction that currently offers nothing.
- **Acceptance criteria**: `.nvmrc` holds `24`; `ci.yml` (both jobs) and `deploy.yml` use `node-version-file: .nvmrc` and no `node-version:` remains (`grep -rn 'node-version:' .github/workflows` empty); CI green on the PR; `node-version-file` resolution visible in the setup-node step log.
- **Touched files / artifacts**: `.nvmrc`, `.github/workflows/ci.yml`, `.github/workflows/deploy.yml`
- **Specialist**: no matching specialised agent — generalist remediation (`cicd-pipeline-design` scopes whole-pipeline design; `renovate-config-author` scopes Renovate config, which this package doesn't change)
- **Depends on**: none

### P2 — Document the approach

- **Problem statement**: AC3 requires the chosen approach to be documented.
- **Acceptance criteria**: README "Local development" names `.nvmrc` as the Node version source for local, CI and deploy, and that Renovate's `nvm` manager bumps it.
- **Touched files / artifacts**: `README.md`
- **Specialist**: no matching specialised agent — generalist remediation (two-sentence README addition; `audience-doc-author` needs an audience artefact this repo lacks for the README)
- **Depends on**: P1

## Existing installations / upgrade / rollback

not applicable — the repository ships no deployable artefact beyond the static GitHub Pages build (static site); the deploy job's Node version stays 24, so the built output is unchanged.

## Dependency ordering

P1 → P2

## Risks

- `node-version-file` with `.nvmrc` = `24` resolves to the latest 24.x, same as today's `node-version: 24`. Mitigation: compare the setup-node log on the PR.
- Post-merge AC1 rests on the hosted Mend Renovate behaving like the local 45.43.1 run. Mitigation: after merge, check Dependency Dashboard #32 lists `.nvmrc` → `node 24 → [Updates: 26]`; reopen #50 if not.
- A Renovate PR to 26 must pass Astro 7 on Node 26 — that's what CI is for.

## Open questions

- Requirements gate: no requirement artefact exists for #50. **Operator override recorded 2026-12-18** at the single gate: the issue's three acceptance criteria serve as requirements.

## Findings

| Finding | Source | Outcome | Reproduction | Issue |
|---|---|---|---|---|
| Node 26 update offer for the github-actions extraction vanished after preset v1 → v2 | acquire measurement | filed in PR Risk / rollout notes (unestablished cause) | Dashboard #32 edit history 16:07:19Z vs 16:07:52Z | — |
| diff review @ 4483786 (cicd-pipeline-reviewer, read-only, did not produce the change) | operation 6 | no findings | checkout precedes setup-node in all three jobs; `.nvmrc`=24 resolves like `node-version: 24`; no other workflow pins Node | — |
| README/CLAUDE.md still say "Astro 5" | acquire | dismissed for this run (unrelated to Node); mention to operator | `git show origin/develop:README.md` line 11 | — |

## Dispatch log
2026-12-18 P1 generalist remediation — `.nvmrc` 24, ci.yml lint/build + deploy.yml on `node-version-file`; astro check 0 errors, build 47 pages, pre-commit green
2026-12-18 P2 generalist remediation — README Local development paragraph
