---
name: frugal-implement-fix
description: >
  Implements one Frugal fix from a GitHub issue opened by Frugal intake (an
  issue whose body has a "Frugal-Fix:" line) and opens a pull request. Use when
  asked to implement, apply or work on a Frugal fix issue.
---

# Implement a Frugal fix from its issue

Input: an issue number or URL (`$ARGUMENTS` when invoked as a command). Work
from the issue: it carries the patch, preconditions and savings basis, so this
works without Frugal. Use Frugal when it is connected to check the fix is
still active.

1. **Read the issue** with `gh issue view <n> --json number,title,body,url,state,labels`.
   Collect every `Frugal-Fix: <id>` line on a line of its own. Stop if there is
   none, the issue is closed, or it has the `needs-human` label.
2. **Check it is still wanted.** If the `frugal` MCP server is connected, call
   `fix get` for each id. Stop and comment on the issue when a fix is ignored,
   resolved, fixed or `not_found`.
3. **Branch** from the up-to-date default branch (fetch it first):
   `droid/frugal-fix-<n>`. If it exists with an open PR, stop and say so.
4. **Check preconditions** listed in the issue against the code on that
   branch, which is the code the patch goes into. If one fails, the fix does
   not apply (step 7).
5. **Apply the change.** Write the issue's patch to a temporary file and run
   `git apply --check` first. If it applies, `git apply`. If it is stale, make
   the same change by hand, keeping its intent and scope. If the issue has no
   patch, make the change its manual steps describe by hand, the same way.
   Change nothing else.
   Run the repo's tests or checks for the files you touched if the repo says how.
6. **Commit and open the PR.** Follow the repo's `AGENTS.md` for commit
   trailers, PR title and PR body rules, and always end every commit message
   with one `Frugal-Fix: <id>` trailer per fix as well. The PR body says
   `Closes #<n>`, states the savings estimate from the issue as an estimate,
   and says how the change was checked. Push and run `gh pr create`. Do not
   merge.
7. **When it does not apply,** don't open a PR. Comment on the issue with the
   precondition or patch problem. If Frugal is connected, call `fix ignore`
   with `reasonCode: "does_not_apply"` and the reason only for each id whose
   precondition or patch failed.

Finish with one line: the PR URL, or why there is none.
