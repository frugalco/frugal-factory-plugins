---
name: frugal-intake
description: >
  Turns Frugal code fixes for this repository into GitHub issues and links
  them in Frugal, following Frugal's current intake playbook with this repo's
  caps. Use when asked to run Frugal intake, pull Frugal fixes into issues, or
  queue Frugal Fix work. Never changes code.
---

# Frugal intake

## 1. Load the playbook

Call the `frugal` MCP tool with `command: "skill intake-instructions"` and
follow what it returns. It is the current contract. The rules below only add
this repo's limits; where they conflict with the playbook, these limits win
because they are stricter.

## 2. Read the repo's settings

Look in the repo's `AGENTS.md` for a "Frugal Fix loop" section. Use its values,
or these defaults:

| Setting | Default |
|---|---|
| Issue label | `frugal-fix` |
| New issues per run | 3 |
| Open fix issues at most | 5 |
| Minimum monthly savings | 1 (USD) |

The repo is the `origin` remote as `host/owner/name` (for example
`github.com/acme/shop`).

## 3. Limits on top of the playbook

- **Open cap.** Before step 1 of the playbook, count open issues in the repo
  that carry the label and a `Frugal-Fix:` line. Stop when the count is at the
  cap. Opening an issue counts toward it; reusing one does not.
- **Per-run cap.** Stop after that many new issues. Ask "fix list" for no more
  rows than you can work (the playbook's limit of 20 is a ceiling).
- **No files, no issue.** Skip a code fix whose `actionTarget.files` is empty.
- **No savings, no issue.** Pass the minimum as `minMonthlySavings` to
  "fix list". Fixes with no estimated savings (for example $0 or "Savings not
  estimated") are not worth a droid's run.
- **Judgment calls stay with people.** Skip a fix that has no patch ("fix
  patch" returns none, or "fix get" shows `proposedChanges.type: manual`) when
  its `savingsBasis.confidence` is `low`. These fixes ask for a review or an
  experiment first (for example "REVIEW PROMPT, not a confirmed waste" or an
  A/B test), which a droid can't decide on its own. List them in the summary
  as "needs a person".
- **Don't fold a fix without a patch into one with a patch.** When "fix
  related" finds a same-file-line fix that has no patch and the issue's main
  fix has one, don't fold it. Open it as its own issue, subject to the same
  checks and caps, with the `needs-human` label as well, so one PR never mixes
  a patch with a hand-written change.
- **Label** every issue you open with the issue label.

## 4. Issue body

Use only the sections the playbook lists (title, savings, basis,
preconditions, change, `Frugal-Fix:` lines), filled from Frugal's data:

- Quote values as Frugal returns them. Leave out a field Frugal returns empty
  or null (for example a null confidence) instead of writing "not specified".
- Preconditions are only the rows "fix get" returns, with their status. When
  there are none, write "None from Frugal." Never write your own check results
  as precondition rows or mark anything PASS that Frugal didn't.
- Copy considerations and manual steps from "fix get" as given. Don't add
  intake commentary, disclaimers or scope notes.
- Never change code, open branches or pull requests, or report outcomes.
  Implementing is `frugal-implement-fix`; outcomes are reported when the PR
  merges or is reverted.

## 5. Finish

Print one line per fix: the fix id, what happened (opened #N, reused #N, or
skipped and why) and the savings estimate as given. Treat these as estimates.
When this runs non-interactively, never ask questions: skip what is unclear and
say why.
