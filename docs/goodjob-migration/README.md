# GoodJob → NocoBase 3 Migration

## Project and repository

- Host repository: https://github.com/kylinlin2020/nocobase
- Host branch at start: `v3`
- Migration branch: `feat/v3-goodjob-crm-migration`
- Source project: https://github.com/huangguojia/GoodJob
- Source ref audited initially: `master`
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
- [ ] Map every backend module, API route, database table, frontend route/page, and test to a feature.
- [ ] Identify all implemented vs partial/roadmap features from code and tests.
- [ ] Review all license files, notices, and bundled third-party components.
- [ ] Define the NocoBase domain model, plugin boundaries, permissions, events, jobs, and migration strategy.
- [ ] Implement and test the migration workstreams.
- [ ] Run package checks and application-level end-to-end acceptance.

## Acceptance standard

A capability is complete only when its source behavior has a destination, its data and permissions are represented, its critical workflows are tested, and the NocoBase 3 UI/API can execute it. A menu, placeholder page, or schema without working behavior does not count as migrated.

The final acceptance matrix will include source evidence (file paths and tests), destination implementation, migration status, test evidence, known differences, and any external credentials or infrastructure required.
