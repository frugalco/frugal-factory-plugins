# Frugal for Factory: design

Status: draft for review, 2026-11-30.

Goal: a Factory (Droid) plugin that gives Droid Frugal's cost context, plus a
Frugal Fix loop on `frugalco/opentelemetry-demo` built on it. The loop is the
reference for how Frugal plugs into a software factory. It replaces the Tessl
loop, which was written before the current Frugal MCP features.

## Principles

1. **The plugin is thin; the behavior is served by Frugal.** Every skill and
   droid starts by loading Frugal's current playbook
   (`frugal skill <name>-instructions`). The plugin decides *when* to run a
   playbook and *where its output goes* (a PR, an issue, a comment); Frugal
   decides *what to do*. A playbook change ships without a plugin release.
2. **Frugal holds the fix state.** Linking, taken-in, resolved, ignored and
   reverted all live in Frugal (`fix accept/resolve/ignore/restore`, the
   `linked` filter). GitHub labels are not the record. Most of
   `frugal-fix-issues.yml` and the Tessl bookkeeping goes away.
3. **Generic in the plugin, repo-specific in the repo.** The plugin knows
   nothing about opentelemetry-demo. Repo conventions (the revert trailer,
   the merge gate, the WIP cap) live in the repo's `AGENTS.md`,
   `.factory/` and workflows.
4. **Deterministic steps don't use an agent.** Outcome reporting after a merge
   or revert is a workflow calling Frugal directly, not a Droid run.

## What the Frugal MCP offers today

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

Checked against the live project on 2026-11-30: 38 unlinked active code fixes
for this repo, none linked yet. Some `code` fixes have an empty
`actionTarget.files` (for example the accounting GCS bucket fix).

## Part 1: the `frugal` plugin (`frugalco/frugal-factory-plugins`)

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
    frugal-review/               # offer a review at plan or PR time (review-setup, adapted to Droid)
    frugal-intake/               # run intake-instructions with the repo's guardrails
    frugal-implement-fix/        # implement one linked fix from its issue
  commands/
    frugal-review.md             # /frugal-review
    frugal-intake.md             # /frugal-intake
```

Install: `droid plugin marketplace add frugalco/frugal-factory-plugins`, then
`droid plugin install frugal@frugal-factory-plugins`. A repo can commit
`enabledPlugins` and `extraKnownMarketplaces` in `.factory/settings.json` so
people and CI get it without a command.

### Skills

- **frugal-review.** Offers once, never blocks. On yes, it runs the
  `frugal-reviewer` droid, which loads the playbook. The playbook's own tail
  (ask, map answers, `report scan-feedback`) is followed as served.
- **frugal-intake.** Loads `intake-instructions` and follows it, adding only
  what the repo sets: the label to put on issues, a cap on issues per run, and
  a cap on open fix issues. It never changes code.
- **frugal-implement-fix.** Input: an issue opened by intake. It reads
  `Frugal-Fix:` lines, checks the preconditions again, and applies the patch
  from the issue (`git apply --check` first; when the patch is stale it makes
  the change by hand). It follows the repo's `AGENTS.md` for commit trailers
  and the PR body, and opens the PR. A fix that doesn't apply gets
  `fix ignore` with `does_not_apply` (when Frugal is reachable) and a comment.
  It works from the issue alone when Frugal is not reachable. Intake already
  puts the patch, preconditions and savings basis in the issue.

## Part 2: the loop on opentelemetry-demo

```
 cron / dispatch            issues.labeled              pull_request
      │                          │                           │
 frugal-intake.yml        frugal-implement.yml        CodeRabbit + Frugal Cost Review
 droid exec               droid exec                  (required: CodeRabbit, ci-gate, Run CI)
 skill frugal-intake      skill frugal-implement-fix          │
      │                          │                   review changes / failed check
 issue + fix accept  ──────▶ branch droid/frugal-fix-N        │
                             PR (Frugal-Fix trailer)   frugal-respond.yml (droid exec,
                                     │                  max 5 rounds) ──▶ push
                                     ▼
                             auto-merge.yml (merge gate)
                                     │ merged
                         frugal-outcomes.yml: fix resolve (prUrl, mergeCommit)
                                     │ revert PR merged
                         frugal-outcomes.yml: fix restore (reverted)
```

- **Runner:** GitHub Actions with `droid exec`, authenticated by
  `FACTORY_API_KEY`. The Factory Droid GitHub App provides the GitHub token,
  or `frugal-merge-bot` does, so pushes start workflows (see the factory
  gotchas: a `GITHUB_TOKEN` merge doesn't deploy).
- **Implement:** `--auto medium` covers editing, committing, pushing and
  `gh pr create`. Branch `droid/frugal-fix-<issue>`.
- **Review:** CodeRabbit (now the required review check) plus the existing
  Frugal Cost Review check. No headless Frugal review is needed in the loop.
- **Respond:** a workflow on CodeRabbit "changes requested" or a failed
  required check on a `droid/` branch runs `droid exec` to fix and push.
  Rounds are counted by commit trailer, and after 5 rounds the PR gets
  `needs-human`.
- **Merge:** `auto-merge.yml` gains `droid/` branches. The
  `Frugal-Verification` / `Frugal-Risk` merge gate stays and moves into
  `AGENTS.md` as the repo's PR-body rule.
- **Outcomes:** `frugal-outcomes.yml` has no agent. On a merged `droid/` PR it
  calls `fix resolve` for each `Frugal-Fix:` trailer. On a merged
  `revert-frugal-fixes-*` PR it calls `fix restore` with `reasonCode: reverted`,
  which clears the links so intake takes the fix in again.
- **Revertibility** (the demo needs its cost traps back): unchanged. There is
  one fix per PR with the `Frugal-Fix:` trailer, and `revert-frugal-fixes.yml`
  removes them. Its "already reverted" check is fixed first (it failed on
  #575 on 2026-11-30).

### Retired

The `tessl/` branch matching and the `no-tessl`, `tessl` and
`tessl-resolve` labels; the issue-label lifecycle in `frugal-fix-issues.yml`
(`frugal-reverted`, `frugal-not-applicable`), now held in Frugal; and the
taken-in search by issue body. `tessl.json` and `tessl-factory/` stay in
place, disabled, as decided on 2026-11-30.

## Auth and phasing

The Frugal MCP accepts only OAuth user tokens today. Machine-to-machine auth is
being added. Until then, every step that calls Frugal runs where a person is
signed in.

| Phase | What runs | Needs |
|---|---|---|
| 0. Clean up | Close the 11 open Tessl-era `frugal-fix` issues (#569–#624). Intake would otherwise reuse them, because it reuses any open issue with the fix's `Frugal-Fix:` line. Fix `revert-frugal-fixes.yml`. | — |
| 1. Plugin, local | Install the plugin in droid on a Mac: review offers, investigator, instrumenter. Run `/frugal-intake` by hand. | Factory account, OAuth sign-in to Frugal |
| 2. CI implement loop | `frugal-implement.yml`, `frugal-respond.yml`, auto-merge for `droid/` branches. Implement works from the issue, so it needs no Frugal call. | `FACTORY_API_KEY`, Factory Droid GitHub App |
| 3. Fully headless | Scheduled `frugal-intake.yml`, `frugal-outcomes.yml`, `fix ignore` from CI. | Frugal M2M credential |

In CI, the Frugal server entry is written to `~/.factory/mcp.json` at run
time, with `Authorization: Bearer ${FRUGAL_MCP_TOKEN}` and `oauth: false`.
This keeps the committed config free of tokens and keeps local OAuth working.
Factory expands `${NAME}` in headers. An unset variable fails the connection,
which is why the header is not in the committed file.

## Requirements for Frugal (found while designing)

1. **M2M credential.** A token a CI job can hold, with an identity Frugal
   records in fix history (today `fix accept` and the others record the
   caller's email).
2. **Headless PR review.** `pr-review-instructions` ends by asking the
   developer with AskUserQuestion. In a factory nobody is there to answer. It
   needs a mode that returns findings for a PR comment or a check, with
   feedback taken later from replies.
3. **Intake caps.** `intake-instructions` can open up to 20 issues per run.
   A factory needs a per-run cap and a WIP cap ("at most N linked fixes open")
   as playbook parameters, not repo prose.
4. **When "Merged" is reported.** The playbook says to report outcomes "at the
   end of every implement run", but merging happens later. This design
   reports on merge from a workflow. The playbook should say so.
5. **Code fixes without files.** Some `actionKind: code` fixes have an empty
   `actionTarget.files`. Intake should skip them, or Frugal should not list
   them as code.

## Open questions

1. **Project addressing.** Option A: the plugin ships the unscoped
   `/mcp` URL and skills pass `projectId` from a repo file. Option B: the
   repo commits `.factory/mcp.json` with the scoped `/mcp/<projectId>` URL
   and the plugin ships no MCP entry. B is simpler and the project id is not
   secret, but a plugin user without a repo file gets no Frugal.
   Recommendation: B for the repo, A as the plugin default.
2. **WIP cap.** Tessl used 3 issues per run; Warp used at most 5 open.
   Recommendation: 3 per run, 5 open.
3. **Responding to reviews.** Use our own `frugal-respond.yml` or
   `Factory-AI/droid-action`'s `@droid` command flow. The action rejects bot
   comments by default, and CodeRabbit is a bot. Recommendation: our own
   workflow.
4. **Model.** Which Droid model for implement and respond runs.
5. **Plugin distribution.** The repo is private. Customers will need it
   public, or published to Factory's marketplace, later.
