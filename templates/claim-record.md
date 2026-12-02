# Claim record

One record per workstream. The Coordinator maintains it. At most one row in **Active** at a time; every other write request goes in **Queue**, even if it touches unrelated paths. Read-only inspection and tests do not need a claim.

## Workstream

- **Workstream ID and title:**
- **Task and decision IDs:**
- **Locked plan revision:**
- **Base revision:**
- **Repair rounds used (of 3):**

## Active

| Holder | Granted paths | Granted by / at | Base | Status |
| --- | --- | --- | --- | --- |
| | | | | |

## Queue

| Requested by | Purpose | Paths | Requested at |
| --- | --- | --- | --- |
| | | | |

## History (append only)

| Time | Event (grant / release / transfer / recovery) | From | To | Head at event | Notes |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

The Coordinator never appears as a holder. A release records the current head, any uncommitted state, and open issues. A transfer is complete only when the incoming holder accepts it.
