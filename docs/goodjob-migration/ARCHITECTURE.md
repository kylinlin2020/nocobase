# GoodJob on NocoBase 3 — Target Architecture

Status: **Proposed architecture; source-to-target mapping in progress.** This document does not claim that an application or plugin has been scaffolded or built.

## 1. Repository strategy

The host repository is a NocoBase 3 framework source checkout. Keep GoodJob as a distinct application under the repository's product-app area (`packages/apps/goodjob`) rather than changing framework internals or turning the CRM into a general-purpose NocoBase product plugin. Application features should be implemented in the app by default; cohesive modules with independent lifecycle and clear contracts should become app-local plugins.

Proposed layout after the local NocoBase 3 app generator is run:

```text
packages/apps/goodjob/
  package.json
  config.example.yml
  client/
    runtime.ts
    plugins.ts
  server/
    runtime.ts
    plugins.ts
    config/
  database/
  packages/
    app-plugin-goodjob-core/
    app-plugin-goodjob-sales/
    app-plugin-goodjob-prospecting/
    app-plugin-goodjob-trade/
    app-plugin-goodjob-learning/
    app-plugin-goodjob-integrations/
  docs/
```

The app root itself owns `client/runtime.ts` and `server/runtime.ts`; app-local plugins belong under that app's `packages/` directory. This is a logical target layout, not a checked-in scaffold. The exact generated paths, manifest shape, plugin registration and package dependencies must come from the repository's NocoBase 3 app/plugin generators. The intended generator flow is to create the app from the local `packages/templates/app-template-default` template, then use the App-local `create-plugin` generator for each cohesive domain plugin. Do not hand-write a substitute scaffold.

## 2. Domain boundaries

| Domain package | Owns | Depends on |
| --- | --- | --- |
| `goodjob-core` | Companies/organizations, customers, contacts, leads, ownership, tags, duplicate review, activities, customer pools, audit metadata | NocoBase auth, authorization, users, collections, files, notifications |
| `goodjob-sales` | Opportunities, pipeline stages, tasks, reminders, quotes, order handoff, forecasts, commission, sales reports | `goodjob-core`, NocoBase scheduled tasks, notifications, approvals |
| `goodjob-prospecting` | Provider catalog/connections, campaigns, strategies, missions, runs, shards, leases, checkpoints, request ledger, raw source records, qualification and conversion | `goodjob-core`, `goodjob-sales`, provider/network security, worker adapter |
| `goodjob-trade` | Products, suppliers, orders, quote/document templates, trade documents, OCR/import analysis, packaging, shipments, container loading, file derivations | `goodjob-core`, `goodjob-sales`, NocoBase files |
| `goodjob-learning` | Knowledge assets, resource hub, vocabulary, exams, questions, assignments, attempts, training/playbooks | NocoBase files, authorization, notifications |
| `goodjob-integrations` | Integration catalog, credentials, OAuth transactions, MCP tools, webhooks, provider adapters, approval/evidence/reconciliation | NocoBase authorization, approvals, scheduled tasks, notifications |
| Separate Communication service | WhatsApp provider sessions, message transport, real-time socket service, encrypted provider auth state | Authenticated GoodJob integration gateway; CRM domain APIs |

The split is by business ownership and lifecycle, not by original Express route file. Avoid one plugin per route and avoid a single monolith containing all business domains.

## 3. NocoBase platform reuse

Use the NocoBase 3 platform capability when it satisfies the domain contract. The inspected Default App Template registers Authentication, Authorization, Users, Files, Notifications, Scheduler, Mail and Agents on the server/client sides as applicable, plus Message Broker and Concurrency on the server.

- Authentication and users for identity and sessions.
- Authorization, roles and data scopes for permission enforcement.
- Collections and repositories for persisted domain data.
- Files for uploaded trade and knowledge files.
- Notifications and email for user-facing delivery.
- Agents for model/runner and conversation capabilities where compatible.
- Scheduler/jobs for recurring reminders and orchestration.
- Knowledge is available as a plugin package but is not registered by the inspected Default App Template; enable it explicitly only after contract and permission review.
- Multi-stage Approval is a Pro capability requiring the compatible `@nocobase/app-plugin-approval` package. If the deployment has no authorized Pro package, implement GoodJob's approval semantics in app-owned services/collections; simple NocoBase Workflows do not replace the full multi-stage engine.

GoodJob-specific business rules remain in domain services. Do not duplicate platform authentication, generic file storage, generic notification delivery, or generic role management in GoodJob plugins.

## 4. Data design rules

1. Model company identity separately from customer/lead records. A single organization may have multiple accepted identifiers and multiple source bindings.
2. Preserve source provenance and observed timestamps for every externally discovered fact.
3. Keep prospect execution control-plane records (campaign versions, runs, shards, leases, attempts, checkpoints, request ledgers and accounting evidence) as explicit entities. Do not flatten them into a single JSON field.
4. Use immutable event/evidence records for important stage changes, approvals, external writes, import/export jobs and reconciliation.
5. Use idempotency keys for inbound events, scheduled jobs and provider dispatch.
6. Treat source payload snapshots as untrusted input; validate and normalize before they can update canonical CRM records.
7. Store secrets/tokens using the platform's approved secret boundary or a dedicated encrypted credential service; never expose plaintext credentials in collection responses, logs or audit payloads.
8. Use explicit relationships and indexes for high-cardinality list/filter operations; avoid copying the entire GoodJob JSON store into a single collection.
9. Keep currency amounts as decimal values with explicit ISO currency codes; preserve original amount and conversion evidence when exchange rates are applied.
10. Preserve legacy IDs as migration keys, not as assumed NocoBase primary keys.

## 5. Workflow and transaction boundaries

### CRM and sales

- Lead/customer intake is a review workflow: extraction and enrichment produce a draft; a human confirms before creating or merging a canonical record.
- Customer ownership and public-pool transitions must be atomic and auditable.
- Deal stage transitions record prior stage, next stage, actor, timestamp and reason. Won deals may trigger an order handoff through an idempotent operation.
- Tasks/reminders are domain-linked records; notification delivery is a separate retryable side effect.

### Prospecting

- A campaign version is immutable once activated.
- Runs, shards and provider requests use leases, attempts, checkpoints and idempotency keys.
- Worker wake-up may use a queue, but persisted execution state is authoritative; scheduled polling is the recovery path.
- Candidate discovery never silently creates or overwrites a customer. Normalize, deduplicate, score, review, then explicitly convert.
- Preserve provider request accounting and source evidence for each candidate.

### Integrations and external writes

- Separate read-only data access from write-capable actions.
- Every write-capable tool has an explicit permission, an approved parameter snapshot, an idempotency key and an execution result/evidence record.
- Approval binds to the exact parameters and target resource; modifying parameters invalidates the prior approval.
- Unknown external outcomes enter a reconciliation queue; never blindly retry a potentially successful non-idempotent action.
- Webhooks require signature verification, replay protection, deduplication and dead-letter/replay support.

### Communication

- Keep WhatsApp session/auth state and message transport in the independent service boundary until license, security, scaling and operational requirements have been reviewed.
- CRM owns customer identity, business context and authorization; communication service owns transport/session state.
- All service calls pass through an authenticated gateway with tenant/user context and scoped permissions.

## 6. Security model

- Every collection/API action has an explicit permission and record-level data scope.
- Tenant/team/owner scoping is enforced server-side, not only in UI filters.
- Sensitive personal/contact fields have separate read/export permissions and audit events.
- Bulk export requires scope validation, field allowlists, audit trail and configurable approval.
- Import jobs quarantine rows with invalid or ambiguous identity; preview before commit.
- OAuth callbacks use state/nonce and PKCE where provider supports it; callbacks are one-time and replay-safe.
- Credential encryption keys are configured outside source control and rotated using a documented process.
- Outbound email, external messages, CRM writes through MCP, and website/publishing actions are disabled until explicit authorization and approval policy is configured.

## 7. Migration approach

1. Snapshot and checksum the source database and file store.
2. Build a source-to-target mapping for every table, relationship, enum and important JSON shape.
3. Import into staging collections with source IDs and import batch IDs.
4. Validate counts, nullability, relationships, duplicate clusters, currencies and attachment references.
5. Run deterministic transformation and reconciliation reports.
6. Promote canonical records only after validation; preserve rejected/ambiguous rows for manual resolution.
7. Support resumable batches and idempotent reruns.
8. Record source revision, mapping version, import timestamp and validation result for each batch.

## 8. Delivery gates

- Gate A: source behavior and security audit complete.
- Gate B: generated NocoBase 3 application and plugin skeleton compile.
- Gate C: core collections, APIs, permissions and CRM UI pass tests.
- Gate D: sales, trade and learning workflows pass regression tests.
- Gate E: prospecting workers and integrations pass security/idempotency tests.
- Gate F: WhatsApp service license/security/operations review complete.
- Gate G: full data migration rehearsal and acceptance matrix pass.

No gate is marked complete based on a menu, placeholder UI or unexecuted test plan.
