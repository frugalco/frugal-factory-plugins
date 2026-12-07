# Frugal for Factory: design

Status: phase 1 built and in use; phases 2 and 3 planned. Updated 2026-12-02.

Goal: a Factory (Droid) plugin that gives Droid Frugal's cost context, plus a
Frugal Fix loop built on it. The loop runs on a reference repository and shows
how Frugal plugs into a software factory.

## Principles

1. **The plugin is thin; the behavior is served by Frugal.** Every droid and
   the intake skill start by loading Frugal's current playbook
   (`frugal skill <name>-instructions`). The review skill leaves that to the
   `frugal-reviewer` droid. The implement-fix skill loads no playbook: it
   works from the issue, checks the fix's state with `fix get` and marks a
   fix that does not apply with `fix ignore`. The plugin decides *when* to
   run a playbook and *where its output goes* (a PR, an issue, a comment);
   Frugal decides *what to do*. A playbook change ships without a plugin release.
2. **Frugal holds the fix state.** Linking, taken-in, resolved, ignored and
   reverted all live in Frugal (`fix accept/resolve/ignore/restore`, the
   `linked` filter). GitHub labels are not the record.
3. **Generic in the plugin, repo-specific in the repo.** The plugin knows
   nothing about any one repository. Repo conventions (commit trailers, the
   merge gate, the caps) live in the repo's `AGENTS.md`, `.factory/` and
   workflows.
4. **Deterministic steps don't use an agent.** Outcome reporting after a merge
   or revert is a workflow calling Frugal directly, not a Droid run.

## What the Frugal MCP offers

| Need | Frugal command |
|---|---|
| Pick work | `fix list` with `repo`, `actionKind: [code]`, `presence: [normal, missing]`, `linked: false`, `sort: accepted-first` |
| Read one fix | `fix get` (with `preconditions`, `savingsBasis`, `actionTarget`), `fix patch` (unified diff) |
| Fold duplicates | `fix related` (`same-file-line` folds into one issue) |
| Whole intake loop | `skill intake-instructions` |
| Link issue ↔ fix | `fix accept` with `githubIssueUrl/Number/RepoFullName` |
| Outcomes | `fix resolve` (prUrl, mergeCommit), `fix ignore` (`does_not_apply`), `fix restore` (`reverted` clears links) |
| Cost Q&A | `skill investigator-instructions` |
| Plan / PR review | `skill plan-review-instructions`, `skill pr-review-instructions`, `report plan-scan/pr-review/scan-feedback` |
| Instrumentation | `skill instrumentation-instructions` |

## Part 1: the `frugal` plugin

```
.factory-plugin/marketplace.json
plugins/frugal/
  .factory-plugin/plugin.json
  mcp.json                       # frugal -> https://app.frugal.co/mcp (OAuth)
  droids/
    frugal-investigator.md       # loads investigator-instructions; reused per session
    frugal-reviewer.md           # loads plan- or pr-review-instructions; fresh per review
    frugal-instrumenter.md       # loads instrumentation-instructions
  skills/
    frugal-review/               # offer a review at plan or PR time; also /frugal-review
    frugal-intake/               # run intake-instructions with the repo's limits
    frugal-implement-fix/        # implement one linked fix from its issue
```

Skills double as slash commands, so there is no `commands/` directory. A repo
can commit `enabledPlugins` and `extraKnownMarketplaces` in
`.factory/settings.json` so people and CI get the plugin without a command.

### Droids

- A droid with a `tools` list gets only those tools, so the investigator and
  reviewer list the Frugal tool by ID (`frugal___frugal`). Naming the server
  in `mcpServers` alone is not enough.
- The plugin ships the unscoped `/mcp` URL, where every call needs a
  `projectId`. A droid uses the one its task gives it, or calls
  `project list` once and uses the only project, or asks when there are
  several.
- The reviewer can't ask the developer anything, so it returns the playbook's
  questions in its result. The calling session asks them and sends
  `report scan-feedback`.

### Skills

- **frugal-review.** Offers once, never blocks. On yes, it starts a fresh
  `frugal-reviewer`, which loads the playbook. The playbook's own tail (ask,
  map answers, `report scan-feedback`) is followed as served.
- **frugal-intake.** Loads `intake-instructions` and follows it, adding the
  repo's limits: a label, a per-run cap, a cap on open fix issues, and a
  minimum monthly saving. It skips fixes with no files, and low-confidence
  fixes with no patch, which it reports as "needs a person". Issue bodies hold
  only the playbook's sections, with preconditions taken from `fix get`. It
  never changes code.
- **frugal-implement-fix.** Input: an issue opened by intake. It reads
  `Frugal-Fix:` lines, checks the preconditions again, and applies the patch
  from the issue (`git apply --check` first; when the patch is stale, or the
  issue has none, it makes the change by hand). It follows the repo's `AGENTS.md` for commit trailers
  and the PR body, always adds a `Frugal-Fix:` trailer per fix, and opens the PR. A fix that doesn't apply gets
  `fix ignore` with `does_not_apply` (when Frugal is reachable) and a comment.
  It works from the issue alone when Frugal is not reachable.

## Part 2: the loop in a repository

```
 cron / dispatch            issues.labeled              pull_request
      │                          │                           │
 frugal-intake.yml        frugal-implement.yml        code review + Frugal cost review
 droid exec               droid exec                          │
 skill frugal-intake      skill frugal-implement-fix  review changes / failed check
      │                          │                           │
 issue + fix accept  ──────▶ branch droid/frugal-fix-N  frugal-respond.yml (droid exec,
                             PR (Frugal-Fix trailer)     max 5 rounds) ──▶ push
                                     │
                                     ▼
                             auto-merge (the repo's merge gate)
                                     │ merged
                         frugal-outcomes.yml: fix resolve (prUrl, mergeCommit)
                                     │ revert merged
                         frugal-outcomes.yml: fix restore (reverted)
```

- **Runner:** GitHub Actions with `droid exec`, authenticated by
  `FACTORY_API_KEY`. A GitHub App token (not `GITHUB_TOKEN`) pushes and
  merges, so pushes start the repo's other workflows.
- **Implement:** `droid exec` at `--auto medium` covers editing, committing,
  pushing and `gh pr create`. Steps that start sub-droids (the Task tool) need
  `--auto high`. Branch `droid/frugal-fix-<issue>`.
- **Review:** the repo's code reviewer plus Frugal's cost review check.
- **Respond:** a workflow on "changes requested" or a failed required check on
  a `droid/` branch runs `droid exec` to fix and push. Rounds are counted by
  commit trailer, and after 5 rounds the PR gets `needs-human`. Until that
  exists, a `/loop` in a local droid session can do the same job.
- **Outcomes:** `frugal-outcomes.yml` has no agent. On a merged `droid/` PR it
  calls `fix resolve` for each `Frugal-Fix:` trailer. On a merged revert it
  calls `fix restore` with `reasonCode: reverted`, which clears the links so
  intake takes the fix in again.
- **One fix per PR** with a `Frugal-Fix:` trailer, so any fix can be found and
  reverted.

## Auth and phasing

The Frugal MCP accepts only OAuth user tokens today. Machine-to-machine auth is
being added. Until then, every step that calls Frugal runs where a person is
signed in.

| Phase | What runs | Needs |
|---|---|---|
| 1. Plugin, local | Droid on a developer machine: investigator, review offers, instrumenter. `/frugal-intake` and `/frugal-implement-fix` run by hand. | Factory account, OAuth sign-in to Frugal |
| 2. CI implement loop | `frugal-implement.yml`, `frugal-respond.yml`, auto-merge for `droid/` branches. Implement works from the issue, so it needs no Frugal call. | `FACTORY_API_KEY` (paid Factory plan), a GitHub App |
| 3. Fully headless | Scheduled `frugal-intake.yml`, `frugal-outcomes.yml`, `fix ignore` from CI. | Frugal M2M credential |

In CI, the Frugal server entry is written to `~/.factory/mcp.json` at run
time, with `Authorization: Bearer ${FRUGAL_MCP_TOKEN}` and `oauth: false`.
This keeps the committed config free of tokens and keeps local OAuth working.
Factory expands `${NAME}` in headers. An unset variable fails the connection,
which is why the header is not in the committed file.

## Open items for Frugal

1. **M2M credential.** A token a CI job can hold, with an identity Frugal
   records in fix history.
2. **Headless PR review.** `pr-review-instructions` ends by asking the
   developer. In a factory nobody is there to answer. It needs a mode that
   returns findings for a PR comment or a check, with feedback taken later
   from replies.
3. **Intake caps.** `intake-instructions` can open up to 20 issues per run.
   A per-run cap and a cap on open fix issues belong in the playbook as
   parameters, not repo prose.
4. **When "Merged" is reported.** The playbook reports outcomes at the end of
   an implement run, but merging happens later. This design reports on merge
   from a workflow.
5. **Code fixes without files.** Some `actionKind: code` fixes have an empty
   `actionTarget.files`. Intake skips them.

## Open questions

1. **Project addressing.** The plugin ships the unscoped `/mcp` URL. A repo
   can instead commit `.factory/mcp.json` with a scoped `/mcp/<projectId>`
   URL so no call needs a `projectId`.
2. **Responding to reviews.** Our own `frugal-respond.yml`, or
   `Factory-AI/droid-action`'s `@droid` flow. The action ignores bot comments
   by default, and most code reviewers are bots.
3. **Model.** Which Droid model for implement and respond runs.
4. **Distribution.** This marketplace, or Factory's own marketplace.
