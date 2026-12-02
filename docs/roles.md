# Roles and responsibilities

Each workstream has explicit assignees. The framework has exactly **six standing roles**: Coordinator, Architect, PM, Engineer, Docs Lead, and Reviewer. QA is not a standing role; it is a mandatory **independent assignment** made for each candidate (see below). A role is a responsibility, not access or approval authority; the project's configuration grants those. One person or agent may hold several roles, except for the combinations listed below.

| Role | Responsibilities |
| --- | --- |
| Coordinator | Owns the workstream record. Challenges research and the sprint decision; locks the plan; grants, queues, and transfers the single editing session; arranges independent review and makes the independent QA assignment; performs the final read, independently of every author, the Reviewer, and the QA assignee of that head (exact base/head, authors, independence, receipt order, acceptance cases; recorded challenge and verdict); keeps the handoff current; escalates after the round cap. **Never edits the candidate**, not even a typo or a merge conflict. |
| Architect | Leads research; designs the approach and plan; assesses cross-cutting impact; records consequential architecture decisions with rationale and alternatives. |
| PM | Defines the problem, user outcomes, scope, priority, and acceptance criteria; allocates task and decision IDs; makes the sprint decision after independent plan review. Product ownership does not grant deployment authority. |
| Engineer | Holds the editing session when granted; implements within the granted paths; runs checks; records base, head, provenance, results, and limitations; releases the claim explicitly. |
| Docs Lead | Completes documentation for the change **before review starts**; keeps instructions discoverable and accurate; links decision IDs; curates learnings while keeping the original records. |
| Reviewer | Independently inspects the exact base/head against requirements, risks, evidence, and instructions; records findings, severity, and verdict in a receipt. Also used for independent plan review. |

## Repair authors

A repair author is a person or agent the Coordinator names to hold a transferred editing claim for specific paths after findings. The repair author is an **author** of the head they produce and carries the Engineer's implementation and recording duties for the transferred paths only. Being named a repair author does not make them the standing Engineer.

## Independent QA assignment

Independent QA is **mandatory** for every candidate, but it is an assignment, not a seventh standing role. For each exact base/head, the Coordinator assigns a QA tester: a person or agent who is not any author of that head (including repair authors), not the Reviewer of that head, and not the Coordinator who will perform its final read. The QA assignee independently tests that exact base/head against the acceptance cases and records commands, results, environment, and checks not run in a receipt. The assignment covers only the base/head it names; a new head needs a new, eligible QA assignment.

## Combinations that are not allowed

For the same workstream:

- **Review, QA, and final read of the same base/head by fewer than three separate people or agents.** The Reviewer, the QA assignee, and the Coordinator who performs the final read must be three different eligible signers, and none of them may be an author of that head.
- **Coordinator + Engineer** or **Coordinator + repair author.** The Coordinator's final read must be independent of all authors.
- **Coordinator final read + the Reviewer or the QA assignee of that head.**
- **Reviewer + any author of the head under review**, including repair authors.
- **QA assignment + any author of the head** (including repair authors), **QA assignment + the Reviewer of that head**, or **QA assignment + the Coordinator who performs its final read**, on the same exact base/head.
- **Plan reviewer + author of the plan.**
- For a repaired candidate, **the new reviewer + any reviewer of an earlier head**.
- Anyone approving a candidate they authored.

Using a different model, session, or title does not make someone independent. If the team is too small to meet these rules, record the gap and how the project's authority policy handles it. Do not quietly merge roles.

## Records

The PM allocates task and decision IDs. Whoever makes a decision records its context, choice, rationale, alternatives, and status. The Coordinator maintains the claim record and the session handoff, and every participant adds their actions, revisions, open risks, and next steps. The Docs Lead keeps records discoverable. Never put credential values or unnecessary private data in any record.
