# CRM Workflow Audit — Pass 3: Destructive Operations, Supplier Repository and Prospect Conversion

Source baseline: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb`.

This pass traces destructive customer/supplier operations and the dedicated prospect-to-lead conversion contract. It is an audit artifact, not migrated NocoBase implementation or test evidence.

## 1. Customer bulk delete — destructive cascade contract

Source: `backend/src/routes/customers.ts`, `POST /api/customers/bulk-delete`.

### Request and authorization

- Request body is `{ ids: string[] }`, minimum 1 and maximum 200; the route deduplicates IDs.
- Only customers that are not in the public pool and satisfy `canSeeOwner(user, ownerId, teamId)` are eligible.
- If no eligible records remain, the route returns 404. It does not require every requested ID to be deletable; mixed valid/invalid requests can partially delete the eligible subset.
- This route uses visibility rather than a separately named `customer.delete` IAM permission in the handler. The API policy classifier maps customer bulk-delete to `customer.delete`; target permission enforcement must reconcile both layers and not assume visibility alone is sufficient.

### Side effects actually performed

The handler removes:
- customer master rows from the in-memory store;
- customer activities for those customer IDs;
- customer intelligence suggestions for those customer IDs;
- deals whose `customerId` matches, plus their deal events;
- todos visible as personal data to the current user when their `related` or `title` contains any deleted company name.

Then it awaits broad `store.persist()` and returns deleted customer objects and the remaining owned customer list.

### Important gaps / migration hazards

1. **Name-based todo cascade is not referential integrity.** A todo is selected by substring matching company name in title/related text. This can delete an unrelated task that happens to mention the same company; conversely, tasks without the company string survive. NocoBase must use explicit relation IDs and define the intended cascade/retain policy.
2. **The cascade is incomplete relative to the wider domain.** This handler does not visibly cascade leads, orders, shipments, trade documents, file references, procurement context, prospect lineage, or external integration artifacts. Do not infer that those are safely deleted or automatically detached.
3. **Orders may outlive their customer/deal.** The order visibility and trade-document workflows must be checked for foreign-key behavior and historical retention before implementing customer deletion. Prefer archive/deactivate or a guarded deletion policy where trade records exist.
4. **No single DB transaction is visible at the route boundary.** Array mutations are persisted via broad store persistence. The target should implement a transactional deletion command with preflight dependency counts, explicit confirmation, immutable audit record, and a defined policy for each dependent aggregate.
5. **Partial selection semantics need an explicit UX contract.** Return deleted, skipped and reason-coded IDs; do not silently present a partial deletion as full success.
6. The returned `deleted` records include customer data; target responses should return minimal deletion receipts rather than echoing unnecessary PII.

### Target command contract

Implement `deleteCustomers(ids, expectedVersions, actor)` as a domain command:
- enforce tenant/team and explicit delete permission per row;
- lock or CAS each customer and re-check dependency policy inside the transaction;
- use FK-backed relation IDs, never company-name substring matching;
- retain legally/operationally required order, shipment, trade-document and audit history;
- detach or cascade activities, suggestions, deals, todos and files only according to documented policy;
- write a deletion/audit event and return per-ID outcomes;
- enqueue external cleanup only through an idempotent outbox after commit.

## 2. Supplier repository — separate team-owned aggregate

Sources:
- `backend/src/routes/customers.ts` supplier endpoints
- `backend/src/supplier-repository.ts`
- `backend/src/supplier-repository-test.ts`

### Ownership and access

- Supplier list is scoped by `teamId`, not creator `ownerId`: suppliers are team assets and remain visible if the original creator leaves or is disabled.
- Create records both owner and team. Duplicate detection normalizes company name (trim, lowercase, remove whitespace) plus country.
- Supplier code is unique by `(team_id, supplier_code)`; schema bootstrap backfills missing codes and attempts to add the unique index for legacy tables.
- Update and bulk-delete are team-scoped. Repository `removeMany` optionally supports owner filters, but the current route calls it with only `teamId`, consistent with team-wide supplier access.

### Bulk delete and file references

- `removeMany` selects matching supplier IDs in the team, then issues a separate DELETE. It is not wrapped in a visible transaction with dependent file-reference cleanup.
- After supplier deletion, the route calls `removeReferencesForEntity("supplier", id)` for each deleted supplier using `Promise.all`; individual reference-removal errors are swallowed and converted to zero.
- Therefore supplier deletion may succeed while one or more file references remain. The endpoint still returns success and a refreshed supplier list. This can leave orphaned references / inflated reference counts that prevent file deletion.
- The cleanup is post-delete, not atomic; there is also a failure window between supplier deletion and reference cleanup.

### Target requirements

- Model suppliers as a distinct collection with team ownership and creator metadata.
- Preserve team-wide visibility and code uniqueness; do not mistakenly apply customer owner-level visibility.
- Use a transaction for supplier deletion + reference detach where both share the same database. If file storage is external, use an outbox with retry/reconciliation and visible cleanup status.
- Report cleanup failures; do not swallow them without an operational record.
- Preserve supplier duplicate normalization and legacy code backfill as an explicit migration, not an application-start side effect.

## 3. Customer update lifecycle semantics

Source: `backend/src/routes/customers.ts`, `PATCH /api/customers/:id`.

- The patch schema is a partial whitelist, including company/contact, stage, amount, health, grade, lifecycleStatus, reminder, billing/document fields and contact channels.
- Writable-customer resolution is performed before mutation; public-pool records are not implicitly writable through this generic patch route.
- `companyFullName` and `billingName` are mirrored with fallback behavior to avoid leaving the billing/legal display name empty when one side is edited.
- Setting `lifecycleStatus = "won"` fills `wonAt` if absent. Setting it to `"open"` clears `wonAt` and `wonByDealId`.
- The handler then applies normalized fields and persists. This is a convenience patch, not a complete deal closure workflow; it can mark customer lifecycle as won independently of a won deal. Preserve this distinction and do not equate customer lifecycle with deal stage.

Target should retain field-level validation, billing-name mirroring and explicit lifecycle semantics, while considering a dedicated command/audit event for lifecycle changes. Do not allow a generic customer patch to mutate deal/order lifecycle state.

## 4. Prospect-to-lead conversion — approval, proof, idempotency and tenant boundary

Sources:
- `backend/src/prospect-lead-conversion.ts`
- `backend/src/routes/prospecting.ts`
- `backend/src/routes/prospect-list.ts`
- `backend/src/prospect-lead-conversion-test.ts`

### Public operation contract

- Operation code is fixed to `convert_prospect_to_lead_v1`; mode is `create_new` or `link_existing`.
- The body requires an approved `decisionId`; linking an existing lead requires `existingLeadId`, while create-new forbids it.
- The route requires an `Idempotency-Key` header. Service validation requires 8–200 characters from a constrained safe character set.
- The route supplies `teamId` and `ownerId` from the authenticated session, never from request body. It reloads candidate state after conversion.
- Conversion is not a generic CRUD endpoint and must remain a human-confirmed command.

### Domain invariants

- Approval decision must exist, belong to the same team/owner/prospect context and remain current; stale approval is rejected.
- Prospect must pass current contactability/qualification requirements; evidence snapshots are retained and bounded.
- Canonical request payload is hashed with HMAC-SHA256 using a coverage secret; comparisons use constant-time hash comparison.
- Deterministic IDs bind the conversion artifacts to the idempotency key. A replay with the same key and same request returns the original lead/activity/source event; reusing the key with a different payload is an idempotency conflict.
- A second distinct conversion request for the same prospect is rejected as already completed.
- `link_existing` can only link a lead belonging to the same team and owner; inaccessible lead is deliberately returned as not found.
- Conversion writes lead (or links existing lead), source event, lead activity, prospect converted state and prospect coverage disposition. The source test exercises replay, conflict, approval/staleness, owner isolation and link-existing behavior.

### Route-level follow-up side effects

After the conversion service returns, the route reloads prospect candidates, finds linked website opportunities for the same team/owner/prospect, migrates follow-up todos and procurement context to the lead, then persists candidate changes. On a newly created non-replay it notifies the lead and persists again.

This means the service's core conversion result and route-level follow-up/procurement migration/notification are separate persistence stages. A failure after the core conversion can leave the lead converted while candidate follow-up migration or notification is incomplete. Target should put internal DB changes in one transaction and use an outbox for notifications/external effects, with idempotent repair jobs for linked opportunity context.

### Tests and remaining proof

- `prospect-lead-conversion-test.ts` is a substantial in-memory service test suite (756 lines); it is not by itself proof of concurrent MySQL transaction behavior.
- The service defines explicit MySQL transaction-required, concurrency-retry-exhausted and commit-outcome-unknown error codes. The MySQL adapter and its integration tests must be audited separately before asserting DB atomicity.
- Do not weaken the source's strict same-owner/team checks, approval decision, freshness, HMAC request binding, idempotency or evidence lineage when porting.

## 5. Required NocoBase 3 acceptance tests

1. Customer bulk delete rejects unauthorized rows and reports mixed eligible/ineligible IDs explicitly.
2. Customer deletion with open deals, won deals, orders, shipments, trade documents and file references follows the selected dependency policy without orphaning historical records.
3. A todo mentioning the same company name but linked to another customer is never deleted by name collision.
4. Concurrent customer delete/update and customer delete/deal-create are serialized or rejected using version/CAS checks.
5. Supplier visibility is team-wide across creator changes, but cross-team list/update/delete is impossible.
6. Supplier bulk deletion either atomically detaches file references or creates durable cleanup work; injected cleanup failure is observable and retryable.
7. Supplier duplicate company/country normalization and supplier-code uniqueness survive concurrent create.
8. Customer lifecycle open/won changes preserve wonAt/wonByDealId semantics and do not silently mutate deal/order state.
9. Prospect conversion requires approved, current decision and session-derived team/owner.
10. Same idempotency key + same payload replays; same key + changed payload conflicts; different key after completed conversion is rejected.
11. Linking a lead from another owner/team returns not found and makes no state change.
12. Conversion persists lead, source event, activity, prospect disposition and internal opportunity-context migration atomically; notification failure is recovered through an outbox without duplicating the lead.

## 6. NocoBase mapping

- Customer deletion: explicit CRM domain command + dependency policy + audit/outbox; do not use raw collection cascade.
- Supplier: dedicated `suppliers` collection and repository/service with team-level ACL, supplier code allocator and duplicate constraint.
- Supplier files: NocoBase file references plus entity relation; cleanup reconciler for external storage.
- Prospect conversion: Prospecting domain service command, approval decision relation, evidence snapshot, idempotency ledger, immutable source event and transactional lead/activity/disposition writes.
- Candidate follow-up migration: same transaction for DB records; external notifications via outbox.

