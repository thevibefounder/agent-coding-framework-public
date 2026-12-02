# Receipt

Use one receipt per gate: plan review, review, QA, or final read. A receipt covers only the exact revisions it names. A new head, a changed base, changed dependencies, or dirty working bytes invalidate it.

- **Receipt type:** plan review / review / QA / final read
- **Workstream and task IDs:**
- **Signer and role (or QA assignment):**
- **Base revision:**
- **Head revision (or plan revision):**
- **Authors of this head (including repair authors):**
- **Independence statement:** I did not author this head. For review: I am not its QA assignee or final reader. For QA: I did not review this head and am not its final reader. For final read: I did not review or QA this head. For a fresh reviewer: I did not review earlier heads.
- **Candidate state:** clean / repaired (round _ of 3)
- **Scope checked:**
- **Commands, methods, and environment:**
- **Results:**
- **Checks not run, and why:**
- **Findings (severity, location, disposition):**
- **Practice followed vs enforcement verified:**
- **Verdict:** pass / hold

## Final read only

- **All receipts name this same base/head:** yes / no
- **Receipt order matches clean or repaired sequence:** yes / no
- **Reviewer of this head:**
- **QA assignee of this head:**
- **Reviewer, QA assignee, and Coordinator are three separate signers, none an author of this head:** yes / no
- **Acceptance cases covered:**
- **Challenge (what could still be wrong):**

Redact sensitive values in place (for example `[REDACTED]`), and keep the surrounding evidence. Do not replace evidence with a summary.
