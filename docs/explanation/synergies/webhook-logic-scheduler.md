# Synergy: webhook → logic + scheduler

**Domains:** `webhooks.*`, `logic.*`, `scheduler.*`

Register inbound webhooks and attach Logic Engine rules for validation/enrichment. The scheduler does not invoke arbitrary webhooks or `logic.execute`; a timed follow-up requires a registered project-scoped scheduler handler with an existing capability, canonical task project binding, and idempotent effects.

See [logic/LOGIC_ENGINE_V2.md](../../logic/LOGIC_ENGINE_V2.md) and [scheduler/SCHEDULER_QUICKSTART.md](../../scheduler/SCHEDULER_QUICKSTART.md).
