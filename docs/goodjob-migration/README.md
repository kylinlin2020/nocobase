# GoodJob → NocoBase 3 Migration

## Project and repository

- Host repository: https://github.com/kylinlin2020/nocobase
- Host branch at start: `v3`
- Migration branch: `feat/v3-goodjob-crm-migration`
- Source project: https://github.com/huangguojia/GoodJob
- Source ref audited initially: `master` at `23b744551c52625e1dbc9e71b782f94de8c199eb` (2026-11-24 15:54:48 UTC).
- NocoBase base ref: `v3` at `a5b0f1d797ab9b5559816f2dfc8a661d188a48d2` when the migration branch was created.
- Goal: migrate all implemented GoodJob business capabilities into a maintainable NocoBase 3 application, preserving behavior, data meaning, security boundaries, and operational requirements.

This repository is a NocoBase 3 source checkout/fork, not an empty generated application. The migration will follow its repository-local contribution rules and NocoBase 3 plugin/application architecture. It will not replace the NocoBase framework or copy GoodJob's standalone Express/Vite application wholesale into the framework.

## Baseline observations

- NocoBase repository default branch is `v3`; the repository is writable by the connected GitHub account.
- The source checkout's `AGENTS.md` requires source-local plugin conventions, scoped package checks, immutable migrations, and branch names of the form `<type>/v3-<name>`.
- GoodJob source tree contains 856 tracked entries at the audited `master` tree snapshot. Main areas include `backend/src`, `frontend/src`, `whatsapp-plugin/src`, `integration-worker/src`, `goodjob-runner/src`, `integration-sdk/src`, deployment assets, tests, agent skills, and trade-document templates.
- GoodJob is materially broader than a conventional CRM: it includes CRM/sales, lead intelligence and prospecting, AI agent runtime, email workflows, trade documents, integrations, and a separate WhatsApp communication service.
- This inventory is a starting point, not a claim that every source file has been audited or migrated.

## Migration principles

1. Preserve all implemented capabilities. Distinguish implemented, partial, experimental, disabled-by-default, and roadmap-only items.
2. Rebuild business logic against NocoBase 3 APIs and lifecycle; do not transplant Express routers, React pages, or MySQL-specific schema as-is.
3. Reuse NocoBase authentication, authorization, users, files, notifications, email, agents, scheduled tasks, and other platform services when their contracts fit.
4. Keep GoodJob-specific domain logic in cohesive application plugins/services. Avoid one giant plugin and avoid scattering the same domain across unrelated plugins.
5. Preserve auditability, role/data-scope isolation, approval gates, credential encryption, webhook verification, idempotency, retry/reconciliation, and external-side-effect safety.
6. Keep external communication and write-capable integrations behind explicit authorization and approval controls; do not silently send or publish during migration.
7. Keep migrations immutable after merge and provide tested upgrade/rollback procedures.
8. Preserve source and third-party license notices. GoodJob's core and its Communication/WhatsApp service have different license obligations; each component must be reviewed before redistribution or bundling.

## Workstreams

| Workstream | Source areas to inspect | NocoBase 3 destination (provisional) |
| --- | --- | --- |
| CRM foundation | customers, contacts, leads, ownership, tags, duplicate detection, customer pools, activities | CRM domain plugin(s), collections, repositories, permissions, pages |
| Sales execution | deals, pipeline, tasks, reminders, forecasts, reports | Sales workflow services, scheduled tasks, dashboards |
| Lead intelligence | providers, website discovery, import/qualification, identity resolution, procurement signals, prospect worker | Prospecting plugin and worker integration |
| AI and knowledge | agent runtime, goals, memory, skills, knowledge base, prompts, model governance | NocoBase Agents/Knowledge capabilities plus GoodJob domain adapters |
| Email | development email, outreach sequences, inbound watcher, delivery security, tracking | Email integration and sales engagement services |
| Trade operations | quotations, orders, customs/export, document templates, Excel import/export | Trade-document and order modules |
| Team enablement | resource hub, knowledge assets, exams, training, tasks | Knowledge/training modules |
| Integrations | MCP, OAuth, Microsoft 365, Google Workspace, ERPNext, EasyPost, WeCom | Integration control plane and provider adapters |
| Communication | WhatsApp Baileys/Meta providers, sessions, messages, automation | Separate service boundary unless license and runtime review supports another design |
| Platform operations | auth, authorization, audit, backups, imports/exports, settings, deployment | NocoBase native platform services plus GoodJob-specific controls |

## Audit status

- [x] Confirmed NocoBase target repository, permissions, default branch, and repository-local rules.
- [x] Created isolated migration branch.
- [x] Read GoodJob root README and package manifests.
- [x] Enumerated the complete GoodJob Git tree (856 entries; not truncated).
- [x] Enumerated all 29 backend route modules and extracted 701 literal route declarations.
- [x] Enumerated the GoodJob frontend module surface (56 direct modules) and major independent runtimes.
- [x] Counted 239 test-code files across backend, frontend, integration worker, runner, SDK and WhatsApp service.
- [x] Established the initial data-model baseline: 132 static SQL tables plus 130 distinct runtime table declarations in `mysql-store.ts`, 182 distinct names in their union; additional repository-owned schema DDL remains to be audited.
- [x] Created source feature inventory, migration matrix, API surface audit, domain model inventory, target collection model, target architecture, test inventory and security/license constraints.
- [x] Read root Apache-2.0 license, NOTICE, third-party notices and Communication service GPL-3.0-only notices.
- [x] Complete detailed HTTP/service/repository audits for Integration Center and Local Runner: OAuth/webhook/approval/quota transactions, schema indexes, Runner leases and writeback worker assumptions. Approval partial-commit and writeback scaling risks are documented; 28 other route modules and full MySQL integration tests remain.
- [x] Complete first-pass CRM route/service audit for customer creation/scope, lead assignment, deal stage lifecycle, won-order derivation and order transitions.
- [x] Complete second-pass CRM workflow audit for ownership transactions, customer intelligence review, activity history, lead conversion/retention and deal closure/recommendations.
- [x] Complete third-pass CRM audit for customer deletion cascades, supplier repository/file cleanup, customer lifecycle patch semantics and approved/idempotent prospect-to-lead conversion.
- [x] Complete trade workflow audit for order lifecycle, shipment-derived fulfillment, trade-document revision/approval/send/export, quote-history pricing snapshots and customs export.
- [x] Complete trade-document/quote-history/customs export route audit pass 7: CRUD, revisions, conversions, approval, send records, Excel templates/assets, quote pricing snapshots and independent customs export policy (see `TRADE_DOCUMENTS_AUDIT_PASS7.md`).
- [x] Complete email and outreach audit pass 8: mailbox credentials, IMAP sync, mail center, outbound idempotency, reply/bounce stages, approval-gated batches, auto-running plan risk and NocoBase outbox design (see `EMAIL_OUTREACH_AUDIT_PASS8.md`).
- [x] Complete prospect sourcing/qualification audit pass 9: provider query planning, candidate identity/dedup, contact evidence, ICP/contactability approval, idempotent lead conversion and worker/queue recovery (see `PROSPECT_SOURCING_QUALIFICATION_AUDIT_PASS9.md`).
- [x] Complete identity/lifecycle/suppression audit pass 10: canonical organization mapping, identity conflicts, aliases/group relations, tenant prospect coverage, suppression scopes and CRM lifecycle boundaries (see `IDENTITY_LIFECYCLE_SUPPRESSION_AUDIT_PASS10.md`).
- [x] Complete CRM conversion/order lifecycle audit pass 11: lead-to-customer conversion, customer pool claim/release/transfer boundary, deal won/lost/archive lifecycle, won-deal order handoff, order backfill and referential-integrity requirements (see `CRM_CONVERSION_ORDER_LIFECYCLE_AUDIT_PASS11.md`).
- [x] Complete customer contacts/channels and activity audit pass 12: scalar customer contact fields, separate Communication identities, activity persistence/edit/retraction and dependency-safe deletion (see `CUSTOMER_CONTACTS_CHANNELS_ACTIVITY_AUDIT_PASS12.md`).
- [x] Complete IAM/organization/permission/data-scope audit pass 13: tenant memberships, organization tree, multi-role grants, temporary permissions, authorization revisions, audit and platform support boundary (see `IAM_ORGANIZATION_PERMISSION_SCOPE_AUDIT_PASS13.md`).
- [x] Complete file center/storage/knowledge asset audit pass 14: resumable upload, ACL, references, versioning, derivatives, retention, share links and file operations (see `FILE_CENTER_STORAGE_KNOWLEDGE_ASSETS_AUDIT_PASS14.md`).
- [x] Complete knowledge/Agent memory/Resource Hub/training audit pass 15: knowledge asset lifecycle, Agent knowledge permission-code retrieval, scoped memory, KB candidate review/publish/revoke, Resource Hub reveal, skill resources, sales distillation and exam snapshots/attempts (see `KNOWLEDGE_AGENT_MEMORY_RESOURCE_TRAINING_AUDIT_PASS15.md`).
- [ ] Trace all remaining persisted domain contracts to runtime repositories and all remaining repository-owned DDL.
- [ ] Classify each source capability as implemented, partial, experimental, disabled-by-default or roadmap-only.
- [ ] Complete lockfile-level third-party license/provenance review.
- [ ] Generate the NocoBase 3 application and app-local plugin skeleton using the repository's official generators; this requires a runnable checkout with package installation.
- [ ] Implement and test the migration workstreams.
- [ ] Run scoped package checks and application-level end-to-end acceptance.



## Audit document index

- [Feature inventory](./FEATURE_INVENTORY.md)
- [Source-to-target migration matrix](./MIGRATION_MATRIX.md)
- [Backend API surface audit](./API_SURFACE_AUDIT.md)
- [Static and runtime data-model audit](./DATA_MODEL_AUDIT.md)
- [Domain model inventory](./DOMAIN_MODEL_AUDIT.md)
- [Target NocoBase 3 architecture](./ARCHITECTURE.md)
- [Target collection model](./TARGET_COLLECTION_MODEL.md)
- [Data migration plan](./DATA_MIGRATION_PLAN.md)
- [CRM core behavior audit](./CRM_CORE_AUDIT.md)
- [CRM repository, service and route audit](./CRM_REPOSITORY_SERVICE_AUDIT.md)
- [CRM workflow audit pass 2](./CRM_WORKFLOW_AUDIT_PASS2.md)
- [CRM workflow audit pass 3](./CRM_WORKFLOW_AUDIT_PASS3.md)
- [Trade workflow audit pass 4](./TRADE_WORKFLOW_AUDIT_PASS4.md)
- [Shipment API audit pass 5](./SHIPMENT_API_AUDIT_PASS5.md)
- [Carrier tracking and shipment OCR audit pass 6](./CARRIER_TRACKING_OCR_AUDIT_PASS6.md)
- [Trade documents, quote history and customs export audit pass 7](./TRADE_DOCUMENTS_AUDIT_PASS7.md)
- [Email, mail center and customer outreach audit pass 8](./EMAIL_OUTREACH_AUDIT_PASS8.md)
- [Prospect sourcing, qualification and worker audit pass 9](./PROSPECT_SOURCING_QUALIFICATION_AUDIT_PASS9.md)
- [Organization identity, lifecycle and suppression audit pass 10](./IDENTITY_LIFECYCLE_SUPPRESSION_AUDIT_PASS10.md)
- [Integration center and worker audit](./INTEGRATION_AUDIT.md)
- [Integration HTTP route-level audit](./INTEGRATION_HTTP_ROUTE_AUDIT.md)
- [Integration Control Plane and Local Runner service audit](./INTEGRATION_SERVICE_AUDIT.md)
- [Integration repository transaction and concurrency audit](./INTEGRATION_REPOSITORY_AUDIT.md)
- [WhatsApp/Communication boundary audit](./COMMUNICATION_AUDIT.md)
- [Test coverage inventory](./TEST_COVERAGE_AUDIT.md)
- [Security and license constraints](./SECURITY_AND_LICENSE.md)
- [Implemented vs deferred scope](./SCOPE_AND_ROADMAP.md)
- [NocoBase Default App Template and optional capability audit](./NOCOBASE_PLATFORM_AUDIT.md)


## Acceptance standard

A capability is complete only when its source behavior has a destination, its data and permissions are represented, its critical workflows are tested, and the NocoBase 3 UI/API can execute it. A menu, placeholder page, or schema without working behavior does not count as migrated.

The final acceptance matrix will include source evidence (file paths and tests), destination implementation, migration status, test evidence, known differences, and any external credentials or infrastructure required.
