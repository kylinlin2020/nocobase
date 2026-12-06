# GoodJob → NocoBase 3 Feature Migration Matrix

Status values in this file are intentionally conservative. A source area is not marked migrated until its destination behavior and tests exist.

| GoodJob source capability | Source evidence | Target domain | Required parity behaviors | Status |
| --- | --- | --- | --- | --- |
| Workspace/dashboard | `frontend/src/modules/dashboard.ts`, `workspace.ts`; backend workspace routes | Core + Sales | Today/overdue/future work, pipeline summary, priority customers, role-aware shortcuts | Source mapped; implementation not started |
| Customer/company records | `backend/src/routes/customers.ts`, `organizations.ts`; customer/org tables | Core | CRUD, advanced filters, ownership, company identity, customer pool, lifecycle, side detail | Source mapped; implementation not started |
| Contacts and personal data | Customer/contact routes and source models | Core | Contact roles, channels, field-level privacy, export permissions, duplicate detection | Audit pending |
| Leads and lead sources | `leads.ts`, `lead-ads.ts`, lead source services | Core + Prospecting | Manual/import/website/ads intake, source attribution, qualification, conversion | Source mapped; implementation not started |
| Duplicate/entity resolution | Organization identity tables and duplicate route | Core | Candidate matching, accepted identifiers, conflict queue, merge review, reversible decisions | Audit pending |
| Customer pool and ownership | Customer route and customer-pool services | Core | Mine/public pool, claim/reassign/release, scope isolation, audit | Source mapped; implementation not started |
| Activities/follow-up | Customer activities, lead activities, reminders and todos | Core + Sales | Timeline, linked activity, due dates, reminders, overdue rules and notifications | Audit pending |
| Deals/opportunities | `backend/src/routes/deals.ts`; `deals` table | Sales | Multi-item products, amount/currency, pipeline, next action, expected close, stage reason, won/lost outcomes | Source mapped; implementation not started |
| Procurement recommendations | Prospecting/procurement signal services; deal recommendation endpoints | Prospecting + Sales | Recommendation lifecycle, dismiss reason, link to existing/new deal, feedback | Audit pending |
| Tasks and schedules | Todos, reminders, plan tasks, prospect schedules | Sales + Prospecting | Ownership, priorities, due dates, recurring schedule, task state and retry | Audit pending |
| Quotes and quote history | Trade document and quote history modules | Trade + Sales | Quote revisions, price history, deal association, template variables, export | Audit pending |
| Products and suppliers | Products/suppliers frontend modules and backend services | Trade | Product catalog, model/specs, supplier records, duplicate checks, price/cost relationships | Source mapped; implementation not started |
| Orders | `backend/src/routes/orders.ts`; order services | Trade + Sales | Order creation, won-deal handoff, supplier/order lines, status, audit, idempotent conversion | Audit pending |
| Packaging/container loading | Packaging plans, container load modules and schema | Trade | Packaging calculations, plan revisions, container utilization, validation and export | Audit pending |
| Shipments/logistics | Shipments, tracking provider and shipment OCR modules | Trade | Shipment records, tracking providers, status events, OCR extraction and correction | Audit pending |
| Trade document/OCR/import | `trade-documents.ts`, OCR jobs, import analyses | Trade | Upload, recognize, edit, preview, validate, import, templates, quotation/contract/document generation | Source mapped; implementation not started |
| File center | `files.ts`, file storage and file derivation services | Core + Trade + Learning | Upload/download, folder/tags, access scope, versioning, derived text, sharing and audit | Audit pending |
| Mail center/inbound sync | `mail.ts`, mail-center and inbound watcher services | Integrations + Sales | Mailbox connection, folders, send/receive, reply linking, thread history, retry and sync cursors | Audit pending |
| Development email/outreach | Development email and outreach route/services | Sales + Integrations | Drafts, sequences, eligibility, review, batching, delivery result, reply sync and unsubscribe/suppression | Audit pending |
| WeCom/social | `social.ts`, WeCom services and UI | Integrations | Official API, account binding, notification, customer context, session/message archive where supported | Audit pending |
| WhatsApp | `whatsapp-plugin/`, backend WhatsApp routes, frontend WhatsApp module | Separate Communication service | Baileys/Meta providers, sessions, encrypted auth state, chats/messages, realtime, translation, gateway auth | Audit pending; license review required |
| Knowledge/resource hub | `kb.ts`, resource-hub, knowledge assets | Learning | Categories, tags, access, versions, review, file types, search and related customer/product context | Audit pending |
| Exams/training | `knowledge-exams.ts`, exams, training and skill center modules | Learning | Question bank, exam assignment, timed attempt, grading, explanation, retake and statistics | Source mapped; implementation not started |
| AI agents and jobs | `agent.ts`, agent job tables, runner | AI platform + Prospecting | Agent configuration, jobs, run status, cancellation/retry, evidence, human review and failure recovery | Audit pending |
| AI model engine | `ai-engine.ts`, model configs and provider runtime | NocoBase Agents + GoodJob adapters | Model/provider configuration, capability policy, credential protection, budgets, observability | Audit pending |
| Agent knowledge/skills | `agent-knowledge/`, `agent-skills/`, runner assets | AI platform + Learning | Versioned skills, scoped knowledge, retrieval, governance, safe execution and change review | Audit pending |
| Prospecting campaigns/strategies | Prospecting route, campaign/strategy services and tables | Prospecting | Draft/version/activate/disable, strategy preview/approval, schedules, outcome feedback | Source mapped; implementation not started |
| Prospect runs/worker kernel | Prospect run services, execution kernel, integration-worker | Prospecting worker | Runs/shards, leases, heartbeats, checkpoints, attempts, throttles, retries and recovery | Audit pending |
| Provider catalog/ledger | Provider catalog/connections/request ledger | Prospecting + Integrations | Provider config, credential references, rate limits, request cost, raw results and evidence | Audit pending |
| Market intelligence | Market analysis, trade observations, exchange and opportunity modules | Prospecting | Market opportunity search, source provenance, observedAt, exchange rates, analysis run lifecycle | Audit pending |
| Import/export | Customer import/export, import-export jobs and data safety | Core + Platform | Mapping, dedupe preview, row errors, resumable jobs, scoped exports, audit and approval | Audit pending |
| Reports/insights | `reports.ts`, insights and dashboard modules | Sales + Prospecting | Funnel, conversion, geographic mix, team rankings, forecasts, activity health and date filters | Audit pending |
| Commission | Commission routes, tables and UI | Sales | Rules, product mapping, monthly records, audit, calculations, itemization and export | Audit pending |
| IAM/platform operators | `iam.ts`, tenant/role/permission/MFA/audit tables | NocoBase authorization + GoodJob governance | Tenant/team roles, data scopes, MFA/platform operator, support sessions, audit and authorization revisions | Audit pending |
| Approval workflows | Approval workflow/instance/task/action tables | NocoBase approvals + Integrations | Versioned workflow, task assignment, delegation, immutable actions, outbox and external side-effect approval | Audit pending |
| Integration center/MCP | `integration-worker/`, integrations routes and UI | Integrations | Catalog, scopes, OAuth, MCP tools, read/write separation, approvals, execution evidence and reconciliation | Audit pending |
| Microsoft/Google/ERP/logistics providers | Integration worker drivers | Integrations | OAuth lifecycle, Graph/Google APIs, Drive, ERPNext, EasyPost, webhook verification and retries | Audit pending |
| Settings/database/maintenance | System routes, DB profile, backup, auto-updater, logs | Platform + NocoBase operations | Safe config, backup/restore, maintenance, logs, retention, upgrade and health checks | Audit pending |

## Source coverage notes

- This matrix intentionally includes capabilities found in source paths beyond the root README.
- The route-level source mapping is not yet endpoint-complete. The next audit pass must record each method/path, validation schema, authorization guard, side effect, persistence behavior and test.
- Frontend parity must include navigation, list/detail pages, filters, batch actions, dialogs, export/import interactions, error states and role-based visibility.
- External providers require provider-specific contract and credential/security review before implementation.
- Roadmap-only items, if found, will be marked **not implemented in source** and kept separate from functional parity acceptance.
