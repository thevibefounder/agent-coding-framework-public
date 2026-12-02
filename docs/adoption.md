# Adoption and configuration

## Starting prompts

Paste one of these into the instructions or first message of whichever agent you use. Replace the bracketed parts. They work with any assistant that can read files.

**One task**

```text
Use the Coding Agents Framework at [path or URL, pinned revision] for this task.
Read README.md, docs/roles.md and docs/workflow.md first. Your role: [role].
Workstream: [name]. Claim record: [location]. Do not edit until the Coordinator
has recorded a grant for you. Refer to credentials only by name; never print
their values. Report the exact base/head, checks run, and anything not run.
```

**New project**

```text
Set up this repository to use the Coding Agents Framework at [pinned revision].
Copy templates/project-configuration.md to [location] and fill it in with me:
roles, authority policy, record locations, test commands, and which controls are
manual versus enforced. Do not create credentials or change permissions. Propose
the file; do not commit it until I confirm.
```

**Existing project**

```text
Adopt the Coding Agents Framework at [pinned revision] in this repository without
changing existing permissions, branch protection, or deployment behavior.
Inventory current instructions, workflows, and decision records (read-only),
list conflicts with the framework, then copy templates/project-configuration.md
to [project-owned location] and draft that copy, leaving the shared template
unchanged. Link existing records instead of copying them. Record secret storage
by location or reference only, never secret values. Mark each control as manual
or enforced, and say how you verified any enforcement.
```

## New projects

1. Put the project and its instructions under version control. Choose durable locations for claim records, receipts, the decision log, handoffs, and learnings.
2. Pin this framework at an immutable revision, and fill in a copy of the [project configuration template](../templates/project-configuration.md).
3. Assign the [roles](roles.md) while respecting the combinations that are not allowed. Record the authority policy, with staging and production listed separately. Start with minimal access.
4. Set up validation commands and a safe environment. Run one small change through the full [workflow](workflow.md), then adjust the configuration.

## Existing projects

Inventory existing instructions, workflows, branch protections, deployment rules, secret storage (locations only, never values), and decision records. Choose one authoritative location for each kind of record, and link existing records instead of copying or erasing their history. Resolve conflicting instructions with the project owner and record the decision. Introduce the workflow on one bounded workstream without silently changing permissions or deployment behavior. Document gaps between this framework and the controls actually in place.

## Source of truth and updates

The pinned framework revision is the source of truth for generic guidance. The project configuration is the source of truth for assignments, authority, and record locations. Higher-priority instructions and human authority still govern. Do not put private project data into a shared framework copy.

Copies do **not** update themselves. To update, a maintainer proposes the new revision, compares the changes, and checks compatibility with local instructions and automation. They record the decision, then update the pin. The pin update is a candidate like any other, with the same gates. To roll back, deliberately restore an earlier pin. An unpinned branch is not an approved version.

## Manual controls versus enforcement

Unless the project configures tooling, every control in this framework is a **manual convention**. That includes the single editing session, the receipt order, and the read-back before action. The framework cannot grant permissions or guarantee that any tool implements a control. For each control, record whether it is manual or enforced. If you say it is enforced, say how that was verified, such as a test or a configuration read-back. Automate only where it is useful and within your authority. No particular provider, model, or paid service is required.

## Credentials

- Store credentials in the project's approved secret store. In configuration, prompts, and records, refer to them **by local reference only**, such as an environment variable name or a secret-store path.
- Agents and people must not read, print, echo, or dump credential values. Keep values out of model context, logs, commits, examples, and receipts.
- Use least privilege, and inject credentials only where they are needed. A credential is access, not approval.
- If a value is exposed, redact it in place, report it, and revoke or rotate it under the incident process.
