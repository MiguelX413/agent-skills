---
name: design-to-delivery
license: AGPL-3.0-only
description: Design software through interactive questions, record the agreed contract, and deliver changes one reviewed and locally verified commit at a time. Use when the user wants to settle a design before implementation and carry it through in small commits.
metadata:
  author: MiguelX413
  repository: https://github.com/MiguelX413/agent-skills
---

# Design to delivery

Work in two phases: settle the design with the user, then implement the approved
contract in coherent increments. Resume the current phase when invoked midway
through an existing task; preserve decisions and authorization already given.
Use the host's available tools without depending on a particular vendor, model,
question interface, CI provider, or programming language.

## Establish context

Read the relevant code, repository instructions, existing specifications, and CI
configuration. Check the working tree and identify unrelated user changes.
Investigate facts yourself; reserve questions for choices the user must make.
Do not make the user repeat decisions that the conversation or project records
already settle.

Establish a decision-record path, using an existing document when suitable or
`docs/design-decisions.md` otherwise. Respect local ignore rules; do not force
private notes into version control. A tracked specification may be appropriate
for the resulting public contract.

## Settle the design interactively

Treat decisions as a dependency tree. Start with scope and observable behavior,
then work outward to syntax or interfaces, data ownership, failure and recovery,
compatibility, resource limits, and acceptance criteria where relevant.

Ask in small numbered batches. Every question in a batch must be answerable
without assuming the answer to another question in that batch. For each:

- Explain the concrete choice, with an example where useful.
- Give a recommendation and the tradeoff that matters.
- Make “yes” accept that recommendation when the question is binary.
- Allow the user to propose a different answer.

Ask through the host's interactive question interface whenever one is available.
Use ordinary chat only when there is none.
Wait for answers before deciding dependent questions. If the user asks for pros
and cons, explain them before seeking a choice. Recommendations remain proposals
until accepted. Do not silently interpret an ambiguous answer as agreement.

After each round, update the decision record with accepted decisions, deferred
scope, unresolved questions, and any superseded decision that affects the current
contract. Keep proposals distinguishable from settled choices. Use concrete,
plain language; avoid a transcript of every conversational exchange.

Continue until the agreed scope has no material unresolved decisions. Summarize
the contract and proposed commit sequence, then ask whether to implement. During
design, change only the requested notes or specifications. Do not implement
before confirmation. If implementation is already explicitly authorized for
that contract, proceed without asking for the same permission again.

## Deliver one increment at a time

Use this sequence for each coherent change:

1. Implement the smallest useful part of the approved contract, including the
   tests, documentation, and examples needed for that part.
2. Review **all current uncommitted changes**, including untracked files, against
   the contract and repository conventions. Distinguish unrelated user changes
   and leave them out of the commit.
3. Fix review findings and run the applicable CI checks locally.
4. Commit the reviewed, passing increment with a concise message.
5. Push it when authorized, verify the push succeeded, then start the next
   increment.

Do not implement all increments first and split them into commits afterward.
Each intermediate commit must be coherent and pass its checks. Settle whether
committing and pushing are authorized before those actions; invoking this skill
alone does not authorize publishing. If push is part of the agreed sequence and
fails, resolve it or report the blocker before continuing dependent work. Never
force-push or rewrite history without authorization.

### Review before every commit

Check correctness, soundness, ownership and lifetime assumptions, boundary cases,
error recovery, and relevant resource limits. Look for simpler solutions within
the agreed scope. Avoid unrelated refactors and abstractions for hypothetical
future needs.

Check documentation, comments, and examples against actual behavior. Match the
repository's voice: prefer precise explanations and examples over generic
assurances, repeated summaries, or inflated prose. Add comments where they explain
a constraint or intent that the code does not make clear.

Use independent review if useful and available, but do not require multiple
agents or a particular review tool. Resolve concrete findings before committing.
If a fix materially changes the design, return to the user for that decision.

### Verify the actual workflow locally

Read the CI configuration and run its applicable commands with matching flags,
including formatting, strict linting, tests, and documentation checks where
configured. Do not assume the checks from another repository apply here.

Add meaningful regression tests for fixes and edge-case tests for new behavior.
For risky parsing or recovery code, targeted stress checks may help expose
panics, lack of progress, invalid spans, or broken limits. Report what was tested;
do not describe generated examples as exhaustive proof.

Never make checks pass by weakening lint preferences, disabling tests, reducing
coverage, or changing CI expectations without an explicit design decision.
Fix the implementation instead. Re-run checks affected by fixes. When the final
increment passes its required checks, proceed to commit rather than repeating
unchanged checks without a reason.

If a required check cannot run locally, state exactly what is blocked and why.
Do not claim it passed or substitute an unrelated check. Ask for a decision if
that blocker prevents the agreed commit sequence. Remote CI is additional
verification; it does not replace the requested local checks. Wait for remote
runs only when the user requests it or the agreed workflow requires it.

## Keep continuity and finish clearly

Keep the decision record and implementation status current. After an interruption,
inspect the actual working tree and commit/push state before resuming; do not
recreate completed work or assume a partially executed command succeeded.

Honor later corrections without losing the original objective. A status question
does not cancel ongoing work; an explicit pause or change of task does.

At completion, report the delivered behavior, commit identifiers, actual check
results, push status, and any remaining limitations. Distinguish committed work,
uncommitted user changes, deferred design choices, and blocked work. Do not begin
a new feature merely because the agreed scope is complete.
