# Scenarios

## A small bug fix

A PM describes a reproducible failure and the expected behavior. The planning chain is short but complete, and runs in this order before any edit. The Architect researches the cause. The Coordinator challenges that research. The Architect designs the fix approach as a plan revision. A separate reviewer reviews that exact plan revision. The PM allocates the task ID and makes the sprint decision. The Coordinator challenges that sprint decision, then locks the plan revision and grants the editing session to an Engineer. Only then does editing start. The Engineer fixes the bug, and the Docs Lead updates any affected docs. If the Engineer and Docs Lead are different editing sessions, the Engineer explicitly releases, the Coordinator transfers the exact docs paths, and the Docs Lead accepts before editing; a single session holding both roles needs no transfer. The Engineer then **submits** the exact base/head with test results. Because the candidate is clean, a Reviewer checks it first, then a separately assigned QA tester, who neither authored nor reviewed it, tests the same base/head, and finally the Coordinator, who neither authored, reviewed, nor tested it, does the final read. The applicable authority then decides whether to merge. Immediately before merging, someone reads back that the head and base still match the approval.

## A second request arrives mid-work

While an Engineer holds the editing session, someone asks for an unrelated config change in the same workstream. The Coordinator queues it in the claim record. Others may read code and run tests in parallel, but nobody writes until the Engineer releases and the Coordinator grants the next request.

## A repair after findings

The QA assignee finds a failing acceptance case. That finding starts round 1. The Engineer releases the claim, and the Coordinator transfers the exact affected paths to a repair author. The repair author produces a new head and is now one of its authors, so they cannot review or test it. The repaired candidate is checked in repaired order. A QA assignee who neither authored nor reviewed it tests first. Next comes a **fresh** reviewer who did not review earlier heads, then the Coordinator's final read. Receipts for the old head do not carry over. This first repair and retest completes round 1. If it ends with three passing receipts, the candidate proceeds; if a new finding remains, round 2 begins, and so on. After three unsuccessful finding, fix, and retest cycles, the Coordinator pauses the workstream and escalates to the designated authority instead of starting a fourth. The count belongs to the workstream: switching heads, branches, reviewers, repair authors, or sessions does not reset it.

## A design choice during a sprint

Research shows two viable approaches. The Architect records the options and a recommendation, the Coordinator challenges the research, and a separate reviewer reviews the exact plan revision. The PM allocates a decision ID and makes the sprint decision. If new evidence later reverses the choice, work returns to the earliest affected planning step, and an amended decision record explains why.

## A handoff and a deployment

An Engineer must leave mid-task. They stop editing, record the current head and outstanding checks, and release the claim. The Coordinator transfers it, and the next Engineer accepts it before editing. After the review, QA, and final-read receipts all name the same base/head, a staging authority may approve a staging action within its scope. Production is a separate decision. If the base moves before the action, the receipts and approval are invalid, and the gates run again on the new base/head. The execution record shows what actually happened; an approval alone is not evidence of deployment.
