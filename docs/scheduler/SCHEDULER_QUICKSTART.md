# Scheduler — integration quickstart

The scheduler runs **registered scheduler actions** on a schedule. It does not invoke arbitrary MCP tools, Protein commands, HTTP endpoints, or Logic rules from a task payload.

> **Correct action name:** `scheduler.create_task` — there is no `schedule_task` action.

---

## Create a project task

This example uses the registered `bots.retention_sweep` action. The caller needs the `scheduler` and `bots_run` capabilities, and the project must use Bots Fleet.

```json
{
  "action": "scheduler.create_task",
  "params": {
    "name": "Daily bot conversation retention",
    "task_type": "cron",
    "cron_expression": "0 4 * * *",
    "payload": {"action": "bots.retention_sweep"},
    "enabled": true
  }
}
```

| Field | Description |
|-------|-------------|
| `name` | Human-readable label |
| `cron_expression` | Standard five-field cron (`minute hour day month weekday`); UTC unless `timezone` is set |
| `task_type` | `cron` for recurring work; `once` with `run_at` / `execute_at` for a single run |
| `payload.action` | A registered scheduler action name |
| `payload` | Small validated inputs for that handler; project authority comes from the task row |
| `enabled` | Default `true` |

Aliases `cron` and `schedule` map to `cron_expression`; `run_at` maps to `execute_at`. For a tenant task, do not pass an arbitrary `project_id` inside the payload. The worker binds project scope from the stored task row.

The response contains the stored task `id` for later management; it is not a UUID.

For a custom tenant operation, register a project-scoped handler and declare an existing domain capability before creating the task. Billing renewal, generic field reset, report export, and arbitrary webhook delivery are not built-in scheduler actions.

---

## List tasks

```json
{
  "action": "scheduler.list_tasks",
  "params": { "project_id": 42 }
}
```

---

## Execute immediately (ad hoc)

```json
{
  "action": "scheduler.execute_task",
  "params": {
    "task_id": "task_20251230_125227_681021"
  }
}
```

---

## Other scheduler actions

| Action | Purpose |
|--------|---------|
| `scheduler.get_task` | Fetch task config |
| `scheduler.update_task` | Change cron, registered action payload, or enabled flag (authorization is rechecked) |
| `scheduler.cancel_task` | Cancel running execution |
| `scheduler.get_pool_tasks` | Worker pool queue |
| `scheduler.delete_pool_task` | Remove pooled work item |

Full list: [MCP_CAPABILITY_MATRIX.md](../MCP_CAPABILITY_MATRIX.md) § scheduler.

---

## Cron examples

| Expression | Schedule |
|------------|----------|
| `0 0 * * *` | Daily at midnight UTC |
| `0 9 * * 1` | Mondays 09:00 |
| `*/15 * * * *` | Every 15 minutes |
| `0 * * * *` | Hourly |

---

## Synergy

Logic rules and webhooks can emit domain events. To run a scheduled follow-up, register a project-scoped scheduler handler that consumes a validated event reference; the scheduler does not directly call a webhook or `logic.execute`. See [webhook-logic-scheduler.md](../explanation/synergies/webhook-logic-scheduler.md).

**Next:** [MCP_QUICKSTART.md](../MCP_QUICKSTART.md) · [logic/LOGIC_ENGINE_V2.md](../logic/LOGIC_ENGINE_V2.md)
