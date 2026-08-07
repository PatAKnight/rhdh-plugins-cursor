# rhdh-plugins-cursor

Cursor **rules**, **skills**, and **example context** for the RHDH Plugins team. Use them in a Backstage plugin repo so agents follow the same workflows for bugs, features, reviews, tests, and version bumps.

**Team practice:** [Golden copy-paste prompts](#golden-prompts-copy-paste-starters) and [rule maintenance cadence](#rule-maintenance-cadence) live under [Team practice (golden prompts and rule maintenance)](#team-practice-golden-prompts-and-rule-maintenance).

## Contents

### Rules (`.cursor/rules/`)

| File                                | Purpose                                                                                                                                                                                                                                                                                                                                                                         |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `rhdh-global-culture.local.mdc`     | Baseline standards: security (zero-leak), TypeScript, Backstage-first patterns, testing style, **repo-adaptive CI**, **monorepo** tests/changesets, **`plans/`** handoffs, **upstream vs local** escalation, **human-centered** contribution etiquette and optional **`PR-DESCRIPTION-*.md`**, paired **`context/`** + **`plans/`** layout. **Always applied** (`globs: **/*`). |
| `rhdh-feature-refinement.local.mdc` | **Optional, before architect:** Ambiguous or cross-cutting features—`plans/REFINEMENT-[TASK-ID].md` with gap analysis, **`### Compliance & contracts (early)`** (permissions, audit vs operational logs, validation, HTTP callers, config/release, lifecycle, testing/docs intent), **placement**, epic/issue drafts, full-stack split.                                         |
| `rhdh-feature-architect.local.mdc`  | New work: discovery, phased `PLAN-[TASK-ID].md`, **testing & documentation** plans per phase, **stated-requirement** gaps (maintenance/extensibility), modules vs direct implementation, CI/changeset guardrails.                                                                                                                                                               |
| `rhdh-bug-detective.local.mdc`      | Investigations: evidence, reproduction tests, `INVESTIGATION-[TASK-ID].md`, minimal fix and validation; **`### Workarounds (operational)`** when a code fix cannot ship immediately (document mitigations for tickets/docs).                                                                                                                                                    |
| `rhdh-expert-reviewer.local.mdc`    | Reviews: **git scope** (merge-base, diff/commit thresholds, phased review), **bounded call context**, **tests & docs** vs requirements, security/pattern audit, `REVIEW-[TASK-ID].md`, validation commands (incl. e2e/smoke when relevant).                                                                                                                                     |
| `rhdh-test-architect.local.mdc`     | Test strategy: automated wiring/DI risk, **minimal `dev/` harness** (not a full app by default), **`### Local verification (manual / smoke)`** with curl/runbook steps, contributor doc follow-ups, `TEST-PLAN-[PLUGIN-NAME].md`.                                                                                                                                               |
| `rhdh-version-integrity.local.mdc`  | Backstage bumps: changelog trace, breaking-change match, `UPGRADE-REPORT-[VERSION].md`, trust in existing tests.                                                                                                                                                                                                                                                                |

Rule files use `.mdc` frontmatter (`description`, `globs`, `alwaysApply`) so Cursor can scope them to the right files.

### Skills (`.cursor/skills/`)

| File                                 | Purpose                                                                                                                                 |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| `backstage-version-bump-review.md` | Read-only merge-confidence review for automated `version:bump` PRs in [backstage/community-plugins](https://github.com/backstage/community-plugins). |

**What it does:** Pulls PR metadata and CI via `gh`, confirms the diff is bump-only, scores plugin test signals (especially `startTestBackend` + assertions for backend workspaces), and summarizes only the Backstage changelog sections that hit the workspace’s direct `@backstage/*` deps. Outputs a short confidence rating (High / Medium / Low / Blocked) and whether manual smoke is warranted.

**What it does not do:** Edit code, commit, push, comment on the PR, check out the branch, run `yarn install` / local tests, or walk the full workspace source tree. CI already covers install/build/test failures.

**How to use:** Paste a community-plugins bump PR URL (or ask to review a `version:bump` PR) and invoke the skill—e.g. “Review this version bump with the backstage-version-bump-review skill: `https://github.com/backstage/community-plugins/pull/9965`.” Requires `gh` auth for that repo.

This is complementary to **`rhdh-version-integrity`**: that rule plans/executes a bump in *your* workspace (`UPGRADE-REPORT-*`); this skill triages *upstream bot* bump PRs for merge confidence.

### CI scripts (repo-adaptive)

Do not assume every consumer repository defines the same `yarn` script names. **[`rhdh-global-culture.local.mdc`](.cursor/rules/rhdh-global-culture.local.mdc) §5** tells agents to read the **repository root** and **affected packages’** `package.json` **`scripts`** (and **`CONTRIBUTING.md`** when it documents commands), then run the **closest equivalent** for each intent. Feature, bug, reviewer, and version-integrity rules defer to that discovery instead of hard-coding `yarn tsc`, `yarn build:knip-reports`, and so on.

| Intent                     | How agents resolve it                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Typecheck                  | Locate `tsc`, `typecheck`, `build:all`, or equivalent in `scripts`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Format / lint              | Use the repo’s Prettier or ESLint entry points.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Public API / unused code   | Discover `build:api-reports`, `build:knip-reports`, etc. (often **workspace root**). Outputs can be **stale** until run; feature and bug workflows run these **once at the end**—the **human** decides what to commit.                                                                                                                                                                                                                                                                                                                                            |
| OpenAPI / codegen          | Often only on the **plugin** `package.json` (e.g. `openapi`, `./scripts/openapi.sh`), not on the workspace root—see [bulk-import-backend](https://github.com/redhat-developer/rhdh-plugins/blob/main/workspaces/bulk-import/plugins/bulk-import-backend/package.json) vs [workspace root](https://github.com/redhat-developer/rhdh-plugins/blob/main/workspaces/bulk-import/package.json).                                                                                                                                                                        |
| Tests                      | Prefer **scoped** runs in monorepos (`yarn workspace <name> test`, `pnpm --filter`, `turbo`/`nx` per repo docs) for packages you changed; full-tree only when CI or docs require it. See **`rhdh-global-culture.local.mdc` §5** (“Monorepo: scoped tests”).                                                                                                                                                                                                                                                                                                       |
| Integration / e2e overlays | **Credential-backed** integration and **e2e** overlays live in [`redhat-developer/rhdh-plugin-export-overlays`](https://github.com/redhat-developer/rhdh-plugin-export-overlays) under **`workspaces/<plugin>/…`**—including plugins **not** sourced from `rhdh-plugins` (example: RBAC [`workspaces/rbac/e2e-tests`](https://github.com/redhat-developer/rhdh-plugin-export-overlays/tree/main/workspaces/rbac/e2e-tests)). Plugin PRs may need **follow-up** there—see **`rhdh-feature-architect`**, **`rhdh-expert-reviewer`**, and **`rhdh-test-architect`**. |
| Changesets                 | Use the repo’s `changeset` script. **One** changeset can list **multiple** packages—use that for cross-package features/fixes instead of conflicting files. See **§5** (“Monorepo: one coherent changeset”). Bug fixes: **consumer-facing** changelog text—no internal Bug/Jira IDs in the changeset body (use the PR for traceability).                                                                                                                                                                                                                          |

### Task context and paired plans

Rules expect a predictable **pair of sibling folders** so agents can find inputs and write artifacts without guessing:

```text
<agent-root>/
  context/     # what you create: Jira exports, briefs, repro notes
  plans/       # what agents create: REFINEMENT-*, PLAN-*, INVESTIGATION-*, REVIEW-*, TEST-PLAN-*, UPGRADE-REPORT-*, optional PR-DESCRIPTION-* (paste-ready title/body for manual PR), optional log snippets
```

**`<agent-root>`** is either:

- **`.cursor/`** in the workspace when you use **`.cursor/context/`**, or
- The **parent directory** of an out-of-tree **`context/`** folder (e.g. `~/work/rhdh-agent-context/my-plugin/context/` → `<agent-root>` is `…/my-plugin/`, so plans go to **`…/my-plugin/plans/`**).

If you **@**-mention any path under **`context/`**, the agent should infer `<agent-root>` and create **`plans/`** alongside it when needed. If there is no file path (paste-only), agents default to **`.cursor/plans/`**.

#### `context/` — task input

- **In the workspace:** `.cursor/context/`.
- **Outside the repo:** e.g. `~/work/rhdh-agent-context/<repo>/context/` so Git in the clone never sees ticket text.

You can:

- **Use the templates** in this repo (`rhdhbugs-xxx.txt`, `rhidp-xxx.txt`): duplicate into your chosen `context/` location, rename to match your issue key, and fill in; or
- **Create new files** and **paste or summarize** ticket content directly—any descriptive name that helps you and the agent is fine (for example `RHDHBUGS-1234.txt`, `incident-2026-01-notes.md`).

You are not limited to a single file per task: add **additional files** in that `context/` directory when it helps. Whatever you add should be **clear and descriptive**. If the folder is **not** under `.cursor/`, **@**-mention it (or specific files) so the agent reads it first.

| Example file       | Use when                                                                           |
| ------------------ | ---------------------------------------------------------------------------------- |
| `rhdhbugs-xxx.txt` | Bug workflow: reproduction, expected vs actual, environment, suspected code paths. |
| `rhidp-xxx.txt`    | Feature workflow: goals, non-goals, acceptance criteria, security/permissions.     |

#### `plans/` — agent output

Keep generated plans **next to** the **`context/`** you used (same rules as above). Reproduction logs and scratch command output should stay under that **`plans/`** tree as well, not in tracked plugin sources, unless you direct otherwise.

| Layout      | Example plan path                                             |
| ----------- | ------------------------------------------------------------- |
| In-repo     | `.cursor/plans/PLAN-RHIDP-567.md`                             |
| Out-of-tree | `~/work/rhdh-agent-context/my-plugin/plans/PLAN-RHIDP-567.md` |

Full resolution rules live in **`rhdh-global-culture.local.mdc`** (always applied): **§5** for CI script discovery; **§6** for **`context/`** / **`plans/`** pairing, session handoff, upstream escalation, **open-source etiquette** (minimal diff, CONTRIBUTING), and optional **`PR-DESCRIPTION-[TASK-ID].md`** for paste-ready title/body when **you** open the PR on the host.

#### Session handoff and escalation (agents)

When work pauses across chats or engineers, agents should update **`### Session handoff`** inside the active **`plans/*.md`** file (what finished, commands run, **next step**, open questions). If the issue belongs in **Backstage core** or **another repo package**, use **`### Upstream vs local`** and stop for scope—see **`rhdh-global-culture.local.mdc` §6**.

### Credentials and pasted content (non-negotiable)

**Do not put credentials in context files**—no API keys, PATs, cookies, `Authorization` headers, database passwords, private URLs with embedded tokens, or full `.env` / `*.local.yaml` contents.

Be **especially careful with copy and paste**: bug reports and support threads often come from **customers** or include raw `curl` output, HAR snippets, or config dumps that contain secrets. Sanitize before saving into your **`context/`** directory (whether under `.cursor/` or outside the repo); use placeholders such as `<TOKEN>`, `<REDACTED>`, or `<BASE_URL>`.

The same applies to anything agents might echo back: treat context as **untrusted input** until you have redacted it.

### Safer context handling (layered defenses)

Accidents are usually **git commits** of raw ticket text, or **paste** of customer material. Stack several mitigations so one slip does not reach the remote.

1. **Rules import does not carry context.** **Import from GitHub / GitLab** only brings **rules** (`.mdc` files). It does **not** upload or sync your issue write-ups. Context stays wherever you put it on disk—treat that as **local-only** unless you explicitly choose otherwise.

2. **Default-deny in `.gitignore` (consumer repos).** In plugin or app repositories, ignore at least `.cursor/context/` and `.cursor/plans/`. Ignoring all of `.cursor/` is stronger when rules come from Cursor import. Verify with `git status` and `git check-ignore -v path` before your first commit after adding context.

3. **Store context outside the Git work tree (strongest).** Use an **`<agent-root>`** outside the clone with sibling **`context/`** and **`plans/`** (agents create `plans/` if missing), e.g. `~/work/rhdh-agent-context/<repo>/context/<ticket>.md` and `…/<repo>/plans/PLAN-….md`. **@**-mention the `context/` file or folder. Git never sees those paths, so they cannot be committed by mistake. Tradeoff: paths are personal; document the pattern for your team.

4. **Summarize instead of pasting.** Re-type reproduction steps and errors in your own words, or paste into a scratch buffer, redact, then save. Avoid dropping full Jira exports, HARs, or email threads into a tracked directory.

5. **PR and push discipline.** Treat any addition under `.cursor/` in `git diff` as suspicious. Do not push WIP branches that accidentally include context to shared remotes; if it happens, rotate any exposed credentials and use `git filter-repo` or your platform’s secret-removal process per security policy.

6. **`.cursorignore` for secrets, not for hiding context from yourself.** Keep `.env`, `*.local.yaml`, and real credential paths in [`.cursorignore`](https://docs.cursor.com/context/ignore-files) so tools avoid indexing them. Do not use that as the _only_ control for issue text—**gitignore** (or out-of-tree storage) is what stops accidental publication.

### When you cannot change the project’s `.gitignore`

Some upstream or customer repos never accept `.gitignore` changes. In that situation **do not rely on `.cursor/context/` inside the clone** as your only safeguard—`git add .` can still pick it up.

**Best default:** keep issue notes **outside** the repository (see item 3 above) and **@**-mention those files. No repo permission is required; Git in that project never sees the path.

**If you still want files under `.cursor/` locally:** use Git’s **per-clone** exclude file, which is **not committed** and does not need a merge request:

```bash
# From the root of the clone
printf '%s\n' '.cursor/context/' '.cursor/plans/' >> .git/info/exclude
```

Verify with `git check-ignore -v .cursor/context/foo.txt`.

**Optional:** a **global excludes file** (`git config --global core.excludesfile ~/.config/git/ignore`) with the same lines ignores those paths in **every** repository on your machine for your user. That can save you in locked-down clones but is easy to forget on a new laptop—document it for yourself.

**Rules in this catalog** use **`.cursor/context/`** as the in-repo convention and explicitly allow requirements from any **`context/`** path or **@**-mentioned file outside the repo (`rhdh-global-culture.local.mdc`, feature/bug/reviewer rules). If nothing lives under `.cursor/context/`, **@** your `context/` folder or paste a short sanitized summary in the first message.

**Plans** are written to **`plans/`** paired with that **`context/`** (see [Task context and paired plans](#task-context-and-paired-plans)). Add **`.cursor/plans/`** to `.gitignore` when you use the in-repo layout; out-of-tree **`plans/`** needs no repo change.

## Using this in another repository

### Recommended: import rules from GitHub or GitLab (Cursor settings)

For most people this is the **simplest** way to use the rules in this catalog: Cursor pulls them from the remote repo, so you are not copying `.cursor/rules/` into every plugin repository.

1. Open **Cursor Settings**.
2. In the sidebar, choose **Rules, Skills, Subagents**.
3. Click **+ New**, then **Import from GitHub / GitLab**.
4. Enter the **repository URL** for this project (or your team’s fork). Complete any auth prompts if the repo is private.

After import, the RHDH rules participate like any other Cursor rules (respecting each file’s `globs` and `alwaysApply`). You still maintain **local** **`context/`** + **`plans/`** yourself (see [Task context and paired plans](#task-context-and-paired-plans)); the import does not create or sync those. Importing rules from Git does **not** move or back up context; pair it with **`.gitignore`**, **`.git/info/exclude`**, or an **out-of-tree `<agent-root>`** as in [Safer context handling](#safer-context-handling-layered-defenses).

### Alternatives: copy or symlink

If policy or air-gapped workflows require it, place `rules` (and optionally template context) under the plugin repo’s `.cursor/` directory, or symlink this repo’s `.cursor/rules/` into that tree. Submodule or sparse checkout are other options when import is not used.

### Context per task

For each bug or story, give the agent enough detail (repro, acceptance criteria, scope) in one of these ways:

- **Inside the repo:** `.cursor/context/` (only safe if Git ignores it—project `.gitignore`, `.git/info/exclude`, or global exclude). Keep using a literal **`context/`** folder name under `.cursor/`.
- **Outside the repo (safest when access is limited):** e.g. `~/…/<project>/context/` with ticket files inside; **@**-mention the folder or files. Agents write **`…/<project>/plans/`** next to it.

Keep names descriptive; split across multiple files inside **`context/`** if needed. **@**-mention the path whenever it is not `.cursor/context/` so the agent picks it up reliably (and resolves **`plans/`**).

### Examples: how to use these rules in practice

These are illustrative prompts; adapt paths and keys to your plugin and ticket.

| Rule                   | When to use it                                                | Example                                                                                                                                                                                                                                               |
| ---------------------- | ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Global culture**     | Any TS/Backstage work in scope of the rule’s globs            | No extra step—it applies in the background. You can still say: “Follow RHDH standards: no `any`, Backstage new backend system, `mockServices` in tests.”                                                                                              |
| **Feature refinement** | Epic or scope unclear; placement (plugin vs upstream) unknown | **@** context file; **`plans/REFINEMENT-RHIDP-567.md`** with gap analysis, **`### Compliance & contracts (early)`**, placement, epic drafts—**stop before `PLAN-*`** unless you already have a signed-off spec.                                       |
| **Feature architect**  | New capability, multi-file change, need a phased plan         | **@** `.cursor/context/rhidp-567.txt` _or_ **@** `~/work/…/my-plugin/context/rhidp-567.txt`; discovery, then **`plans/PLAN-RHIDP-567.md`** (`.cursor/plans/` or `…/my-plugin/plans/` respectively). **Stop for approval before implementation.**      |
| **Bug detective**      | Reported defect; need repro and evidence before a fix         | **@** **`context/`** bug file; workflow writes **`plans/INVESTIGATION-…`**, failing test first—**no fix until the test fails for the right reason.** When a fix cannot merge immediately, document **`### Workarounds (operational)`** for consumers. |
| **Expert reviewer**    | PR or branch ready for a hard pass                            | Review `plugins/foo-backend/` against **@** `…/context/rhidp-567.txt`; produce **`plans/REVIEW-RHIDP-567.md`** next to that `context/`.                                                                                                               |
| **Test architect**     | Weak tests, bump risk, or need a **local smoke path**         | Audit `@internal/plugin-foo-backend`; **`plans/TEST-PLAN-…`** with harness + **manual/curl** verification; prefer **minimal** dev harness over a full workspace app unless justified.                                                                 |
| **Version integrity**  | Planning or executing a Backstage/RHDH version jump           | Bump workflow; output **`plans/UPGRADE-REPORT-1.42.md`** (same pairing rules; default `.cursor/plans/` if no `context/` path).                                                                                                                        |

**Tip:** Combine a rule with **@** references—for example `@.cursor/context/rhidp-567.txt` or `@~/work/…/my-plugin/context/rhidp-567.txt`, plus `@plugins/foo-backend/src/service/router.ts`—so **`plans/`** resolves next to that **`context/`** and discovery stays grounded in both ticket and code.

### Picking which rules apply

`rhdh-global-culture.local.mdc` is the baseline (**alwaysApply**). Other rules activate when you work in matching files (per `globs`) or when your prompt names the workflow (see [Golden prompts](#golden-prompts-copy-paste-starters)); **`rhdh-feature-refinement`** is optional and **manual** (`alwaysApply: false`, no broad globs)—invoke it explicitly when scope is fuzzy. After GitHub/GitLab import, rules are available without copying files into the repo.

### Ignoring `.cursor/` so nothing sensitive is committed

Because context may contain **sanitized but still sensitive** operational detail, or simply should not live in git, update the **consumer** repo’s `.gitignore` as your policy requires:

- **Narrow:** ignore **`.cursor/context/`** and **`.cursor/plans/`** together (paired layout).
- **Broad:** ignore the entire **`.cursor/`** directory (when rules come from **Cursor’s GitHub/GitLab import**, you may not need a local `.cursor/rules/` tree; use an **out-of-tree `<agent-root>`** with **`context/`** + **`plans/`**).

Out-of-tree **`plans/`** never touches `.gitignore` in the plugin repo. Adjust if your team explicitly commits certain `.cursor/` artifacts.

**This repository** is meant to version the shared **rules** and **template** context files. Apply the ignore patterns above in **plugin or app repositories** where engineers drop real issue text—not here, unless you deliberately exclude local-only files.

## Team practice (golden prompts and rule maintenance)

This section is for **humans on the team**: consistent ways to invoke agents and a light process so the catalog stays accurate as Backstage evolves.

### Golden prompts (copy-paste starters)

Adapt paths, issue keys, and package names. Pair **`context/`** with **`plans/`** by **@**-mentioning a file under `context/` when it is not `.cursor/context/`.

**Feature refinement (ambiguous scope or upstream vs plugin)**

```text
Use the RHDH feature refinement workflow. @.cursor/context/rhidp-567.txt

Write plans/REFINEMENT-RHIDP-567.md: gaps, placement, ### Compliance & contracts (early) (permissions, audit vs ops logs, validation, callers), and draft epics/issues. Stop for my approval before PLAN-* or code.
```

**Feature (phased plan, approval before code)**

```text
Use the RHDH feature workflow. @.cursor/context/rhidp-567.txt @plugins/foo-backend

Discovery first, then write plans/PLAN-RHIDP-567.md next to that context. Stop for my approval before implementing.
```

**Bug (evidence and failing test first)**

```text
Use the RHDH bug workflow. @.cursor/context/rhdhbugs-1234.txt @plugins/foo-backend

Investigation and a failing test before any fix; write plans/INVESTIGATION-RHDHBUGS-1234.md. If we cannot merge a fix yet, add ### Workarounds (operational) for operators/users.
```

**Expert review (branch vs requirements)**

```text
Use the RHDH expert reviewer. @.cursor/context/rhidp-567.txt @plugins/foo-backend

Produce plans/REVIEW-RHIDP-567.md with validation commands discovered from this repo’s package.json scripts.
```

**Test strategy (before or after a big bump)**

```text
Use the RHDH test architect. @plugins/foo-backend @plugins/foo-common

Audit wiring and tests; write plans/TEST-PLAN-foo-backend.md with a minimal dev harness recommendation, ### Local verification (manual / smoke) including curl examples, and contributor doc follow-ups. Prefer a narrow dev/ harness—not a full Backstage app—unless integration requires it.
```

**Version / upgrade integrity**

```text
Use the RHDH version integrity workflow. We are bumping Backstage from A to B in this workspace.

Write plans/UPGRADE-REPORT-B.md: changelog trace, breaking changes vs our integration surface, test trustability, and scoped test commands.
```

**Community-plugins version-bump review (skill)**

```text
Use the backstage-version-bump-review skill on https://github.com/backstage/community-plugins/pull/9965

Read-only: CI + bump scope + test signals + changelog impact on direct deps. No code changes or PR comments.
```

### Rule maintenance cadence

- **After a major Backstage or RHDH release** your team actually ships, do a short **rule retro** while memory is fresh: did any workflow in these rules assume scripts or APIs that no longer match your repos? Capture gaps in standup or a doc, then update the relevant `.mdc` (and **`description`** frontmatter when behavior changes).
- **[`rhdh-version-integrity.local.mdc`](.cursor/rules/rhdh-version-integrity.local.mdc)** work is a natural trigger—upgrade reports and repeated bump friction usually surface what the rules should say next.
- If nobody is bumping for a while, a **calendar check** (for example quarterly) is enough to skim Backstage release notes and ask whether global culture §5 examples or feature/version text still read true.

## Contributing

When you refine a rule, update its `description` in frontmatter if behavior changes. If you **add or rename** a rule or skill file, refresh this README’s **Rules** / **Skills** tables, [Examples](#examples-how-to-use-these-rules-in-practice) table, and [Golden prompts](#golden-prompts-copy-paste-starters) so the catalog stays one source of truth. Extend the **example** context files when a new field or workflow would help the team (keep examples generic and non-secret).
