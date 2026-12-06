# GoodJob Data Model and API Surface Audit

## Database baseline

The source file `backend/schema.mysql.sql` contains 132 `CREATE TABLE` definitions at the audited source revision. This is only the checked-in baseline SQL file. A second pass found 130 distinct named CREATE TABLE targets in `backend/src/mysql-store.ts`; the union of those two sources contains 182 distinct table names. Additional schema creation lives in dedicated repository/service modules and is not yet fully counted. The target model must be redesigned for NocoBase 3 collections and relationships; these names are a parity checklist, not a recommendation to reproduce the legacy schema literally.

### Tables observed

**Core CRM and sales:** `users`, `company_profiles`, `document_letterheads`, `document_stamps`, `document_signatures`, `document_default_profiles`, `team_system_settings`, `customers`, `customer_activities`, `customer_intelligence_suggestions`, `acquisition_outcome_feedback`, `prospect_strategy_suggestions`, `customer_acquisition_source_events`, `leads`, `lead_activities`, `lead_source_events`, `deals`, `todos`, `reminders`.

**Knowledge and training:** `knowledge_assets`, `knowledge_vocabulary`, `exams`, `exam_questions`, `exam_question_links`, `exam_attempts`, `exam_assignments`, `exam_snapshots`, `skill_resources`.

**Imports, documents and communication:** `ocr_jobs`, `import_export_jobs`, `trade_documents`, `quote_history`, `trade_document_import_analyses`, `wecom_messages`, `problems`, `memos`, `competitors`, `case_studies`.

**Providers and market data:** `website_opportunities`, `ai_model_configs`, `lead_source_configs`, `provider_catalog`, `provider_connections`, `provider_request_logs`, `market_trade_observations`.

**Agent execution:** `agent_jobs`, `agent_job_idempotency_aliases`.

**Commission:** `commission_products`, `commission_rules`, `monthly_sales_records`, `sales_record_audits`, `commission_calculations`, `commission_items`, `commission_exports`.

**Prospecting campaigns and execution:** `prospect_campaigns`, `prospect_campaign_versions`, `prospect_campaign_events`, `prospect_strategies`, `prospect_strategy_events`, `prospect_super_search_missions`, `prospect_search_runs`, `prospect_run_shards`, `prospect_run_events`, `prospect_run_queue_parent_bindings`, `prospect_run_queue_child_bindings`, `search_execution_kernel_state`, `prospect_execution_checkpoints`, `prospect_execution_leases`, `prospect_execution_attempts`, `prospect_provider_request_ledgers`, `prospect_provider_request_dispatches`, `prospect_provider_request_attempt_bindings`, `prospect_provider_request_events`, `prospect_provider_request_accounting_evidence`, `prospect_execution_pages`, `prospect_strategy_source_positions`, `prospect_source_raw_records`, `prospect_source_raw_batches`, `prospect_source_raw_hits`, `prospect_execution_events`, `prospect_execution_throttles`.

**Organization identity and prospect qualification:** `organization_identity_contract_metadata`, `organization_identity_team_guards`, `organization_identity_authority_profiles`, `organizations`, `organization_identity_resolutions`, `organization_identity_claims`, `organization_accepted_identifiers`, `organization_source_bindings`, `organization_identity_conflicts`, `organization_identity_events`, `organization_identity_resolution_identifiers`, `organization_identity_resolution_bindings`, `organization_identity_conflict_organizations`, `organization_identity_conflict_keys`, `prospect_coverage_contract_metadata`, `prospect_coverage_team_guards`, `tenant_prospects`, `prospect_coverage_events`, `prospect_qualification_contract_metadata`, `prospect_qualification_team_guards`, `prospect_qualification_facts`.

**Tenant IAM and approvals:** `tenants`, `tenant_memberships`, `organization_units`, `organization_memberships`, `permissions`, `roles`, `role_permission_bindings`, `member_role_assignments`, `member_permission_grants`, `authorization_revisions`, `authorization_audit_events`, `platform_operators`, `platform_operator_mfa`, `platform_mfa_challenges`, `platform_mfa_recovery_codes`, `platform_roles`, `platform_role_permissions`, `platform_operator_role_assignments`, `platform_audit_events`, `tenant_lifecycle_events`, `support_access_requests`, `support_sessions`, `approval_workflow_definitions`, `approval_workflow_versions`, `approval_nodes`, `approval_instances`, `approval_tasks`, `approval_actions`, `approval_delegations`, `approval_outbox_events`.

## HTTP route registration surface

The backend registers 29 route modules from `backend/src/server.ts`:

`communication`, `prospect-list`, `system`, `mail`, `auth`, `outreach`, `deals`, `workspace`, `iam`, `customers`, `ai-engine`, `leads`, `lead-ads`, `notify`, `social`, `commission`, `kb`, `exchange`, `knowledge-exams`, `trade-documents`, `packaging-plans`, `tools`, `organizations`, `agent`, `orders`, `files`, `lead-finder`, `prospecting`, `reports`.

Important source-specific behavior already observed in route implementations:
- Customer intake can parse uploaded source files through a local Runner/CLI, but deliberately does not auto-save; the user reviews the fields and confirms.
- Prospecting has first-class campaigns, strategies, schedules, runs, super-search missions, live events, agent jobs, retries, and explicit run transitions.
- Trade-document operations include OCR, import analysis, recognition templates, advanced templates, quotation history and deal-price synchronization.
- IAM routes include member/role/permission management, platform operations, MFA, audit and configurable approval workflows.

Each route module still needs endpoint-by-endpoint extraction and a NocoBase API/Service mapping before implementation.

## Frontend feature module surface

The 56 direct frontend module entries observed under `frontend/src/modules` are:

`access-control`, `agent`, `ai-engine-settings`, `auth`, `auto-flow`, `collaboration`, `commission`, `container-load`, `customer-detail`, `customer-intake`, `customers`, `dashboard`, `database-maintenance`, `date-time-picker`, `deals`, `development-email`, `ec-charts`, `email-return-flow`, `events`, `exams`, `exchange`, `file-center`, `insights`, `kb-training`, `knowledge`, `lead-ads`, `lead-finder`, `lead-sources`, `leads`, `logs`, `mail-center`, `maintenance-center`, `models`, `navigation`, `notify-wecom`, `orders`, `outreach`, `packaging-plans`, `plan-tasks`, `platform-approvals`, `products`, `profile`, `prospecting`, `reports`, `sales-skill-center`, `sales-training`, `shared`, `shipments`, `social`, `suppliers`, `tools`, `trade-documents`, `ui`, `wecom`, `whatsapp`, `workspace`.

There are also dedicated integration center and local-runner UI modules under `frontend/src/integrations`.

## Next audit actions

- Extract every route's HTTP method, path, auth middleware, permission check, validation schema, side effect and response.
- Trace all 132 tables to their service/repository and migration ownership; identify JSON-backed or derived fields and relationships.
- Map each frontend module to navigation entries, actions, backend endpoints and role visibility.
- Review all backend and frontend tests to determine which behaviors are already regression-protected.
- Design NocoBase collections in domain groups; preserve event ledgers, leases, idempotency and approval/outbox patterns where needed rather than flattening them into ordinary CRUD.


## Runtime MySQL schema beyond the static SQL file

The runtime schema is not represented by `backend/schema.mysql.sql` alone. `backend/src/mysql-store.ts` contains 130 distinct named `CREATE TABLE` targets in addition to the 132 distinct table names in the static schema file; their union is 182 distinct table names. Some runtime targets are only declared in the store migration path, and dedicated repositories also own schema creation/migrations.

Runtime-only names found in `mysql-store.ts` include:

`goodjob_schema_migrations`, `customer_ownership_events`, `deal_events`, `plan_tasks`, `plan_templates`, `prospect_touchpoints`, `outbound_email_logs`, `procurement_signals`, `deal_recommendations`, `products`, `shipments`, `orders`, `order_items`, `order_events`, `order_files`, `logs`, `provider_response_cache`, `prospect_schedules`, `prospect_run_feed_events`, `market_opportunity_batches`, `market_opportunity_snapshots`, `market_opportunity_calculation_events`, `agent_runs`, `agent_run_steps`, `agent_run_events`, `agent_mission_checkpoints`, `agent_memories`, `agent_knowledge_documents`, `agent_trigger_rules`, `agent_trigger_events`, `agent_model_calls`, `agent_evaluation_runs`, `outreach_sequences`, `prospect_outreach_batches`, `prospect_outreach_plans`, `customer_maintenance_watches`, `sales_distillations`, `sales_playbook_activations`, `sales_training_runs`, `prospect_candidate_processing`, `trade_document_recognition_templates`, `wecom_command_endpoints`, `wecom_member_bindings`, `wecom_command_receipts`, `whatsapp_bindings`, `whatsapp_messages`, `daily_reports`, `daily_report_comments`, `internal_messages`, `peers`.

This confirms that the static 132-table list is not the complete GoodJob persistence model. In particular, orders, order items, order events, shipments, products, file governance, mail and integration persistence must be traced through runtime schema builders and repositories, not inferred from the static SQL file alone.

## Data model risks identified

- GoodJob uses both a static MySQL schema and runtime schema creation/migration logic; a table-name-only audit is insufficient.
- Some high-value business records are persisted in runtime-created tables (for example `orders`, `order_items`, `order_events`) and would be missed by reading only `schema.mysql.sql`.
- CRM data includes generated tenant projections and owner/team columns; NocoBase data scopes must preserve the effective isolation semantics rather than merely copying the columns.
- Prospecting execution state includes lease fencing tokens, epochs, checkpoints, idempotency keys, request hashes and accounting evidence; these are correctness controls, not optional metadata.
- Agent jobs and payloads have dedicated security/encryption helpers; do not import or expose raw payloads as ordinary UI-readable fields.
- The source includes separate file, mail, integration, knowledge governance, IAM and approval repositories; their schema contracts must be audited independently.
