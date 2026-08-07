---
name: backstage-version-bump-review
description: >-
  Reviews Backstage version-bump PRs in community-plugins for merge confidence.
  Checks CI, plugin test coverage (especially startTestBackend), and changelog
  impact on workspace dependencies. Use when reviewing version:bump PRs, Backstage
  release upgrade PRs, or when given a community-plugins version-bump PR link.
---

# Backstage Version-Bump Review

Read-only evaluation of automated Backstage version-bump PRs in this repository.
Given a PR URL (e.g. `https://github.com/backstage/community-plugins/pull/9965`),
assess merge confidence. **Do not change code, commit, push, or comment on the PR
unless the user explicitly asks.**

Prefer `gh` + targeted greps. Do not walk the whole workspace source tree.

## Workflow

### 1. Ingest PR (always)

```bash
gh pr view <n> --repo backstage/community-plugins \
  --json title,body,headRefName,baseRefName,state,author,labels,files,statusCheckRollup
```

Extract:

- **Workspace** from title (`<workspace> - version:bump to vX.Y.Z`) or label `workspace/<name>`
- **Target version** from title or changelog link in body
- **Changelog URL** from PR body (linked `docs/releases/vX.Y.Z-changelog.md`)
- **CI**: focus on workspace jobs (`Workspace <name>, CI step…`, `Verify step`,
  `check all required jobs`). Ignore skipped bot workflows.

### 2. Confirm scope (always)

PR files should be limited to `workspaces/<name>/`, typically:

- `backstage.json`
- `package.json` files
- `yarn.lock`
- `.changeset/version-bump-*.md`

Flag if non-bump source changes are mixed in (version bumps must be isolated).

### 3. Test coverage heuristics (always)

Search only under `workspaces/<name>/`:

| Signal                    | How                                                    | Weight                |
| ------------------------- | ------------------------------------------------------ | --------------------- |
| Backend integration tests | `startTestBackend` in `*.test.ts` / `*.spec.ts`        | High booster          |
| Assertions after start    | `expect(` near those tests (not only “boots”)          | Required for “solid”  |
| Frontend render tests     | `render(` / `renderInTestApp` / `@testing-library`     | Medium for frontend   |
| Any tests present         | count `*.test.ts(x)` / `*.spec.ts(x)` under `plugins/` | Baseline              |
| No plugin tests           | missing tests under `plugins/`                         | Low; recommend manual |

Note plugin kinds from `backstage.role` / package names (`backend-plugin`,
`backend-plugin-module`, `frontend-plugin`, etc.). Do **not** penalize
frontend-only workspaces for missing `startTestBackend`.

Read at most **1–2** representative test files (e.g. `module.test.ts`) to confirm
they assert behavior — not the whole suite.

### 4. Changelog impact (always)

Compare workspace dependencies to the release changelog — do not use a hardcoded API watchlist.

1. Collect direct `@backstage/*` dependencies from `workspaces/<name>/plugins/*/package.json`
   (`dependencies`, `devDependencies`, `peerDependencies`). Include workspace-root
   `package.json` only for tooling packages that affect this workspace (e.g. `@backstage/cli`).
2. Fetch the raw changelog from the PR link, or:
   `https://raw.githubusercontent.com/backstage/backstage/master/docs/releases/vX.Y.Z-changelog.md`
3. Keep **only** changelog sections whose package name is in that dependency set.
4. Within those sections, prioritize:
   - **BREAKING** / removed / renamed APIs
   - Minor changes that alter behavior or public surface
   - Skip bare “Updated dependencies” lines unless that is the only content and the
     section is still marked breaking
5. Summarize in **3–8 bullets** max. If no matched sections have material notes, say
   “none material”.

### 5. Hard constraints

- No code edits, commits, or unsolicited PR comments
- No checkout, `yarn install`, or local test runs — CI already covers install/build/test failures
- No full workspace source review
- Cap context: `gh` JSON + greps + filtered changelog excerpts
- Stay fast; do not pull large files or walk unrelated workspaces

## Confidence rubric

Primary weight order: **changelog breaking impact on deps > test quality > CI green**.
CI green alone is never enough for High if tests are absent.

| Level       | When                                                                                                                                           | Manual tests                          |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| **High**    | CI green; bump-only; solid tests (backend: `startTestBackend` + expects, or frontend: RTL coverage); no breaking changelog hits on direct deps | Not recommended                       |
| **Medium**  | CI green; thin tests; minor/patch-only relevant notes; or partial coverage in mixed workspaces                                                 | Optional smoke of primary plugin path |
| **Low**     | CI red/pending; almost no tests; backend module lacks `startTestBackend`; or BREAKING changes in direct deps / APIs used                       | Recommended before merge              |
| **Blocked** | Workspace CI failed, or PR mixes unrelated code that needs separate review                                                                     | Do not merge until resolved           |

## Output template

Use this structure in chat:

```markdown
## Version bump review: <workspace> → vX.Y.Z

**PR:** #N | **CI:** green/red/pending | **Confidence:** High/Medium/Low/Blocked
**Manual testing:** not recommended / optional / recommended

### Scope

- bump-only: yes/no
- key files: …

### Test signals

- plugins test files: N
- startTestBackend: yes/no (file refs)
- asserts behavior: yes/no
- notes: …

### Changelog impact

- relevant packages: …
- risk bullets: … (or “none material”)

### Recommendation

One sentence: merge / merge with optional smoke / hold for manual / fix CI first.
```
