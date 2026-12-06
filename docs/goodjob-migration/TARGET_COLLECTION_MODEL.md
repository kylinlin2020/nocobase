# GoodJob → NocoBase 3 Target Collection Model (Draft)

Status: **Domain-level mapping draft.** This is not a committed schema or migration. Collection names and relationships must be validated against all source repositories and the generated NocoBase 3 app before implementation.

## 1. Modeling principles

- NocoBase platform entities (users, authentication, roles, authorization, files, notifications, mail and agents) should be reused where their contracts match.
- Keep GoodJob's business entities and state machines in app-owned collections and services.
- Do not copy legacy MySQL tables one-for-one. Some tables are platform infrastructure, snapshots, event ledgers, cache or worker control-plane state.
- Preserve source identifiers in a dedicated `legacySourceId`/migration-key mapping; do not force legacy IDs to become NocoBase primary keys.
- Add `tenantId`, `teamId`, `ownerId` and audit metadata only where the domain's actual isolation contract requires them. Enforce scopes in services and NocoBase authorization/data scopes.
- Use explicit decimal/currency fields for financial values and immutable evidence for external data.
- Store credentials, encrypted provider payloads and secrets outside ordinary user-readable collections.

## 2. Proposed collection groups

### Core CRM and identity

| Proposed collection | Source contracts/tables | Main relationships |
| --- | --- | --- |
| `gj_organizations` | `Organization`, `organizations` | Has many identifiers, aliases, source bindings, relations, conflicts |
| `gj_organization_identifiers` | `OrganizationAcceptedIdentifier`, identity claims | Belongs to organization |
| `gj_organization_aliases` | `OrganizationAliasFact` | Belongs to organization |
| `gj_organization_source_bindings` | `OrganizationSourceBinding` | Belongs to organization and provider/source |
| `gj_organization_relations` | `OrganizationRelationFact` | Organization-to-organization relationship |
| `gj_identity_resolutions` | `OrganizationIdentityResolution` | Belongs to organization; retains resolver evidence/version |
| `gj_identity_conflicts` | `OrganizationIdentityConflict`, review models | Candidate organizations and review events |
| `gj_customers` | `Customer`, `customers` | Belongs to organization optionally; owner/user and team |
| `gj_customer_ownership_events` | `CustomerOwnershipEvent` | Belongs to customer; immutable claim/release history |
| `gj_customer_activities` | `CustomerActivity`, `customer_activities` | Belongs to customer and operator |
| `gj_customer_intelligence_suggestions` | `CustomerIntelligenceSuggestion` | Belongs to customer, organization, source evidence |
| `gj_leads` | `Lead`, `leads` | Optional converted customer/deal; owner/team |
| `gj_lead_source_events` | `LeadSourceEvent` | Belongs to lead; raw source provenance |
| `gj_lead_activities` | `LeadActivity` | Belongs to lead and operator |
| `gj_customer_acquisition_events` | `CustomerAcquisitionSourceEvent` | Links prospect, lead, customer and organization |

**Contact-model decision:** the GoodJob `Customer` contract currently has one primary contact's name and contact channels as customer fields; the audited static schema does not expose a separate canonical customer-contact table. Do not invent a multi-contact CRM requirement during parity migration. Prospecting does have separate `ProspectContact` and `ProspectContactChannel` models. If the source UI or data payload supports additional customer contacts beyond the primary contact, capture that in the detailed audit before designing an additional collection.

### Sales and work management

| Proposed collection | Source contracts/tables | Main relationships |
| --- | --- | --- |
| `gj_deals` | `Deal`, `deals` | Belongs to customer; owner/team; optional order |
| `gj_deal_items` | `DealItem`, `items_json` | Belongs to deal; product reference optional |
| `gj_deal_events` | `DealEvent`, runtime table | Belongs to deal; actor and transition evidence |
| `gj_deal_recommendations` | `DealRecommendation` | Links to prospect/procurement evidence and optional deal |
| `gj_quote_history` | `QuoteHistoryRecord` | Belongs to customer/deal/document; immutable quote snapshot |
| `gj_todos` | `Todo`, `todos` | Owner/team; optional polymorphic business reference |
| `gj_plan_tasks` | `PlanTask` | Belongs to task template/owner/team |
| `gj_plan_templates` | `PlanTemplate` | Has many plan tasks |
| `gj_reminders` | `Reminder`, `reminders` | Owner/team; rule and generated todo references |
| `gj_orders` | `Order`, runtime `orders` | Belongs to customer/deal; has items/events/files |
| `gj_order_items` | `OrderItem`, runtime `order_items` | Belongs to order |
| `gj_order_events` | `OrderEvent`, runtime `order_events` | Belongs to order; append-only |
| `gj_order_files` | `OrderFile`, runtime `order_files` | Links order to NocoBase file or legacy asset |
| `gj_products` | `Product`, runtime `products` | Used by deal/document/order lines |
| `gj_suppliers` | Supplier repository | Supplier references for procurement/order workflows |
| `gj_commission_*` | Commission domain contracts and runtime tables | Product/rule/period/sales record/calculation/item/export relationships |

Order behavior must preserve the distinction between the internal system order number and the user's company order number. Deal-to-order creation is idempotent; order amount is derived from line items; status transitions are guarded; shipment and trade-document references write back through explicit services.

### Prospecting and market intelligence

| Proposed collection | Source contracts/tables | Main relationships |
| --- | --- | --- |
| `gj_prospect_campaigns` | Campaigns and versions | Has many versions, strategies, runs and events |
| `gj_prospect_campaign_versions` | Immutable campaign snapshots | Belongs to campaign |
| `gj_prospect_campaign_events` | Campaign transition/audit events | Belongs to campaign |
| `gj_prospect_strategies` | Strategy snapshots and provider plan | Belongs to campaign/version |
| `gj_prospect_strategy_events` | Strategy transitions | Belongs to strategy |
| `gj_prospect_schedules` | Prospect schedules | Belongs to strategy/campaign |
| `gj_prospect_missions` | Super-search missions/rounds/events | Has many rounds, runs and events |
| `gj_prospect_runs` | Search runs and execution snapshots | Belongs to mission/strategy/campaign |
| `gj_prospect_run_shards` | Run shards | Belongs to run |
| `gj_prospect_execution_leases` | Lease/fencing state | Belongs to run/shard/worker |
| `gj_prospect_execution_attempts` | Attempts/checkpoints | Belongs to run/shard/lease |
| `gj_prospect_execution_checkpoints` | Checkpoint snapshots | Belongs to run |
| `gj_prospect_provider_request_ledger` | Provider request ledger/dispatch/accounting | Belongs to run/attempt/connection |
| `gj_prospect_raw_batches` | Raw source batches | Belongs to run/provider |
| `gj_prospect_raw_records` | Raw source records/hits | Belongs to batch; retain hash and source |
| `gj_prospect_candidate_processing` | Candidate processing state | Links raw hit to prospect/organization |
| `gj_tenant_prospects` | Tenant-scoped prospect coverage | Belongs to organization; optional lead/customer/deal links |
| `gj_prospect_evidence` | Prospect evidence and verification | Belongs to prospect/organization |
| `gj_prospect_contacts` | Prospect contact/channel/verification | Belongs to prospect/organization |
| `gj_prospect_qualification` | Qualification checkpoints/revisions/ICP snapshots | Belongs to prospect/campaign |
| `gj_prospect_suppressions` | Suppression events | Scoped to contact/channel/organization |
| `gj_market_trade_observations` | Trade observations | Belongs to campaign/provider |
| `gj_market_opportunities` | Opportunity batches/snapshots/calculation events | Belongs to campaign/provider |

Execution leases, fence tokens, epochs, request ledgers, idempotency hashes and provider accounting evidence are correctness and cost-control mechanisms. They must remain explicit persisted records or equivalent transactional control structures. They are not replaceable by a generic job queue or JSON blob.

### Trade operations and documents

| Proposed collection | Source contracts/tables | Main relationships |
| --- | --- | --- |
| `gj_shipments` | `Shipment`, `shipments` | Belongs to order/deal/customer; has items and tracking events |
| `gj_shipment_items` | `ShipmentItem` | Belongs to shipment/order item |
| `gj_tracking_events` | `TrackingEvent` | Belongs to shipment |
| `gj_trade_documents` | `TradeDocument`, `trade_documents` | Belongs to customer/deal/order; has revisions, items and approvals |
| `gj_trade_document_items` | `TradeDocumentItem` | Belongs to document |
| `gj_trade_document_audits` | `TradeDocumentAudit` | Append-only document audit |
| `gj_trade_document_send_records` | `TradeDocumentSendRecord` | Belongs to document; delivery evidence |
| `gj_trade_document_imports` | `TradeDocumentImportAnalysis` | Has evidence and recognition template |
| `gj_trade_document_import_evidence` | `TradeDocumentImportEvidence` | Belongs to import analysis/source file |
| `gj_document_recognition_templates` | Recognition templates/rules/snapshots | Versioned template |
| `gj_document_assets` | Letterheads, stamps, signatures, defaults | Reuse NocoBase file storage for binary content |
| `gj_ocr_jobs` | `OcrJob` | Links to uploaded file and reviewed output |

Use NocoBase Files for the binary file object when possible, while keeping GoodJob-specific file lifecycle, document revision, recognition and audit metadata in domain collections.

### Learning and AI

| Proposed collection | Source contracts/tables | Main relationships |
| --- | --- | --- |
| `gj_knowledge_assets` | `KnowledgeAsset` | File reference, category, version and access scope |
| `gj_skill_resources` | `SkillResource` | Versioned resource and governance state |
| `gj_exams` | `Exam` | Has questions, assignments, attempts and snapshots |
| `gj_exam_questions` | `ExamQuestion` | Belongs to question bank/exam through links |
| `gj_exam_assignments` | `ExamAssignment` | Belongs to exam and assigned user/team |
| `gj_exam_attempts` | `ExamAttempt` | Belongs to exam/assignment/user |
| `gj_agent_jobs` | `AgentJob` | Owner/team, aggregate and idempotency |
| `gj_agent_runs` | `AgentRunRecord` | Has steps, events, checkpoints |
| `gj_agent_run_steps` | `AgentRunStepRecord` | Belongs to run; risk/approval state |
| `gj_agent_run_events` | `AgentRunEventRecord` | Append-only run event |
| `gj_agent_checkpoints` | `AgentMissionCheckpointRecord` | Immutable recoverable snapshot |
| `gj_agent_memories` | `AgentMemoryRecord` | Scope: personal/team/customer/company |
| `gj_agent_knowledge` | `AgentKnowledgeDocument` | Versioned trust and publication state |
| `gj_agent_triggers` | Trigger rule/event contracts | Scheduled/event-driven trigger |
| `gj_agent_model_usage` | `AgentModelCallRecord`, evaluations | Usage, latency, cost and benchmark |
| `gj_outreach_sequences` | `OutreachSequence` | Customer/lead and approved sequence |
| `gj_sales_training_*` | Sales distillation/training contracts | Training samples, rounds, evaluation and activation |

NocoBase Agents/Knowledge capabilities should be reused for model services and shared runtime where they provide the required contract; GoodJob-specific memories, trigger rules, run checkpoints, business policies and sales training remain domain-owned.

### Integrations and collaboration

| Proposed collection | Source contracts/tables | Main relationships |
| --- | --- | --- |
| `gj_provider_catalog` | Provider catalog | Provider definitions and review state |
| `gj_provider_connections` | Provider connection metadata | Credential reference only; never plaintext token |
| `gj_provider_request_logs` | Request logs/response cache | Provider connection and trace |
| `gj_integration_tool_reviews` | MCP/tool review contracts | Tool version, approved scope and field allowlist |
| `gj_integration_approvals` | Write approval snapshots | Exact target and parameter hash |
| `gj_integration_executions` | External execution evidence | Request, provider result and reconciliation |
| `gj_integration_webhook_events` | Webhook event/lease contracts | Provider event ID, signature result and dedupe key |
| `gj_daily_reports` | Daily reports/comments | Author/team and comments |
| `gj_internal_messages` | Internal messages | Sender, recipient and read state |
| `gj_problems`, `gj_memos` | Problem/memo contracts | Owner/team and lifecycle |
| `gj_competitors`, `gj_peers`, `gj_case_studies` | Collaboration/research contracts | Owner/team, sharing and publication |

OAuth transaction state, encrypted credentials and raw secret material should be owned by a dedicated service or approved secret storage mechanism, not exposed as generic collections.

## 3. NocoBase platform mappings

| GoodJob source capability | NocoBase 3 capability to evaluate/reuse | Custom work still required |
| --- | --- | --- |
| Users/login/profile | Authentication and Users plugins | Import mapping, custom profile fields, MFA parity |
| Roles/permissions/data scopes | Authorization and data-scope plugins | GoodJob tenant/team/owner policy mapping and platform operator boundary |
| File storage | Files plugin | File audit, legal hold, versioning, secure share and legacy asset migration |
| Notifications | Notification/In-app notification | GoodJob reminder rules, delivery preferences and retry |
| Email/mailboxes | Mail plugin | Mailbox OAuth, inbound sync, sales journey and reply attribution |
| Agent runtime | Agents plugin | GoodJob business tools, mission semantics, memory scopes, governance |
| Knowledge | Optional `@nocobase/app-plugin-knowledge` (not registered by Default Template) | Sales resources, vocabulary, training and publication policy |
| Scheduled work | Scheduler/Jobs | Prospect execution leases, provider ledgers, retries and recovery |
| Approvals | Approval plugin | Existing GoodJob approval definitions, snapshots and business-bound approval evidence |

## 4. Decisions still open in the technical audit

- Confirm the NocoBase application database dialect and migration path from the source MySQL schema.
- Decide whether high-volume prospecting control-plane tables live in the main app database or a separately managed worker database.
- Determine which existing GoodJob collections should be represented as NocoBase relations versus immutable JSON snapshots.
- Confirm how source file IDs map to NocoBase file records and how old public share links are retired.
- Define whether legacy CRM primary contacts remain inline fields or become a child collection after source UI/data audit.
- Confirm whether Communication remains a separate GPL service or is replaced with a new official API-only adapter.
