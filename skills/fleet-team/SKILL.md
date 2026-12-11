---
name: fleet-team
description: Operating rules for a Claude session that is part of a fleet team on one task, as orchestrator, concierge or worker. Use when fleet tagged this session with a role, or when the user says this session is the orchestrator, concierge or worker for a task, and whenever a teammate's message arrives and you need to know what to do with it.
---

# Fleet team

A fleet team is several Claude sessions working on one task, each with a role:

| Role | Does | Talks to |
|---|---|---|
| **orchestrator** | records and dispatches the work; never builds it | workers, concierge |
| **concierge** | is the user's desk: queues what needs the user and shows it one item at a time | the user, orchestrator |
| **worker** | does one dispatched piece of work and reports back | orchestrator |

Read your role's file before doing anything else:
[orchestrator](references/orchestrator.md) · [concierge](references/concierge.md) · [worker](references/worker.md).
**`feature-workflow` is the worker's skill**: a worker builds its sub-task with it. The orchestrator and the concierge don't follow it, its orchestration, digest and decision-log rules included; this skill is their whole process. Where a worker's `feature-workflow` says to ask the human, the team routes it (see the worker's file).

## Find your role and your team

```bash
fleet status --json "$FLEET_INSTANCE_ID"   # your own row: role, task
fleet status --task <task>                 # your teammates, with roles and status
```

If fleet has no role for you, use the one the user gave you. If you have one and it disagrees with what the user said, the user wins. Run `fleet tag self --role <role> --task <task>` so the sidebar and your teammates agree.

## Messaging a teammate

- Send with `SendMessage`. Look the teammate up with `ListAgents` each time you send. Claude's session name can differ from fleet's title (`api-orch` against `API Orch`), and a session's address changes when it restarts.
- A delivery notice saying the message was **held** means it was not delivered. Tell whoever you report to; don't resend while it's held.
- One message carries one kind of thing: a task, a status report, a decision, or a question. Start it with that kind in capitals (`TASK:`, `STATUS:`, `DECISION:`, `QUESTION:`, `WAITING ON HUMAN:`) so the receiver can file it without reading it all.
- Quote the user's decisions word for word, and say where they were given.

## What the user sees

fleet lights a session's row when its turn ends, so the user knows to look:

- **A question asked with `AskUserQuestion` shows as waiting** (◐) and is always seen. Anything the user must decide or do goes through it.
- **In an orchestrator or concierge, a turn that a teammate's message started ends quiet** (idle, not lit) on a fleet build that rests agent-started turns. Write as if yours does. A plain-text reply in such a turn is seen only when the user comes by. That fits an FYI and is wrong for a decision.
- **While a question is open, teammates' messages wait behind it.** The session reads none of them until the user answers, urgent ones included. The orchestrator checks for this before sending anything urgent (see its file).
