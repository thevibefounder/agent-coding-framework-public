# Coding Agents Framework

A practical, vendor-neutral way to coordinate coding agents and people on a shared project. It defines roles, a planning chain, a single editing session per workstream, independent review and QA, a Coordinator final read, and approval on exact revisions. It works with any tool that can follow written instructions. It does not require a particular model, chat service, device, or subscription.

These are **operating procedures**, not automatic enforcement. Each control is a manual convention unless your project configures and verifies tooling for it. A role is an assignment of responsibility; it does not prove anyone has the authority or access to act.

## Quick start

1. **Pin it.** Copy or reference this framework at an immutable revision. Fill in [`templates/project-configuration.md`](templates/project-configuration.md) in your own repository: roles, authority policy, record locations, test commands, and which controls are manual or enforced.
2. **Tell your agent.** Paste a starting prompt from the [adoption guide](docs/adoption.md#starting-prompts). The shortest version is:
   > Use the Coding Agents Framework at [pinned revision]. Read README.md, docs/roles.md and docs/workflow.md. Your role is [role] on workstream [name]. Do not edit until the Coordinator records a grant for you. Refer to credentials by name only. Report exact base/head, checks run, and checks not run.
3. **Plan before editing.** Research, Coordinator's research challenge, design, independent plan review, PM sprint decision, then the Coordinator's sprint challenge, lock, and grant.
4. **Edit in one session.** Each workstream has one active editing session, recorded in a [claim record](templates/claim-record.md). All other write requests are queued. Read-only inspection and tests can run in parallel. The Coordinator never edits the candidate.
5. **Verify on one exact base/head.** Docs are complete before review. Then come three [receipts](templates/receipt.md) from three separate signers, none of them an author: independent review, independent QA, and the Coordinator's final read. For a repaired candidate, QA goes first, then a fresh reviewer. After three repair rounds without a pass, escalate.
6. **Act and hand off.** Get approval under your project's authority policy for that exact base/head. Read the inputs back right before the action, record what actually ran, and write a [handoff](templates/handoff.md).

**Small tasks** go through the same gates. Only the records shrink: a few lines per step is fine, but no step is skipped.

## Contents

- [Adoption and configuration](docs/adoption.md): starting prompts, new and existing projects, pinning and updates, manual vs enforced controls, credentials.
- [Roles and responsibilities](docs/roles.md): six standing roles, the mandatory independent QA assignment, and the combinations that are not allowed.
- [Workflow and controls](docs/workflow.md): planning chain, editing session, receipts and their order, invalidation, guarded execution, repairs, evidence handling.
- [Scenarios](docs/scenarios.md): worked examples.
- Templates: [project configuration](templates/project-configuration.md), [claim record](templates/claim-record.md), [receipt](templates/receipt.md), [handoff](templates/handoff.md), [decision log](templates/decision-log.md).
- [MIT license](LICENSE).

## Principles

- One authoritative record for instructions, ownership, decisions, and revision state, at a named location.
- Independence is a real separate assessment. A different model, session, or title is not enough.
- Evidence names the exact base and head, the methods, results, and limitations. Any change to head, base, dependencies, or working bytes invalidates earlier receipts and approval.
- Approval belongs to the authority your project names. Review, access, and passing tests do not authorize a release, and this framework adds no approvals beyond your policy.
- Credentials are used by reference only, and their values never enter prompts, logs, or records.
- Keep "practice followed" separate from "enforcement verified".
