# GoodJob Feature Inventory (Source Audit Baseline)

Source: `huangguojia/GoodJob` `master`, Git tree snapshot with 856 tracked entries. This document is a source-path inventory, not a completed line-by-line behavior audit. Each capability remains **audit pending** until its implementation, tests, data model, permissions, and UI behavior have been traced.

## Source footprint

| Area | Files/entries observed | Notes |
| --- | ---: | --- |
| `backend/src` | 427 | Domain services, HTTP routes, providers, workers, tests |
| `frontend/src` | 74 | React modules, feature pages, integrations and tests |
| `whatsapp-plugin/src` | 76 | Separate WhatsApp service and UI |
| `whatsapp-plugin/tests` | 37 | Dedicated communication tests |
| `integration-worker/src` | 29 | Connector drivers, OAuth, MCP, queue/runtime |
| `integration-worker/tests` | 13 | Worker and connector tests |
| `goodjob-runner/src` | 11 | Local agent/browser runner adapters |
| `integration-sdk/src` | 5 | Connector SDK and manifest compliance |
| Total repository tree | 856 | Includes docs, templates, licenses, scripts, deployment and test assets |

## Feature domains visible in the source

### 1. CRM, identity and sales

- Customers, contacts, leads, lead assignment, lead sources and lead intake.
- Customer pools, customer ownership/visibility, customer lifecycle and activity editing.
- Duplicate/entity resolution, organization identity, organization relationships and conflict review.
- Deals/opportunities, sales stages, quote history, follow-up activities and reminders.
- Orders, suppliers, products, packaging plans, shipment/container loading and commission.
- Workspace/dashboard, reports, insights and sales performance.
- Role-based access control, platform IAM, approvals, collaboration and audit-related controls.

Evidence paths include:
- Backend routes: `customers.ts`, `organizations.ts`, `leads.ts`, `deals.ts`, `orders.ts`, `reports.ts`, `iam.ts`, `workspace.ts`, `commission.ts`, `packaging-plans.ts`.
- Frontend modules: `customers.ts`, `customer-detail.ts`, `customer-intake.ts`, `leads.ts`, `deals.ts`, `orders.ts`, `suppliers.ts`, `products.ts`, `shipments.ts`, `container-load.ts`, `packaging-plans.ts`, `commission.ts`, `dashboard.ts`, `insights.ts`, `reports.ts`.

### 2. Prospecting and market intelligence

- Lead-finder launch, candidate ingestion, provider catalog and provider runtime.
- Website discovery/probing, contact enrichment, AI-assisted research and candidate qualification.
- Prospect campaigns, schedules, run state, execution kernel, worker, queue coordination and provider request ledger.
- Deduplication, identity bootstrap, organization matching, lead/customer conversion and outcome feedback.
- Procurement/tender signals and public-data providers (including EU TED, Eurostat, SEC EDGAR, UN Comtrade, US Census, World Bank procurement, Wikidata and other source adapters).
- Market analysis, trade observations, market opportunity facts/lists and exchange-rate support.
- Lead Ads and website lead ingress.

Evidence paths include:
- Backend: `lead-finder-*`, `prospect-*`, `provider-*`, `procurement-*`, `market-*`, `trade-observation-*`, `website-probe*`, `website-contact-ai*`, `lead-ads-ingress*`, `*-provider.ts`.
- Frontend: `lead-finder.ts`, `lead-sources.ts`, `prospecting.ts`, `prospect-radar.ts`, `lead-ai-search.ts`, `lead-source-selection.ts`, `customer-map.ts`.

### 3. AI agent platform and sales enablement

- Agent API contracts and policies, goals, job security, jobs, triggers, turn decisions, workflow and recovery.
- Agent knowledge, memory, skills, intent corpus, mission state/verifier and runtime architecture.
- AI engine settings, model runtime, prompt management, search providers, output contracts and CLI compatibility.
- Model governance, benchmark and web-search policy.
- Resource hub, knowledge assets, KB training, sales training/playbooks, sales skill center and online exams.
- Agent runner adapters for Codex, Muse, WorkBuddy and browser service.
- Versioned agent knowledge JSON and SKILL.md assets.

Evidence paths include:
- Backend: `agent-*`, `ai-agent.ts`, `ai-engine-*`, `ai-model-runtime.ts`, `ai-search-provider.ts`, `kb-training/`, `resource-hub.ts`, `knowledge-governance.ts`, `sales-training.ts`, `exam-system-test.ts`.
- Frontend: `agent.ts`, `ai-engine-settings.ts`, `knowledge.ts`, `kb-training.ts`, `exams.ts`, `sales-training.ts`, `sales-skill-center.ts`.
- Separate assets: `agent-knowledge/`, `agent-skills/`, `goodjob-runner/`.

### 4. Email, outreach and communication

- Mail center, sender mailbox, inbound mail watcher, sent-folder archive and reply statistics.
- Development email drafts/skills, email delivery security, tracking and customer touchpoints.
- Outreach journeys, sequences, eligibility, batching, send summaries and follow-up synchronization.
- Social/WeCom command gateway, WeCom notifications and customer communication.
- WhatsApp CRM service integration and follow-up sync.

Evidence paths include:
- Backend routes: `mail.ts`, `outreach.ts`, `communication.ts`, `social.ts`.
- Backend services: `mail-center.ts`, `inbound-mail-watcher.ts`, `sender-mailbox.ts`, `development-email-*`, `outreach-*`, `email-*`, `wecom-*`, `whatsapp-*`.
- Frontend: `mail-center.ts`, `development-email.ts`, `outreach.ts`, `social.ts`, `wecom.ts`, `whatsapp.ts`.

### 5. Trade documents and operations

- Trade-document import, OCR and recognition templates.
- Excel workflows, quotation defaults/history and advanced document templates.
- Customs/export, packaging plans, order service, shipment OCR and logistics tracking providers.
- Document templates for quotations, proforma invoices, purchase contracts, packing lists and supplier work orders.
- File storage, file derivation, file bundles, file sharing and office-document text extraction.

Evidence paths include:
- Backend: `trade-document-*`, `advanced-document-templates.ts`, `customs-export.ts`, `order-service.ts`, `packaging-plan-repository.ts`, `shipment-ocr.ts`, `tracking-provider.ts`, `file-*.ts`, `office-document-text.ts`.
- Frontend: `trade-documents.ts`, `orders.ts`, `packaging-plans.ts`, `shipments.ts`, `file-center.ts`, `container-load.ts`.
- Assets: `backend/resources/document-templates/`.

### 6. Integrations and external automation

- Integration control plane, connector catalog, credentials vault, OAuth and webhook handling.
- MCP discovery/authorization, tool policy, request/response sanitization, execution evidence and approval.
- Microsoft Graph/365, Google Workspace/Drive, ERPNext, EasyPost, WeCom and official API connectors.
- Independent integration worker and local runner, connector SDK and driver compliance.
- Integration fake/test providers and operational controls.

Evidence paths include:
- Backend: `integrations/`, `integration-*`, `credential-security.ts`.
- Worker: `integration-worker/src/` including `drivers/`, `mcp/`, `oauth/`.
- SDK: `integration-sdk/src/`.
- Frontend: `integrations/`.

### 7. WhatsApp independent service

- Baileys and Meta provider paths, QR/session state, encrypted AuthState, account/contact/chat/message state.
- Real-time Socket.IO, webhook validation/signatures, message status, AI translation and customer analysis.
- CRM identity/API adapter, task and notification delivery, operations console, diagnostics and production deployment.
- PGlite local mode and MySQL production mode.

Evidence paths include `whatsapp-plugin/src/server/`, `shared/`, `web/`, `tests/`, `docs/ARCHITECTURE.md`, and `docs/PRODUCTION_DEPLOYMENT.md`.

### 8. Platform operations and data governance

- Authentication, authorization, access-control overview and profile/password controls.
- Database profiles, MySQL store, migrations, backup/maintenance, import and safety checks.
- File security, outbound security, provider network security, credential security and request logging.
- Auto-updater, deployment configuration, system settings, logs, notifications and platform approvals.

Evidence paths include `auth.ts`, `authorization.ts`, `access-control-overview.ts`, `database-*`, `mysql-*`, `data.ts`, `store.ts`, `outbound-security.ts`, `provider-network-security.ts`, `deploy-config.ts`, `auto-updater.ts`.

## Required detailed audit per feature

For each domain, the audit must capture:

1. User-facing routes, page components, actions, dialogs, filters, exports and navigation.
2. Backend HTTP endpoints, request/response contracts, services, events and scheduled/worker jobs.
3. Database tables, indexes, constraints, migrations, data lifecycle and import/export semantics.
4. Roles, record-level scopes, field masking, approvals, audit events and security invariants.
5. Existing unit, integration and end-to-end tests, including negative/security cases.
6. External providers, credentials, rate limits, webhook contracts, retry/idempotency and operational constraints.
7. License provenance and third-party assets.
8. NocoBase destination, implementation status, parity gaps and acceptance evidence.

## Status vocabulary

- **Not audited** — only source path or README evidence is known.
- **Audited** — behavior, data, permissions, dependencies and tests have been traced.
- **Designed** — NocoBase 3 target model and integration contract are approved.
- **In progress** — implementation exists but acceptance is incomplete.
- **Migrated** — functional parity and required tests pass.
- **Deferred/Not in source** — only roadmap or unsupported behavior; must be explicitly recorded and must not be reported as migrated.
