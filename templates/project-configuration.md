# Project configuration

Keep this in the project's own repository, not in the framework copy. Never put credential values here.

## Framework pin

- **Framework origin:**
- **Pinned revision (immutable):**
- **Pin last reviewed:**

## People and roles

| Role | Assignee (person or agent) | Backup |
| --- | --- | --- |
| Coordinator | | |
| Architect | | |
| PM | | |
| Engineer(s) | | |
| Docs Lead | | |
| Reviewer pool | | |

**Independent QA assignment** (not a standing role; the Coordinator assigns it per exact base/head to someone who is not an author of that head, not its Reviewer, and not the Coordinator who performs its final read):

| Eligible QA assignees | Backup |
| --- | --- |
| | |

- **Repair authors:** named per transfer in the claim record. A repair author is an author of the head they produce and does not become a standing Engineer.
- **Final-read independence:** review, QA, and final read of the same base/head need three separate eligible signers. Who performs the final read if the Coordinator or backup has reviewed, tested, or authored that head:
- **Optional model or tool mapping per role:**
- **Known gaps in role independence and how they are handled:**

## Authority policy

- **Project owner / final authority:**
- **Who may approve merge to the main line:**
- **Who may approve staging actions (scope, limits):**
- **Who may approve production actions (scope, limits):**
- **Delegations (to whom, scope, expiry, how revoked):**
- **Actions that always need a human:**

## Records

| Record | Location | Maintained by |
| --- | --- | --- |
| Claim records | | Coordinator |
| Plan and decision log | | Architect / PM |
| Receipts (plan review, review, QA, final read) | | Each signer |
| Handoffs | | Coordinator |
| Learnings | | Docs Lead |

## Validation

- **Test and check commands:**
- **Environments:**
- **How the revision is identified (e.g. commit hash):**
- **How skipped checks are reported:**

## Controls: manual or enforced

| Control | Manual or enforced | If enforced: how verified, and when |
| --- | --- | --- |
| One active editing session per workstream | | |
| Coordinator does not edit the candidate | | |
| Reviewer, QA assignment, and final-read independence (three separate signers) | | |
| Receipt order and final read | | |
| Read-back of base/head before protected action | | |
| Credentials kept out of logs and model context | | |

## Credentials (references only)

| Purpose | Reference (env var name or secret-store path) | Least-privilege scope | Rotation / incident contact |
| --- | --- | --- | --- |
| | | | |
