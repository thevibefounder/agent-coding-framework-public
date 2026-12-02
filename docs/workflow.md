# Workflow and controls

A **workstream** is one line of work that produces a candidate: a change at an exact **base** revision and an exact **head** revision, presented for approval. Every candidate goes through the same gates in every mode. For a small task the records may be a few lines each, but no gate is skipped.

```
Plan:    research -> research challenge -> design -> independent plan review
         -> PM sprint decision -> sprint challenge, lock, and grant
Build:   first edit (one active editing session) -> docs complete
Verify:  independent review + independent QA (order below) -> Coordinator final read
Act:     approval on exact base/head -> read back -> guarded execution -> handoff
```

## 1. Planning chain (before the first edit)

Complete these steps in order. No candidate bytes are written until step 6 is recorded.

1. **Research (Architect).** Gather proportionate evidence: problem, constraints, affected users, options. Record sources, dates, assumptions, and uncertainty.
2. **Research challenge (Coordinator).** The Coordinator questions gaps, weak sources, and missing options, and records the challenge and its resolution.
3. **Design (Architect).** Choose an approach and record consequential choices in the [decision log](../templates/decision-log.md). The result is a plan with a stable revision identifier.
4. **Independent plan review.** Someone other than the plan's author reviews that *exact* plan revision and records a [receipt](../templates/receipt.md). If the plan changes, the review applies only to the revision it names.
5. **Sprint decision (PM).** The PM sets scope, acceptance criteria, priority, and validation; allocates task and decision IDs; and decides whether the reviewed plan proceeds.
6. **Sprint challenge, lock, and grant (Coordinator).** The Coordinator challenges the sprint decision, locks the plan revision, and grants the editing session to a named Engineer by recording a [claim](../templates/claim-record.md).

If later evidence changes the plan, return to the earliest affected step and record why.

## 2. One active editing session per workstream

- A workstream has **at most one active editing session** at a time. Every other write request for that workstream is **queued** in the claim record, even if it touches unrelated paths.
- Read-only work (reading, inspecting, running tests that write nothing to the candidate) may run in parallel.
- **The Coordinator never edits the candidate.** That includes a typo or a merge conflict. The Coordinator sends every change to the active claim holder or, if there isn't one, grants a claim.
- The claim records the workstream, holder, granted paths, base, start time, status, and queue.
- If the project has no atomic locking mechanism, the claim is a **manual convention** and races remain possible. Say so in the project configuration rather than describing it as enforced.

**Transfer.** The holder stops editing; records the current head, any uncommitted state, evidence, and open issues; and explicitly releases the claim. The Coordinator transfers the claim, naming the exact paths, to the next queued request. The incoming holder explicitly accepts before editing. If the holder is unavailable, the Coordinator follows the documented recovery procedure, checks for concurrent changes, and records the reassignment. Neither a session ending nor silence counts as a transfer.

## 3. Build and documentation

The Engineer implements within the granted paths, runs appropriate checks, and records base, head, task and decision IDs, sources or generated material and their licenses where relevant, commands, results, environment, and checks not run. For uncommitted work, produce a stable snapshot or patch with a verifiable identifier; a branch name alone is not an immutable revision.

The Docs Lead makes sure documentation for the change is **complete before review starts**. Documentation is part of the candidate and is reviewed and tested with it.

## 4. Review, QA, and Coordinator final read

A candidate needs three passing [receipts](../templates/receipt.md), all naming the same exact base and head. They must come from **three separate eligible signers**: no one signs more than one of the three, and none of them is an author of that head.

| Receipt | Who | Must not be |
| --- | --- | --- |
| Independent review | Reviewer | Any author of that head, including repair authors |
| Independent QA | QA assignee (an independent assignment, not a standing role) | Any author of that head, the reviewer of that head, or the Coordinator who performs its final read |
| Final read | Coordinator | Any author of that head, the reviewer of that head, or the QA assignee of that head |

**Order.**

- **Clean candidate** (no earlier failed receipt in this workstream): review, then QA, then the final read.
- **Repaired candidate** (head produced in response to findings): QA first, then a **different, fresh reviewer** who has not reviewed earlier heads of this workstream, then the final read.

Independence means a genuinely separate assessment, with access to the actual change and evidence and freedom to raise findings. A different model, session, or title alone does not make someone independent.

**Final read.** The Coordinator checks that every receipt names the same base and head. They also confirm who authored that head and that the independence rules hold, including that the reviewer, the QA assignee, and the Coordinator are three separate signers and none is an author. They also confirm that the receipts came in the required order, and that the acceptance cases are covered. Then they record a challenge (what could still be wrong) and a verdict. Only a passing final read lets the candidate go to approval.

## 5. Invalidation

Receipts and approvals cover only the exact base and head they name. Any of the following invalidates them, and the affected gates run again:

- a new head (any commit, rebase, amend, or squash);
- a changed base;
- changed dependencies, lockfiles, generated files, or environment that the result relies on;
- uncommitted (dirty) bytes in the working copy that are not part of the named head.

Earlier results may inform the new assessment, but they do not certify the new revision.

## 6. Approval and guarded execution

A passing final read is advice to the applicable authority, not release approval. Approval comes from whoever the project's authority policy names. That can be a human or an explicitly delegated authority acting within its written scope. This framework adds no approval steps beyond that policy. Record who approved, the action, the **exact base and head**, the time, and any conditions. Staging approval never implies production approval.

Immediately before the protected action, **read back** the inputs: current base, current head, and clean working state. Proceed only if they match the approval. Where the tool supports it, make the action conditional on the approved head, for example a merge that fails if the head has moved. Keep the execution record separate from the approval; an approval is not evidence that anything ran.

## 7. Repairs and the three-round cap

A **round** is one cycle of finding, fix, and retest against a candidate head.

- Repair flow: the current holder releases the claim; the Coordinator transfers the exact paths to a named repair author, who explicitly accepts; the repair author produces a new head and follows the build and recording duties in section 3 for those paths. The repair author is now an **author** of that head and cannot review it, QA it, or perform its final read. Holding a transferred claim does not make the repair author the standing Engineer.
- The repaired head follows the repaired-candidate order: QA first, then a different fresh reviewer, then the final read.
- The count belongs to the workstream. Changing the head, branch, reviewer, repair author, or session **does not reset it**.
- After the third round without three passing receipts, stop. The Coordinator pauses the workstream and escalates to the designated authority. That authority can decide the point, accept a specific documented risk within its authority, or change the scope. Stop sooner if progress stalls or the risk warrants it.

## 8. Credentials and evidence handling

- Refer to credentials only **by local reference**, such as an environment variable name or a secret-store path. Never read, print, echo, dump, or paste credential values into prompts, model context, logs, commits, or receipts.
- When redacting, replace the sensitive value **in place** with a placeholder such as `[REDACTED]` and keep the rest of the evidence. Do not replace evidence with a summary.
- If a credential is exposed, report it, then revoke or rotate it under the project's incident process.
- In every report, keep **practice followed** ("we did not print the token") separate from **enforcement verified** ("the logging filter was tested and blocks it"). Do not present a manual convention as an enforced control.

## 9. Finish and handoff

Record the final base and head, receipts, approvals and their scope, actions actually performed, outstanding risks, and next owner in a [handoff](../templates/handoff.md). Release the claim explicitly. Capture useful learnings with links to the task and decision records, and keep observations separate from assumptions.
