# CRM Repository / Service / Route Audit — Pass 1

Source baseline: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb`.
Scope of this pass: customer creation/list scope, lead assignment, deal lifecycle and won-deal order handoff, order creation/edit/status transitions. This is a source-code behavior audit, not a claim that destination code exists.

## Executive findings

1. The current CRM persistence boundary is mixed. Core customer/lead/deal/order routes mostly mutate arrays in `getStore()` and call `store.persist()`; several specialized domains already use dedicated repositories. The NocoBase migration must move canonical writes to NocoBase repositories/transactions rather than reproduce the mutable in-memory store.
2. Record access is not one universal owner check. Customer pool scope, customer writability, lead assignment permission, deal visibility/customer writability and order visibility are separate business policies. They must be represented explicitly in authorization resources and service predicates.
3. Deal stage progression is a domain command, not a generic PATCH. It validates adjacent transitions, privileged skip/rollback reasons, expected close date and won evidence; creates stage events; updates customer lifecycle; and may derive an order.
4. Won-deal → order creation is deliberately best-effort after the deal is marked won. The source catches auto-order creation errors and persists the won deal. The destination must preserve the business fact and provide a visible/retryable reconciliation path rather than making the whole deal transition depend on order creation.
5. Order updates use optimistic concurrency via `expectedUpdatedAt`; order status changes use `expectedStatus`, guarded transition validation, override permission, document checks and second confirmation. These are distinct concurrency contracts.
6. Several source writes are not transactional across their related in-memory records. NocoBase should strengthen atomicity where the invariant spans multiple collections, while preserving intentional separation of business facts (e.g. deal won vs derived order).

## Source evidence and behavior

### Customer

Source: `backend/src/routes/customers.ts` (`registerCustomersRoutes`, `findDuplicateCustomer`).

- `GET /api/customers?scope=mine|public|team`: scope is validated; public pool is restricted to the user's team; other scopes flow through `ownedCustomersFor`. Response includes mine/public counts and pipeline-enriched records.
- `POST /api/customers`: Zod validates company, country, contact, WhatsApp E.164-like `+` prefix, grade, lifecycle status, health and trade defaults. Duplicate key is normalized company + country within the same team. Duplicate returns 409 with `CUSTOMER_DUPLICATE` and `existingId`.
- Owner/team are assigned from the authenticated user; customer is inserted then persisted.
- Customer intake is intentionally a draft/prefill flow: uploaded source files are staged and parsed; the user must review and explicitly save the customer. Do not turn AI extraction into automatic canonical record creation.

**Destination requirements**
- Collections: customers, customer activities, customer ownership history, customer-pool membership/state, and optional customer-intelligence proposals (do not assume full multi-contact model without source evidence).
- Duplicate detection needs a normalized key and database uniqueness/transaction strategy scoped by tenant/team; an application-level pre-check alone is race-prone.
- Separate read scopes (mine/team/public) from write/claim/release actions. A visible public-pool record is not automatically writable by every viewer.
- Intake files require owner/team-bound staging, expiry/orphan cleanup and deletion of originals/derived text at terminal state.

### Leads and assignment

Sources: `backend/src/routes/leads.ts`, `backend/src/lead-assignment.ts`.

- `GET /api/leads` filters by `canSeeOwner(user, ownerId, teamId)` and separately includes/excludes soft-deleted records using `trash=true`.
- Assignment endpoints require `lead.assign`; assignable members must be active, in the same team and not platform super-admins.
- Assignment eligibility: team must match; supervisors have broader subordinate scope; ordinary users can assign leads currently owned by them or previously assigned by them.
- Target owner is revalidated as active and same-team at command time.
- Assignment mutates owner/assignment metadata and appends a system activity. Single and bulk assignment persist only when a change occurred. Bulk assignment deduplicates input IDs and returns per-lead skipped reasons rather than all-or-nothing behavior.
- Route registration order matters: fixed paths such as `/api/leads/assignments` and `/api/leads/assignable-members` must precede `/api/leads/:id`.

**Destination requirements**
- Model assignment as a command with a durable assignment history/activity record, not a direct owner field update.
- Keep permission-to-assign separate from record visibility and target-member eligibility.
- Bulk assignment should preserve per-item outcome semantics and be idempotent under retry; use a transaction or explicit partial-success contract and report the result.
- Add race tests for concurrent reassignment and user deactivation/team change.

### Deals

Source: `backend/src/routes/deals.ts`.

- List endpoint scopes deals with `canSeeOwner` and returns only events belonging to visible deal IDs.
- Create requires a writable customer; initial stage is `询盘`; owner/team are inherited from the selected customer. Multiple line items are normalized and summarized; recommendation conversion checks owner/team, pending state and that the candidate has already been confirmed to the same canonical customer.
- Update requires visible deal, non-archived state, writable related customer and writable target customer. It rebinds owner/team from customer and records a change event for customer, amount/currency or next-action changes.
- Stage command rejects closed/archived deals, requires adjacent movement by default, requires elevated scope plus reason for multi-stage jumps, requires reason for rollback, expected close date from quote stage onward, and customer confirmation evidence for won.
- Won updates deal stage/amount type/closedAt/wonReason, marks customer lifecycle won, appends a deal event and acquisition outcome feedback. It then calls `ensureOrderForWonDeal` inside try/catch; failure is logged but does not roll back won state.
- Deal event creation endpoint updates next action and appends event. Its persistence is fire-and-forget with error logging in this source path; destination should avoid returning success before durable commit.
- Archive is limited to won deals; restore only clears archive flag and intentionally leaves stage and linked data unchanged.

**Destination requirements**
- Expose commands such as `createDeal`, `updateDeal`, `transitionDealStage`, `archiveDeal`, `restoreDeal`, `recordDealActivity`; do not expose stage changes as unrestricted collection updates.
- Stage transition must atomically write deal, customer lifecycle, deal event and outcome feedback where they share the same database. The order is a separate derived fact and should have a durable outbox/retry/reconciliation record if creation fails.
- Add transition history with from/to stage, operator, reason, evidence and timestamps. Keep privileged transition scope and customer write permission distinct.
- Prevent duplicate won-order creation with a unique constraint on the intended source key (deal + split sequence) and transaction-safe insert-or-return-existing semantics.

### Orders and fulfillment

Sources: `backend/src/routes/orders.ts`, `backend/src/order-service.ts`.

- Manual order creation validates customer visibility, optionally resolves a visible deal, normalizes up to 100 line items, calculates line/total amounts with two-decimal rounding, assigns owner/team from deal/customer, creates an event and links `deal.orderId`. It checks generated order-number collision before insert.
- Order list/detail/summary use `orderVisible`, not merely `canSeeOwner`; detail combines items, events, shipments, trade documents and both legacy order-file assets and new file references.
- Order update accepts `expectedUpdatedAt`; stale values return 409. After shipped/delivered/completed/cancelled, substantive trade fields and line items are locked, but company order number, buyer PO, ERP number and remark can still be updated. If any item has shipped quantity, line items cannot be replaced.
- Status command accepts `expectedStatus`; calls `checkOrderTransition` with items, documents, reason, document waiver and second-confirm flags. Override permission is separately checked. Status timestamps are cleared/rebuilt on backward/forward transitions and an order event is appended.
- `ensureOrderForWonDeal` returns the existing order for `dealId + splitSeq=1`; otherwise it builds line items from deal items, creates a pending order, appends created event and writes `deal.orderId`. This helper mutates in-memory arrays; it is not a database-level atomic upsert.
- Fulfillment derives shipped quantity from non-draft shipments, matching order item ID first and normalized product/model as fallback. Shipment changes can move order status and create events.

**Destination requirements**
- Collections: orders, order items, order events, shipments, shipment items, file references, and explicit trade-document relations.
- Use transaction for order + items + created event + deal link. Unique constraints required for system order number and source deal/split sequence.
- Optimistic concurrency should use a persisted version integer or `updatedAt` compare-and-set in the same update statement; checking a value in application memory is insufficient under concurrent requests.
- Status transitions must be a service command with a transition matrix, document readiness, waiver/second-confirm audit and privileged override.
- Keep post-shipment locks field-specific; do not lock harmless identifiers if the source permits them to be corrected later.
- Preserve both legacy asset links and new file references during staged migration; deduplicate display and provide a cutover/retirement plan.

## Cross-cutting gaps and migration risks

| Risk | Source observation | NocoBase 3 implementation control |
| --- | --- | --- |
| Mutable store / lost updates | Core routes mutate shared arrays then call `persist()` | Repository writes, DB transactions, optimistic locking and unique constraints |
| Scope drift | Customer pool, lead assignment, deal and order use different predicates | Declare resources/actions and apply record policies in both list and command paths |
| Partial multi-record writes | Deal event path is fire-and-forget; won/order are separate facts | Await durable writes; use transaction for same fact, outbox/reconciliation for derived fact |
| Duplicate creation | IDs generated with timestamp/random; app-level duplicate/order number checks | Database unique indexes and retry-safe command semantics |
| Audit loss | Events/activities carry domain semantics | Preserve append-only event history and actor/reason fields |
| Route collisions | Express parameter routes depend on registration order | Explicit route ordering and tests for static routes before parameter routes |
| File compatibility | Order detail merges legacy assets and file references | Dual-read migration, stable IDs, deduplication, measured cutover |

## Required NocoBase 3 test matrix

- Customer: team-scoped duplicate race; public-pool read vs claim/write; cross-team IDOR; intake draft does not create canonical customer.
- Lead: ordinary user own/assigned-by boundaries; supervisor scope; target inactive/cross-team rejection; duplicate IDs in bulk request; concurrent reassignment; soft-deleted lead rejection.
- Deal: cross-team visibility; non-writable customer; stage adjacency; privileged skip/rollback with reason; missing close date; missing won evidence; archived transition rejection; exactly-once order derivation; simulated order-creation failure with won deal retained and retry discoverable.
- Order: order visibility and field restrictions; concurrent stale update; expected status mismatch; document readiness/waiver/second confirmation; status override; shipped quantity prevents line replacement; unique order number and deal/split uniqueness; fulfillment idempotency.
- Database integration: run transaction/unique/locking tests against the supported production database engine, not only mocked repositories.

## NocoBase 3 mapping

- Use application-owned CRM/Sales services and collections, while reusing NocoBase authentication/users/authorization/file foundations where their public contracts fit.
- Register every business action and collection resource with Authorization. A collection existing in the database does not automatically make it protected by the permission model; list queries and service repositories must apply the effective policy.
- Implement schema and data changes as versioned migrations; test both upgrade and rollback against a real database.
- Keep business pages, APIs, permission declarations, and migrations in the application repository; do not move GoodJob business code into framework-global NocoBase packages.

## Audit status

- [x] Customer list scope and create/duplicate behavior.
- [x] Lead list and assignment behavior.
- [x] Deal create/update/stage/archive/restore and won-order handoff.
- [x] Order create/list/detail/edit/status and won-order builder.
- [ ] Complete customer claim/release, customer activities, intelligence acceptance/rejection and customer patch route details.
- [ ] Complete lead create/update/convert/activity/restore/delete route details.
- [ ] Audit lost-deal review, deal recommendations, quote/probability and customs handoff services.
- [ ] Trace all order shipment, trade-document, file and ERP sync side effects to their repositories/tests.
- [ ] Map every route to frontend caller and exact test cases.
- [ ] Implement and run NocoBase 3 services, migrations, API and permission tests (blocked until runnable checkout/workspace is available).

## Primary source files

- `backend/src/routes/customers.ts`
- `backend/src/routes/leads.ts`
- `backend/src/lead-assignment.ts`
- `backend/src/routes/deals.ts`
- `backend/src/routes/orders.ts`
- `backend/src/order-service.ts`
