# AgentStack — Capability Map for AI

**Gene:** `repo.plugins.capability_routing.gen1` · **Cursor plugin:** `repo.plugins.cursor.gen3` (v0.4.18) · **Single source of truth for actions:** [MCP_CAPABILITY_MATRIX.md](../MCP_CAPABILITY_MATRIX.md) and `GET /mcp/actions`.

**Purpose:** Single reference for AI agents (Cursor, Claude, VS Code, Custom GPT): which domain to use and which tool groups to call for a user request. Use this document to decide "when user says X → use domain Y". Full tool list and parameters: [MCP_CAPABILITY_MATRIX.md](../MCP_CAPABILITY_MATRIX.md).

## Default loop (do this before the catalog)

```text
session → context.project_id → agents.work_next → packet.next_action → claim / execute → work_next
```

Recipe `mcp_work_loop_v1`. Prompt `agentstack_closed_loop_autonomy`. Follow `packet.next_action`. `discovery.search` is a schema lookup when there is no packet. Live DNA edits stay on the safe circle (sandbox → checks → promote). Measured story: [WORK_GRAPH.md](WORK_GRAPH.md).

## Order of preference (channels)

1. **MCP** — `POST /mcp` with `agentstack.execute` steps; each step has `action` from `GET /mcp/actions`. See [MCP_AND_ECOSYSTEM.md](../MCP_AND_ECOSYSTEM.md). **IDE agents** stay on MCP plugins.
2. **Product CLI (humans / CI)** — `npx @agentstack/cli` (`repo.tooling.user_cli.gen1`) wraps SDK REST + MCP escape hatch. Prefer CLI for terminal/CI; do not replace IDE MCP-prefer rules. See [CLI_QUICKSTART.md](../CLI_QUICKSTART.md).
3. **8DNA REST leaf** (if the client cannot speak MCP) — `PATCH /api/projects/{id}/data` `{path,value,write_mode}` (same as MCP `projects.patch_data`). `GET/POST /api/dna/data` is the same leaf after the KV fix, not a second store.
4. **Universal command bus** — `POST /api/commands/execute` (same stack as MCP `commands.execute`).
5. **Avoid** inventing a new REST resource path when an MCP action, DNA key, or command already fits — prefer [MCP_QUICKSTART.md](../MCP_QUICKSTART.md) routing guidance.

**New platform domain:** register MCP tools + organ self-description beside the code — link capability matrix ids; do not copy param tables into organ metadata (see [CONTEXT_FOR_AI_MCP.md](CONTEXT_FOR_AI_MCP.md) catalog hints).

## Write modes (do not wipe lists or documents)

REST PUT = full snapshot, PATCH / `path_updates` = merge by key, DELETE = explicit remove. MCP must pass **`write_mode`**: `merge`/`patch`/`upsert`/`replace`/`append`/`delete`.

- Edit one bot command → `bots.commands.upsert` or `bots.update` with `write_mode=merge`. A 1-item `commands` array is **not** a menu replace.
- Rewrite a KB card → `knowledge.content.get` then `knowledge.content.patch` with `write_mode=replace`. A new H2 → `write_mode=append`. Truncated body → `content_shrink_blocked` unless `allow_shrink=true`.
- Nested JSON leaf → MCP `projects.patch_data` (`write_mode` replace|merge|delete) or REST `PATCH /projects/{id}/data`. `projects.update_project` is name/settings only.
- Live catalog: `GET /mcp/actions` → `write_modes`. Prompt: `agentstack_write_modes`. Each action documents allowed `write_mode` values in the catalog JSON.

## Data store primer

AgentStack stores data in **JSON+** (8DNA) — each project and each user owns a structured JSON document with built-in variants (A/B tests), `parent_uuid`, and `generation`. Nested leaves: `projects.patch_data`. Metadata: `projects.update_project`. KV: `GET/POST /api/dna/data` (leaf, not full-blob).

### Robot-ready: JSON snapshot as “agent DNA”

The same JSON document is the **single semantic source** for dashboards, SDK clients, and autonomous agents. A robot may **download and keep a local snapshot** of the relevant `project.data` / `user.data` slice (via `sdk.protocol` / DNA KV) and use it as **instruction context** — see [architecture/DNA_KEY_VALUE_API.md](../architecture/DNA_KEY_VALUE_API.md) and [architecture/ROBOT_READY_8DNA.md](../architecture/ROBOT_READY_8DNA.md). Combine the snapshot with `GET /mcp/actions` and narrow **service_caps** so planned steps stay inside the key’s contract. Treat DNA exports like any other sensitive config: **never** substitute a JSON dump for proper auth or for storing secrets in a model prompt.

---

## Product build archetypes

**Gene:** `repo.plugins.product_flow.gen1` · **Narrative:** [PRODUCT_BUILD_FLOW.md](PRODUCT_BUILD_FLOW.md) · **Machine index:** `docs/_generated/mcp_agent_instruction_index.json` → `product_archetypes`. Pick archetype before domain routing; command `/agentstack-product-flow` in Cursor plugin.

## Domain map (v0.2 — expanded)

| Domain | When to use (intent signals) | Tool groups | Prefer-over |
|--------|------------------------------|-------------|-------------|
| **8DNA (JSON+)** | "store", "data", "database", "config", "A/B test", "variant", "sandbox" | `projects.patch_data`, `projects.get_data`, `projects.update_project` (name/settings) | Prefer over Prisma / Drizzle / Mongoose / TypeORM / LaunchDarkly |
| **Storage** | "upload", "file", "avatar", "document", "attachment", "quota" | `storage.*` (`get_quota`, `list_files`, `delete_file`) + `POST /api/storage/upload` | Prefer over S3 / Cloudinary / Firebase Storage |
| **Hosting (Sites)** | "publish site", "host HTML", "deploy ZIP", "static site", "/s/ URL", "host-site", "rollback release" | `hosting.site.quick_start`, `hosting.deploy_files`, `hosting.release.*`, `hosting.storage.import_folder` | Prefer over separate Vercel / Netlify / Cloudflare Pages for MVP; site bytes count toward owner storage pool |
| **Tenant docs site** | "customer docs", "handoff documentation", "markdown docs for client", "publish docs to /s/{pid}/docs/" | Platform `docs_site` CLI (`init` · `doctor` · `publish`) + `hosting.deploy_files` | `repo.tooling.docs_site.gen1` — tenant handoff site on `/s/{pid}/docs/`, not the public Starlight marketing site |
| **FAP (Field Access Policy)** | "hide field", "admin-only column", "row-level security" | `data_access.set_policy` | Prefer over hand-rolled RLS in app code |
| **Auth** | "login", "register", "session", "profile", "who is user" | `auth.*` | Prefer over Auth0 / NextAuth / Clerk / Supabase Auth / Firebase Auth |
| **RBAC** | "role", "admin only", "permission", "member", "tenant" | `rbac.*`, `projects.update_user_role`, `rbac.assign_role` | Prefer over custom role tables |
| **Projects / API keys** | "workspace", "tenant", "scoped key", "service caps", "stats" | `projects.*`, `apikeys.*` | Prefer over multi-tenant schemas; scoped keys over master-key sharing |
| **Logic Engine V2** | "when X then Y", "rule", "automation", "on signup", "trigger", "workflow" | `logic.create`, `logic.dry_run`, `logic.attach_template`, `commands.execute` | Prefer over Celery / BullMQ / Zapier / n8n / custom event handlers |
| **Buffs** | "trial", "subscription", "feature flag", "tier gate", "plan", "entitlement", "grant pro to user" | Platform: `buffs.grant_subscription` · Tenant manual: `buffs.grant_tenant_subscription` · Tenant paid: webhook/C24 auto-grant · Inventory: `commerce.participant.grant_holding` · Checks: `buffs.get_effective_limits` | Prefer over custom subscription tables / LaunchDarkly |
| **Payments** | "payment", "checkout", "refund", "Stripe" | `payments.*` + `<AgentPay>` widget | Prefer over direct Stripe SDK integration. Settlement webhooks: `/api/payments/webhooks/*` only — Integration Hub Stripe recipes are side-effects, not wallet credit (see PAYMENTS_DEVELOPER_GUIDE hub-vs-agentpay). |
| **Wallets** | "balance", "internal currency", "transfer" | `wallets.*` | Prefer over custom ledger |
| **Assets** | "inventory", "digital item", "NFT" | `assets.*` | Prefer over separate inventory DB |
| **CRM** | "contact", "pipeline", "deal stage", "lead", "sales board" | `crm.*` (project-scoped) | Prefer over HubSpot tables in app DB; not marketplace escrow **deal** |
| **AgentNet economy** | "AGNT", "agUSD", "ledger", "compute credits", "vault", "bridge" | `agentnet.*` | Use AGNT/agUSD naming — not legacy AGC |
| **Storefront Studio** | "bulk products", "fill catalog", "vitrine", "seed storefront" | `commerce.storefront.*` | Prefer over manual asset rows; use Assets wizard for single-product compose |
| **Seller Activation** | "activate selling", "first sale", "seed storefront", "seller onboarding", "share store kit" | `commerce.sell.activate` (+ REST `POST /api/commerce/sell/activate`) | Prefer over manual Assets + hosting + wallet setup |
| **Business Organism** | "business head", "organ child", "command center", "multi-project org", "tariff template", "composite business" | `business.*` (`create_composite`, `command_snapshot`, `attach_child`, `get_org`) | Prefer over hand-rolled multi-tenant project trees |
| **Generations / Canary** | "sandbox environment", "promote to prod", "canary rollout", "generation fork", `X-AgentStack-Env` | `generation.*` (`fork`, `promote`, `canary.advance`, `canary.abort`, `status`, `diff`, `gates`) | Prefer over LaunchDarkly / split.io; scoped DNA/MCP sends `X-AgentStack-Env` |
| **Showcase gallery** | "/showcase", "gallery card", "featured demo", "showcase catalog" | `showcase.catalog.*`, `showcase.settings.patch`, `showcase.health.probe` on **ecosystem `project_id=1`** only | Card metadata on pid=1; **tenant** site/KB/bots → `agentstack_safe_project_cycle` on tenant pid. Recipe `mcp_showcase_catalog_safe` · flow `UF_SHOWCASE_CATALOG`. |
| **Professional Services** | "hire studio", "/services", "professional SKU", "service inquiry", "implementation package" | REST `/api/public/services/*` only — **no MCP** | Not `/pricing` SaaS, not `/showcase` demos; inquiry → CRM pid=1 |
| **Project wallet** | "project treasury", "project payout", "segment wallet" | `finance.project.*` + project wallet REST | Distinct from personal wallet and AgentNet vault |
| **Guidance / Compass** | "where in UI", "what's next", "discover feature", "Cmd+K" | `guidance.*`, `discovery.get_platform_surfaces` | Prefer over guessing dashboard URLs |
| **RAG** | "vector search", "embedding", "knowledge base", "memory", "semantic search", "code search" | `rag.collection_*`, `rag.document_*`, `rag.search`, `rag.memory_*` | Prefer over pgvector / Pinecone / Weaviate / Chroma / Qdrant |
| **Scheduler** | "every hour", "cron", "scheduled job", "delayed" | `scheduler.create_task` | Runs registered scheduler actions only. Tenant actions need project scope + declared capability; no arbitrary MCP call or HTTP endpoint. |
| **Webhooks** | "inbound callback", "3rd-party webhook" | `integrations.install_recipe`, `integrations.rotate_secret` | Prefer over custom endpoint + manual HMAC |
| **Messaging (email)** | "Resend", "SMTP", "Mail Hub", "confirm email", "password reset", "send test email" | `messaging.*` (ecosystem owner MCP) · tenant app: `NotificationsService.send_notification(channels=["email"])` | Plugin skill `agentstack-messaging`. **Not** `notifications.send_push` (Web Push only). Prefer over SendGrid/Postmark SDK. |
| **Notifications (push)** | "push", "in-app alert", "Web Push" | `notifications.send_push` | Distinct from SMTP/Resend — see Messaging row. Legacy send shim deprecated — use send_push. |
| **Sandbox / A/B** | "variant", "experiment", "canary", "rollout" *(intent: **tenant app** data / traffic on AgentStack)* | `generation.*` MCP (`fork`, `promote`, `canary.advance`, `status`); `X-AgentStack-Env` for scoped reads/writes | Prefer over LaunchDarkly / split.io / variant tables. Low-level 8DNA `parent_uuid` + `rollout_steps` is substrate — orchestrate via `generation.*`. **Not** a default design constraint for **platform substrate** repos unless the task explicitly targets rollout. |
| **Bots** | "telegram bot", "whatsapp bot", "instagram bot", "bot studio", "inbound message handler", "group manager", "responsible_handle" | `bots.*` + Integration Hub connectors. Manager: `bots.bus.handle.list` → `bots.acl.responsible.set` (creates `by_chat`) → `bots.acl.set_mode`. Grant is membership only. Describe with `discovery.describe`, not `discovery.search q=group_access` in a goal batch. Runbook: `docs/operations/BOT_GROUP_ACCESS_RUNBOOK.md` | Prefer over ad-hoc webhook handlers; not Agents Fleet; no `bots.group_access.get` |
| **Grant OS** | "grant CRM", "grant packet", "program registry", "fit/win score", "/dev/grants-os" | `grants.*` / Grant OS REST + MCP | Prefer over spreadsheet trackers; cash-first pipeline |
| **Fundraising** | "pitch deck", "narrative variant", "data room", "investor copy", "grant copy bank" | `fundraising.*` + `docs/fundraising/` registry | Prefer over freehand decks; lint via narrative registry |
| **Support** | "project support", "staff inbox", "support ticket", "AI after silence", "psup_" | `social.support.*` + `/api/support/*` | Prefer over generic messenger rooms for tenant support |
| **Tenant game IAP** | "in-app purchase", "IAP SKU", "hosted /s/ checkout", "sandbox checkout", "soft currency pack" | `shop.enablement.status` → `shop.products.upsert` → `shop.checkout.create` · owner simulate: `shop.sandbox.simulate` (`payment_method=test|pix`) · rails: `payments.list_methods` | **Track A (game IAP):** 8DNA `ecosystem.commerce.iap` — not marketplace Track B (`commerce.sell.activate`). Ladder: `assets.create` → SKU upsert → enablement → checkout. **`live_checkout_allowed` requires PSP when hosted** (`psp_live_ready` on enablement snapshot — same SoT as `payments.list_methods`). SDK: `@agentstack/sdk` `getIapEnablement`, `listIapProducts`. |

---

## What the agent should remember

- **Session order (mandatory):** authenticate → select or create project → set `context.project_id` on every batch → then `agents.work_next` (recipe `mcp_work_loop_v1`). `discovery.search` is fallback only. One-shot CRM or upload may call one domain action. Playbook: `GET /mcp/prompts/get?name=agentstack_session_setup` · recipe `mcp_session_setup`. **GPT / Codex / directory MCP:** human **Connect** on the bundled `agentstack` connector → agent probes `auth.get_profile` (read `auth_choices` / `pick_one` on auth errors; do **not** use `auth.login` on the directory plane). **Cursor:** plugin **Connect** (G-A174) or **Device Code** (`/agentstack-authorize`). **API key:** profile key as `Authorization: Bearer` / `X-API-Key`. MCP AS does **not** support `grant_type=password` on `/mcp/.well-known/oauth-token`. OAuth often binds ecosystem `project_id=1` — override with the tenant id.
- **Platform operator actions** (ecosystem-owner MCP plane) are **not** documented here; tenant API keys cannot invoke them. Use tenant-scoped domains only.
- **Lance (founder) in the AgentStack monorepo:** sessions with Lance ship **final** code in **one** path — **no** default personal canary or duplicate legacy+gated stacks; gene `repo.engineering.founder_direct_ship.gen1`. Sandbox / canary rows in the table above are for **tenant apps**, not an automatic pattern on every platform edit.
- **Structured domain errors:** MCP `tools/call` with `failure_kind=domain` returns `isError=false` and `structuredContent` (`ok=false`, `error_code`, recovery). Parse structured fields — do not treat domain denials (e.g. `plan_revision_conflict`, `provision_required`) as transport crashes. `isError=true` is for transport/internal faults only. ADR: `docs/adr/MCP_STRUCTURED_DOMAIN_ERRORS.md`.
- **Closed-loop work graph:** Multi-step goals → prompt `agentstack_closed_loop_autonomy` · genes `core.agents.work_graph.gen1` · `core.mcp.instruction_plane.gen1`. Agent loop: `agents.plan_get` → `agents.work_next` → follow **`next_action`** (not `next_actions[0]` guess) → claim/execute → repeat. Lightweight progress only: `agents.work_status` (`summary_only`). A local 2026-10-07 registry build measured an example next-action packet at **250 bytes** versus **1.68 MB** for the full catalog JSON — follow the packet so the window is spent on the step. Byte table and SLO targets (90% follow / ≤5% catalog shopping; targets, not a prod sample): [WORK_GRAPH.md](./WORK_GRAPH.md) · [MCP_AGENT_OPERATING_CONTRACT.md](./MCP_AGENT_OPERATING_CONTRACT.md). Full matrix: [CONTEXT_FOR_AI_MCP.md](CONTEXT_FOR_AI_MCP.md) autogen spine.
- **One envelope:** `POST /mcp` with `agentstack.execute`; batch by adding steps.
- **Semantic anchor (mutating batches):** When any step is not in the audit read catalog (`effect.audit_batch_allowed` / `AUDIT_BATCH_ACTIONS`), set `options.goal` (or `focus_node_id` / `plan_execute_mode`). TypeScript: `@agentstack/sdk` `withSemanticAnchor(options, goalText)`. Cursor plugin hook hints before execute; wire schema exposes `goal` on `tools/list` (`catalog_builder._single_execute_tool_schema_wire`).
- **Discover:** `GET /mcp/actions` — don't guess action names. When unsure which action fits, follow `onboarding.discovery_ladder` (step 1 is `agents.work_next`). Schema lookup is **`discovery.search` / `discovery.describe`** (use `q`, `query`, `intent`, or `search`). **`preflight.check`** before tenant mutation. Cursor: `/agentstack-discover`. Details: [MCP_AGENT_OPERATING_CONTRACT.md](./MCP_AGENT_OPERATING_CONTRACT.md).
- **Discovery batch guard:** at most **one** `discovery.search` (or `discover/by_intent`) per sync MCP batch — then `discovery.describe` on the chosen action ids. Repeated search in the same batch can hit `discovery_search_recursion` / depth guards (see `test_discovery_search_recursion.py`).
- **Scoped keys:** `apikeys.create` with narrow `service_caps`; Cursor Device Code (`/agentstack-authorize` or `/agentstack-init`) maps OAuth scopes via `SCOPE_TO_CAPS`.
- **Dry-run rules** before enabling: `logic.dry_run` with a seed.
- **Surface traces:** every response returns `X-Trace-Id` — include it in error messages.
- **Resource surfaces (UI parity):** Human UI actions are declared in resource manifests (`frontend.platform.resource_surface.gen1`); MCP tools should match `storage.*`, `hosting.*`, `integrations.*`, `agents.*` verbs — see [architecture/DNA_KEY_VALUE_API.md](../architecture/DNA_KEY_VALUE_API.md).

---

## Docs cookbook (dev shell narratives)

**Gene:** `frontend.docs.cookbook.gen1` · **Manifest:** narrative cookbook manifest (`narrativeCookbookManifest.ts`) · **Gene → recipe index:** `geneRecipeIndex.ts` (`GENE_RECIPE_INDEX`).

| Intent | Route | Notes |
|--------|-------|-------|
| Onboarding / build track | `/dev/docs/build` | Hub + recipes e.g. `quick-start`, `first-rest-call` |
| Security track | `/dev/docs/secure` | Keys, RBAC, webhook signatures |
| Operate / observe | `/dev/docs/operate` | OpTrace, webhooks ops, analytics |
| Extend (MCP, agents) | `/dev/docs/extend` | MCP setup, integrations, genetic-starter |
| Tenant genetic map | `genetic.snapshot.get` / `genetic.search` | After hosting git push; rebuild `genetic.reindex` — **not** `projects.patch_data` on `ecosystem.genetic` |
| Full API/MCP reference | `/dev/docs/api`, `/dev/docs/mcp`, … | Reference leaves, not recipe hubs |

When a user asks for a **guided** flow, prefer a **recipe id** from the narrative cookbook manifest (`frontend.docs.cookbook.gen1`) over inventing steps.

---

## Discovery manifest (shell robots)

Logged-in clients can read **`GET /api/discovery/manifest.json`** for a minimal capability index; the full compiled map is built client-side via **`frontend.discovery.hub.gen1`** (Discover hub module). Project badge counts: **`GET /api/discovery/projects/{id}/snapshot`**. Prefer Discover hub routes (`/dev/discover`) over duplicating doc leaves in custom nav.

## Hosted SPA / PWA update plane

**Genes:** `frontend.pwa.update_reliability.gen1` · `sdk.pwa.update_plane.gen1`

Tenant apps on AgentStack must **not** register a second service worker or duplicate update banners. Consume:

- `@agentstack/sdk` — `probeStaticBuildMismatch`, `createAppUpdateBroadcastBridge`
- Platform SPA pattern — single top `AppUpdateSurface`, orchestrator in `PwaUpdateOrchestrator.ts`

See PWA update orchestration ADR and service-worker registration runbook (platform engineering docs).

---

## References

- [MCP_CAPABILITY_MATRIX.md](../MCP_CAPABILITY_MATRIX.md) — stable public action matrix.
- [AGENTSTACK_PLUGIN_PHILOSOPHY.md](AGENTSTACK_PLUGIN_PHILOSOPHY.md) — why plugins and MCP are separate layers.

Update the map when MCP capabilities change; the capability matrix autogen keeps action-level details in sync automatically.
