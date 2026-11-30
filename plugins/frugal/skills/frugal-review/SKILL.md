---
name: frugal-review
description: >
  Use when the developer has finished drafting a plan and is about to present
  it, or is preparing a branch or pull request for review. Offers a Frugal
  cost-trap review of the plan or the branch diff. Offer only: never run a
  review without the developer saying yes, and never block on the answer.
---

# Offer a Frugal cost review

This skill decides *when* to offer a review. What the review does is served by
Frugal with the playbook, so do not restate it here.

1. Ask ONE question: does the developer want a Frugal cost-trap review of the
   plan (or of the branch's changes) before it goes out? Offer a plain "No".
   If they decline or don't answer, stop and say nothing further about Frugal.
   When invoked as `/frugal-review`, the developer has already said yes: skip
   the question.
2. On yes, start the `frugal-reviewer` droid with the Task tool. Start a fresh
   task for every review. In the prompt, say whether it is a plan review or a
   branch review, and either include the full plan text or tell it to produce
   the branch diff with git, and pass the Frugal `projectId` if you know it.
   Don't load the playbook yourself; the reviewer does. Wait for its result.
3. It returns review JSON. Present its findings and ask its questions, then map
   the answers and run the report commands exactly as the playbook's own tail
   in that result describes (for example `report scan-feedback`).
4. Never hold up the plan, the branch or the push on the review.
5. If the `frugal` MCP server is not connected, present the plan as is and do
   not mention Frugal. When invoked as `/frugal-review`, say in one line that
   Frugal is not connected instead.

Stay inside the trigger: finalizing a plan, or preparing a branch or PR. Not
general coding, builds, tests or repo questions.
