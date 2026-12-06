# GoodJob Backend API Surface — Route Audit Pass 1

Source revision: `huangguojia/GoodJob@master`. Route declarations were extracted from the 15 route modules listed below. The 495 count in the first pass covered the 15 route modules listed in that section. A second pass enumerated all 29 registered route modules and found 701 literal route declarations in total; see the remaining-module section below. Dynamic template-string route paths are recorded as declarations but their expanded variants require follow-up tracing.

## Route module coverage

| Source route module | Literal route declarations | Main capability |
| --- | ---: | --- |
| `customers.ts` | 25 | Customer, supplier, intake, activities, intelligence, import/export |
| `deals.ts` | 16 | Deal lifecycle, stage changes, events, recommendations, customs handoff |
| `prospecting.ts` | 45 | Campaigns, strategies, runs, schedules, candidate conversion, market analysis |
| `trade-documents.ts` | 39 | Document import/OCR, templates, quote history, approval, send/export |
| `orders.ts` | 14 | Order lifecycle, files, notes, status, backfill |
| `iam.ts` | 59 | Accounts, members, roles, permissions, tenants, MFA/support, approvals |
| `lead-finder.ts` | 14 | Search, provider catalog, provider config, Excel imports and tasks |
| `mail.ts` | 38 | Mailboxes, inbound sync, message center, tracking, development email |
| `outreach.ts` | 26 | Outreach plans, batch approval, journey, auto-flow |
| `commission.ts` | 18 | Commission products/rules, sales records, calculation, review/lock/export |
| `files.ts` | 34 | Chunked upload, derivation, metadata, recycle, versions, sharing, audit |
| `knowledge-exams.ts` | 34 | Knowledge assets, vocabulary, exam bank, assignments and attempts |
| `agent.ts` | 66 | Agent plans/runs, skills, memory, knowledge, triggers, missions and governance |
| `reports.ts` | 6 | Dashboard, leaderboard, executive reports |
| `workspace.ts` | 61 | Daily reports, internal messages, todos, plans, problems, memos, reminders |
| **Sampled total** | **495** | **15 of 29 registered route modules** |

## Critical endpoint groups traced

### Customer intake and CRM

- `GET/POST /api/customers`, `PATCH /api/customers/:id`
- `POST /api/customers/intake/files`, `POST /api/customers/intake/analyze`, `GET /api/customers/intake/analyze/:taskId`, `GET /api/customers/intake/health`
- `POST /api/customers/:id/claim`, `POST /api/customers/:id/release`
- `POST /api/customers/:id/activities`, `PATCH/DELETE /api/customers/:id/activities/:activityId`
- `GET /api/customers/:id/intelligence`, `POST /api/customer-intelligence/:id/accept|reject`
- `POST /api/import-export/customers/import|export`

Important invariant observed in `customers.ts`: AI/CLI customer intake is extraction and form prefill only. It does not auto-save a customer; the user reviews and confirms the record. The migration must preserve that human confirmation gate.

### Deals and order handoff

- `GET/POST /api/deals`, `PATCH /api/deals/:id`
- `PATCH /api/deals/:id/stage`, `POST /api/deals/:id/events`
- `POST /api/deals/:id/lost`, `POST /api/deals/:id/archive|restore`
- `POST /api/deals/:id/duplicate`, `GET /api/deals/:id/win-probability`
- `POST /api/deal-recommendations/:id/dismiss|link-deal`
- `POST /api/deals/:dealId/generate-customs`

Important invariant observed in `deals.ts`: deals support multiple product line items; amount is calculated from line items when present. Stage events and customer write-scope checks must remain server-enforced. Won-deal order creation must be idempotent.

### Prospecting control plane

- Agent jobs: list/detail/retry/cancel.
- Prospect conversion: `POST /api/prospects/:id/convert-to-lead|convert-to-customer`.
- Campaigns: list/create/detail/update/version/activate and actions.
- Strategies: detail/update/preview/approve/disable; runs and schedules.
- Prospect runs: list/detail, pending-candidate review/import and live event stream.
- Super search: preview/create/list/detail/actions and pending-candidate import.
- Market analysis runs, trade observations and market opportunities.

Important invariant observed in `prospecting.ts`: run/campaign/strategy/schedule state transitions are explicit operations, not generic CRUD. The destination needs versioning, transition guards, idempotency, execution leases/checkpoints and live event behavior.

### Trade documents

- Import analysis: `POST /api/trade-document-imports/analyze|analyze-ocr`, import detail/source/confirm/delete.
- Recognition templates: list/create/archive/restore.
- Document defaults and assets: letterheads, stamps, signatures and uploads.
- Documents: list/create/update/revision/convert, Excel options, preview/export.
- Approval lifecycle: submit, approve, reject.
- External send: `POST /api/trade-documents/:id/send`.

Important invariant: document generation, approval and external send are distinct operations. Preserve revisions, approval evidence and explicit send authorization.

### IAM and approvals

- Member/organization unit/role/permission management and temporary grants.
- Access-control overview, permission evaluation preview and access audit.
- Platform tenants/operators, bootstrap admin, support requests/sessions, platform audit and health.
- Approval workflow definitions, validation/publish, instances, tasks, decisions, delegation and comments.

The target must integrate with NocoBase authorization rather than create a competing login/role system. Any GoodJob-specific tenant/platform governance not covered by NocoBase must be explicitly retained as a domain extension.

### Mail and outreach

- Sender mailboxes, test connection, signatures and account sync.
- Mail-center accounts/folders/messages, read state, sending, personalization and assistant drafting.
- Inbound mail test/sync, domain authentication, development-email draft/send, open/click tracking.
- Outreach plan preview/control, batch approval, batch item decisions and journey send.
- Auto-flow state and run lifecycle.

All outbound send operations must remain disabled or approval-gated until the operator explicitly configures them. Tracking endpoints need token scoping and privacy review.

### File governance

- Chunked uploads and completion, file derivation, metadata/preview/raw access.
- Recycle/restore, versions/promote, audit ledger, hold and ownership transfer.
- Share links, unlock and scoped shared content, batch, ZIP and PDF merge.
- Storage settings/dashboard/verification.

Reuse NocoBase file primitives where possible, but do not discard GoodJob-specific retention, file audit, legal hold, versioning or share-token requirements without parity decisions.

### Agent and learning

- Agent plans, streaming plan output, runs and conversations.
- Skills, skill resources, memories, knowledge documents/search, triggers and governance.
- Mission pause/cancel/resume/steer/checkpoint restore.
- Knowledge asset lifecycle, vocabulary merge, question import/export, exam publish/close, attempt answer/submit and result reporting.

Reuse NocoBase Agents/Knowledge only after comparing the existing behavior and security model. Agent execution must preserve job authorization, cancellation, recovery and human review boundaries.

## Route audit checklist

- [x] 15 route modules enumerated and endpoint declaration counts recorded.
- [x] High-value CRM, sales, prospecting, trade, IAM, mail, file, agent and learning route groups summarized.
- [x] Remaining 14 registered route modules extracted.
- [x] Complete route-level authorization/validation/side-effect audit for Integration Center HTTP router (see `INTEGRATION_HTTP_ROUTE_AUDIT.md`).
- [x] CRM core route/service pass 1: customer list/create/duplicate, lead assignment, deal lifecycle and won-order handoff, order creation/edit/status/fulfillment contracts (see `CRM_REPOSITORY_SERVICE_AUDIT.md`).
- [x] CRM workflow pass 2: customer pool ownership transactions, activities/intelligence review, lead conversion/retention, deal loss/recommendations/archive/delete (see `CRM_WORKFLOW_AUDIT_PASS2.md`).
- [ ] For the other route modules and remaining CRM endpoints, capture validation schemas, auth middleware, authorization predicate, side effects and persistence behavior.
- [ ] Link each endpoint to its existing test file/case.
- [ ] Define destination NocoBase API path and service method for each behavior.
- [ ] Identify API contracts that should be retired or maintained as a migration compatibility adapter.


## Remaining 14 registered route modules

| Source route module | Literal route declarations | Main capability |
| --- | ---: | --- |
| `communication.ts` | 27 | WeCom command gateway, WhatsApp threads/messages/bindings, translation, follow-up sync |
| `prospect-list.ts` | 29 | Prospect touchpoints, replies, background research, enrichment, identity bootstrap, qualification and batch updates |
| `system.ts` | 27 | Health, exchange-rate snapshot, updates, database import/backup/maintenance, system/company settings |
| `auth.ts` | 11 | Login/logout, MFA enrollment/verification, current user and profile |
| `ai-engine.ts` | 8 | AI engine acquisition, background research, tender daily run, engine settings and jobs |
| `leads.ts` | 18 | Lead intake, assignment, restore/delete, activities, social touch, email, conversion |
| `lead-ads.ts` | 4 | Lead Ads webhook/settings/list |
| `kb.ts` | 15 | Knowledge extraction/training, candidate review/publish/revoke, knowledge base management |
| `exchange.ts` | 8 | External exchange endpoints, outbound messages, inbound callback and message history |
| `packaging-plans.ts` | 4 | Packaging plan CRUD and bulk delete |
| `tools.ts` | 28 | OCR batch/jobs, business-card OCR, product/shipment tools, AI config and logs |
| `organizations.ts` | 8 | Organization identity conflicts, identity profile, aliases, relations and website opportunity scraping |
| `notify.ts` | 3 | WeCom notification configuration and test |
| `social.ts` | 16 | Meta app/OAuth, page/ad-account/lead form access, leadgen subscription, webhooks and data deletion |

The complete route registration list in `backend/src/server.ts` contains 29 modules. The route declaration scan found 701 literal `app.<method>()` declarations across those 29 modules (495 in the first 15 modules and 206 in the remaining 14). Template-string routes are counted as one declaration; their runtime variants are not expanded.

## Additional high-value behaviors

- **Lead qualification and identity bootstrap:** prospect list APIs expose qualification, ICP assessment approval, channel/contactability decisions, suppression, website probing and reconciliation of identity-bootstrap attempts. These must not be collapsed into a generic prospect edit form.
- **Meta Lead Ads:** OAuth connection, pages/ad accounts/forms, leadgen subscription, webhook validation, deauthorization and data-deletion callback handling require a provider-specific security boundary.
- **Knowledge training pipeline:** extraction creates candidates; human review/publish/revoke controls the canonical knowledge base. Preserve provenance and approval state.
- **OCR utilities:** business-card and shipment OCR include image/job lifecycle and explicit sync-to-lead behavior. OCR recognition must remain separate from committing a lead/customer.
- **Exchange and notification gateways:** inbound callbacks and outbound messages require authentication, replay protection, message status and delivery audit.
- **System maintenance:** backup, import, maintenance and update operations are privileged platform actions, not ordinary CRM user CRUD.

## Full route-module completion status

- [x] All 29 registered route modules in `backend/src/server.ts` enumerated.
- [x] Literal route declarations extracted from all 29 modules (701 declarations).
- [ ] Dynamic template route variants and any router-level middleware aliases resolved.
- [ ] Every endpoint outside the Integration Center router's detailed audit has its request schema, auth middleware, permission predicate, side effect and persistence behavior captured.
- [ ] Route-to-test mapping completed.
- [ ] Route-to-NocoBase service/API destination mapping completed.


## Detailed module audits

- [x] `backend/src/integrations/integration-http-routes.ts`: middleware ordering, public OAuth/webhook ingress, auth and IAM permission mapping, scope propagation, Zod request schemas, Microsoft/Google mail and calendar operations, side-effect and NocoBase migration requirements. See [Integration HTTP route audit](./INTEGRATION_HTTP_ROUTE_AUDIT.md).
- [ ] `backend/src/integrations/local-runner-http-routes.ts`: independent Runner authentication, pairing, browser sessions, revocation and route-to-test mapping.
- [x] Prospecting pass 9: `prospecting.ts`, `lead-finder.ts`, candidate pipeline, provider dispatcher, qualification scorecard, conversion service and prospect worker/queue (see [Prospect sourcing and qualification audit pass 9](./PROSPECT_SOURCING_QUALIFICATION_AUDIT_PASS9.md)).
- [x] Identity/lifecycle pass 10: `prospect-list.ts`, `organizations.ts`, `leads.ts`, `customers.ts`, qualification workflow, identity conflict review, organization relations and coverage memory (see [Identity, lifecycle and suppression audit pass 10](./IDENTITY_LIFECYCLE_SUPPRESSION_AUDIT_PASS10.md)).
- [x] CRM core first pass: `customers.ts`, `leads.ts`, `lead-assignment.ts`, `deals.ts`, `orders.ts`, `order-service.ts` (see [CRM Repository/Service audit](./CRM_REPOSITORY_SERVICE_AUDIT.md)).
- [x] CRM workflow second pass: ownership, customer intelligence, activity history, lead conversion/trash and deal closure/recommendations (see [CRM Workflow audit pass 2](./CRM_WORKFLOW_AUDIT_PASS2.md)).
- [x] CRM workflow third pass: customer bulk-delete cascade, supplier repository and file-reference cleanup, lifecycle patch semantics, prospect-to-lead approval/idempotency and route-level follow-up side effects (see [CRM Workflow audit pass 3](./CRM_WORKFLOW_AUDIT_PASS3.md)).
- [x] Trade workflow pass 4: orders, shipment-derived fulfillment, trade-document revisions/approval/send/export, quote-history pricing sync and customs export (see [Trade Workflow audit pass 4](./TRADE_WORKFLOW_AUDIT_PASS4.md)).
- [x] Shipment API pass 5: corrected the missed route discovery and traced shipment CRUD, carrier sync and batch sync in `tools.ts`; documented permission, transaction, concurrency and validation requirements (see [Shipment API audit pass 5](./SHIPMENT_API_AUDIT_PASS5.md)).
- [x] Trade documents pass 7: traced document CRUD/revisions/conversion, approval/send records, Excel preview/export/assets, quote-history synchronization and the independent customs export contract (see [Trade documents audit pass 7](./TRADE_DOCUMENTS_AUDIT_PASS7.md)).
- [x] Email/outreach pass 8: traced sender mailbox, IMAP mail center, outbound SMTP/idempotency, reply/bounce stage model, batches, automatic plans and external-send approval gaps (see [Email/outreach audit pass 8](./EMAIL_OUTREACH_AUDIT_PASS8.md)).
- [x] Prospecting pass 9: traced provider search planning, candidate ingestion/dedup, contact evidence, ICP/contactability approval, idempotent prospect-to-lead conversion and worker/queue recovery (see [Prospect sourcing and qualification audit pass 9](./PROSPECT_SOURCING_QUALIFICATION_AUDIT_PASS9.md)).
- [x] Identity/lifecycle pass 10: traced canonical organization review/mappings, aliases/group relations, tenant prospect coverage, suppression scopes, reply implications and lead/customer lifecycle boundaries (see [Identity, lifecycle and suppression audit pass 10](./IDENTITY_LIFECYCLE_SUPPRESSION_AUDIT_PASS10.md)).
- [x] Carrier/OCR pass 6: traced 17TRACK provider selection, status/event normalization, tracking sync writeback and shipment OCR; documented manual confirmation, private file, race and provider contract requirements (see [Carrier tracking and shipment OCR audit pass 6](./CARRIER_TRACKING_OCR_AUDIT_PASS6.md)).
- [ ] Remaining route modules: repeat this level of endpoint-by-endpoint analysis, prioritizing leads, IAM, integrations and prospecting; order, trade-document, quote-history, customs-export and email/outreach behavior now have focused audits. Shipment CRUD was initially missed because it is registered in `backend/src/routes/tools.ts`, not a dedicated shipment route module. Pass 5 traced `GET/POST/DELETE /api/tools/shipments`, single tracking sync and batch sync; see [Shipment API audit pass 5](./SHIPMENT_API_AUDIT_PASS5.md).


## CRM conversion and order lifecycle — detailed audit pass 11

Source revision: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb`.

- Lead conversion: `GET /api/leads/:id/conversion-preview`, `POST /api/leads/:id/convert`. Generic conversion supports create/link-existing customer and optional deal; prospect-origin leads are explicitly rejected and must use the dedicated prospect workflow. Conversion stores customer/deal pointers on the lead and is replay-safe only through the stored converted pointer, not a request idempotency key.
- Customer pool: `POST /api/customers/:id/release`, `POST /api/customers/:id/claim`. Release requires reason and rejects active deals; claim is team-public-pool only. MySQL implementation uses customer row lock, ownership-version check/CAS, todo row locks, ownership event insert and transaction commit. No arbitrary transfer endpoint was observed in the inspected route surface.
- Customer lifecycle: `PATCH /api/customers/:id` supports `lifecycleStatus=open|won`, with won timestamp and won-deal anchor. This is distinct from deal and order state.
- Deal lifecycle: `POST /api/deals`, `PATCH /api/deals/:id`, `PATCH /api/deals/:id/stage`, `POST /api/deals/:id/lost|archive|restore|duplicate`. Stage advance requires result/next action/date, adjacent-stage policy, expected close date for quote+ stages and customer-confirmation basis for won. Lost requires category and reason. Won updates customer lifecycle and attempts order handoff.
- Order handoff: `ensureOrderForWonDeal` checks `dealId + splitSeq=1` in process memory, creates order/items/event and sets `deal.orderId`. Deal won remains committed if this helper fails; missing-order reporting and dry-run-default backfill provide a repair path. The helper's in-memory check is not a cross-process unique/atomic upsert.
- Manual order API: `POST /api/orders`, `PATCH /api/orders/:id`, `POST /api/orders/:id/status`; status changes have transition/document/override/second-confirm checks. Edit supports optional `expectedUpdatedAt`; status supports optional `expectedStatus`.
- Migration requirements: transactionally convert lead/customer/deal; require unique conversion identity; keep customer/deal/order state machines distinct; lock and version customer ownership; use durable won-deal outbox + unique `(deal_id, split_seq)` order creation; reconcile unknown worker outcomes; restrict deletion when commercial references exist. See [CRM conversion and order lifecycle audit pass 11](./CRM_CONVERSION_ORDER_LIFECYCLE_AUDIT_PASS11.md).



## Customer contacts, channels and activities — detailed audit pass 12

Source revision: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb`.

- CRM `Customer` stores one primary contact name and scalar `email`, `phone`, `whatsapp`, `wechat`, `documentContact` and `contactRemark` fields. The inspected static SQL and runtime DDL do not define a normalized CRM customer-contacts table.
- Communication/WhatsApp has its own provider contacts. CRM Agent code matches by normalized phone within a selected account and creates provider contacts with `createCrmContact: false`; this is not a CRM multi-contact feature or a durable CRM binding.
- Customer development-email recipient resolution prefers a syntactically valid `customer.email`, then extracts an email from `documentContact`/`contact`. Preserve this fallback during migration and require explicit recipient selection when multiple contacts exist.
- Customer activity routes create/edit/delete `customer_activities`; interactive create/edit/delete call `store.persist()` fire-and-forget. Activity edit retains creator/time and records last editor/time, but no full immutable revision history was observed. Activities are used in customer detail, reports and outreach stop checks.
- Customer bulk delete removes activities/suggestions/deals/events and fuzzy-matches personal todos by company name. This can delete unrelated todos and does not show complete preflight for orders, shipments, trade documents, communication bindings or audit evidence.
- Target requirements: `crm_contacts`, `crm_contact_channels`, provider binding table, append-only activity revisions/provider event idempotency, awaited transactions, explicit recipient selection, and archive-first dependency-aware customer deletion. External email remains human-approved.
- See [Customer contacts, channels and activity audit pass 12](./CUSTOMER_CONTACTS_CHANNELS_ACTIVITY_AUDIT_PASS12.md) for source mapping and acceptance tests.



## IAM, organization, permissions and data scope — audit pass 13

Source revision: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb`.

- IAM foundation: tenant/company, tenant memberships, organization units, primary/secondary organization memberships, permission catalog, tenant roles, role permission bindings, multi-role member assignments, temporary member grants, authorization revisions and authorization audit.
- Scope modes: `self`, `org_unit`, `org_subtree`, `tenant`, `public_pool`; `assigned_set` is present in schema validation but runtime semantics are not fully established. Scope inheritance is explicit (`scopeCovers`), not a numeric ranking.
- Effective capability snapshot unions active role bindings and active unexpired direct grants. It is tenant/membership revisioned. Inactive membership or unavailable tenant yields no tenant permissions.
- Legacy roles sales/manager/admin have compatibility mappings and protected baseline role templates. Platform super-admin is separate and must not be inferred as tenant admin.
- IAM management mutations are transactional and update tenant/member auth versions plus immutable audit. Temporary grants are limited to 90 days. Delegation checks prevent granting scopes beyond the actor's own permissions.
- Platform operators, platform roles, support requests and time-limited support sessions are separate from tenant IAM.
- IAM route family includes `/api/iam/capabilities`, `/api/v1/*` membership/organization/role/permission/audit and approval endpoints, and `/api/platform/v1/*` platform/support endpoints. Legacy `/api/accounts/*` routes remain in parallel during compatibility.
- Target must use NocoBase auth as integration point plus app-owned dynamic scope policy. Every list/detail/count/export/aggregate/background/file access must apply server-side tenant and resource scope. UI filters alone are insufficient.
- See [IAM, organization, permissions and data scope audit pass 13](./IAM_ORGANIZATION_PERMISSION_SCOPE_AUDIT_PASS13.md) for table inventory, source behavior, migration sequence and acceptance tests.



## File center, storage, sharing and knowledge assets — audit pass 14

Source revision: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb`.

- File storage is a dedicated MySQL repository plus local filesystem driver; it is not part of `persistAll`. File rows carry tenant, checksum, size/MIME/name, owner/team/quota owner, visibility, version group, derivative state, legal hold, retention and recycle metadata.
- Upload: direct raw binary plus resumable chunk sessions. Direct file max 100 MiB; chunk size 5 MiB; session TTL 24 hours; max 20 open sessions per user. Routes: `POST /api/files`, `POST/GET /api/files/uploads`, `PUT /api/files/uploads/:id/chunks/:index`, `POST /api/files/uploads/:id/complete`, `DELETE /api/files/uploads/:id`.
- Upload context explicitly supports order and supplier. Business owner/team inherit from order/supplier, while uploader remains quota owner/creator. File reference schema supports order/customer/lead/kb/mail/supplier.
- Visibility: `private`, `team`, `inherit`; centralized `evaluateFileAccess` checks owner/creator, team or referenced business-object visibility. Per-file ACL is applied beyond generic `training.read`/`document.manage` middleware.
- References prevent purge; business entity deletion removes reference rows but leaves bytes for owner/admin cleanup. Version groups preserve old versions; upload does not silently retarget existing references.
- Derivative pipeline creates Office PDF previews, HEIC JPEG and image/PDF thumbnails; durable DB state, restart recovery, 60-second conversion timeout, raw download remains available if preview fails.
- Recycle/restore/purge, legal hold, retention-until, owner transfer, file ledger/dashboard, access audit and integrity verification are supported. Purge requires recycled state, no legal hold and zero references.
- Share links use 32-byte random tokens, optional scrypt password, expiry up to 90 days, max views, atomic view counter, revoke and watermark. Public share routes re-check link/file/password state on access.
- ZIP up to 50 files and PDF merge 2–20 PDFs check each file ACL. Storage verification checks existence/size and SHA-256 for files up to 20 MiB.
- Knowledge assets include external URL-based resources; structured Agent knowledge and memory are separate data families, not all binary files.
- Target must tenant-partition storage, integrate Pass 13 dynamic data scopes, preserve typed references/version pinning, add quotas/scanning/durable deletion jobs, keep external share links bearer-token protected and preserve manual approval for outbound messages.
- See [File center, storage, sharing and knowledge assets audit pass 14](./FILE_CENTER_STORAGE_KNOWLEDGE_ASSETS_AUDIT_PASS14.md) for detailed route and schema inventory, target collections, migration steps and acceptance tests.



## Knowledge, Agent memory, Resource Hub and training — detailed audit pass 15

Source revision: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb`.

- Knowledge assets: `/api/knowledge/assets` CRUD/list, publish/archive/batch, access/reveal, governance and team vocabulary. Non-managers create in review; manager publishing archives same-team same-title/category prior published versions. Duplicate source URL is rejected; title duplicate is a warning. Order-linked asset deletion needs explicit dependency preflight.
- Agent knowledge: `/api/agent/knowledge/*` supports overview/list/search/draft/edit/submit/publish/archive. Retrieval checks same team and at least one document permission code; unpublished content is owner/manager-only and excluded from normal Agent context. Editing published content returns it to review. System-file documents are not tenant-editable.
- Agent memory: `/api/agent/memories` supports personal/team/customer/company scopes and proposed/active/archived lifecycle. Customer memory rechecks customer visibility; team/company memory requires `agent.manage`; retrieval uses active unexpired records and customer relevance boosts. Delete is destructive in source; target should retain audited archive semantics.
- KB training: extraction -> run -> candidate -> human review -> publish -> revoke. Pending/rejected/no-provenance candidates cannot publish. Publish calls the separate Communication/WhatsApp runtime and stores its external entry ID; revoke archives there and returns CRM candidate to approved. Knowledge bases are owner-private or team-visible and enabled per user.
- Resource Hub: `/api/agent/resources`, catalog, recommend, reveal, feedback and stats. Catalog hides real URLs; reveal re-computes current actor-visible source set and is the only URL/content disclosure path. File, skill, Agent knowledge and product sources preserve their own access policy.
- Skill resources require `agent.manage` for management; published skills are team-visible and access reveals download URL. Target must scan/checksum/license-review executable skill packages.
- Sales training/distillation publishes team playbooks and activates them separately. Preserve sample -> run -> distillation -> Agent knowledge -> activation lineage.
- Exams: question bank and exam management are manager-only; publish freezes question/rule snapshot and same-team assignee list. Attempts are user-owned, server-graded against the published snapshot, and may auto-submit on expiry/close.
- Target needs separate collections/services for knowledge assets, vocabulary, Agent knowledge/revisions, memory/events, training runs/candidates, knowledge bases/memberships, resource events, skills, sales training/distillation/activation, exam snapshots/assignments/attempts. Reuse Pass 13 IAM and Pass 14 file ACL at retrieval/reveal time.
- Customer-facing KB publication must be explicit approval + frozen content hash + outbox/idempotency/reconciliation. Keep the GPL-3.0-only Communication service outside the Apache-2.0 core.
- See [Knowledge, Agent memory, Resource Hub and training lifecycle audit pass 15](./KNOWLEDGE_AGENT_MEMORY_RESOURCE_TRAINING_AUDIT_PASS15.md) for route mapping, target schema, migration sequence and acceptance tests.

