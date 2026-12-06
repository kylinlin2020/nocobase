# CRM Conversion and Order Lifecycle Audit — Pass 11

Source revision: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb`  
Target: NocoBase 3 application on `feat/v3-goodjob-crm-migration`  
Scope: lead conversion, customer lifecycle and pool ownership, deal stage/closure, won-deal order handoff, manual order creation, deletion and recovery boundaries.

This is a source-behavior audit and target design. It does not claim that these features have been implemented in NocoBase or that source tests/builds were run.

## 1. Source files inspected

| Source file | Relevant behavior |
| --- | --- |
| `backend/src/routes/leads.ts` | Conversion preview and `POST /api/leads/:id/convert`; lead status, converted customer/deal anchors; trash, restore and permanent-delete guards |
| `backend/src/routes/customers.ts` | Customer create/update, lifecycle status, release/claim, bulk delete and activities |
| `backend/src/customer-public-pool.ts` | Ownership mutation invariants and in-memory state transition |
| `backend/src/mysql-store.ts` | MySQL row lock, ownership version CAS, todo cancellation and ownership event transaction |
| `backend/src/routes/deals.ts` | Deal create/edit, stage transitions, won/lost, archive/restore, duplicate and delete |
| `backend/src/order-service.ts` | Order number/split sequence, won-deal order builder, idempotent-in-process lookup, fulfillment derivation |
| `backend/src/routes/orders.ts` | Manual order create/edit/status, missing-order view and backfill |

## 2. Lead → Customer → optional Deal conversion

### Observed contract

- `GET /api/leads/:id/conversion-preview` returns the visible, non-deleted lead and customer matches.
- Customer matching is heuristic, not canonical identity resolution: normalized company equality adds 80 points; exact email match adds 100; matching email domain adds 50. Existing customer visibility is checked and public-pool customers are excluded.
- `POST /api/leads/:id/convert` accepts `customerMode=create|existing`, optional `customerId`, optional `createDeal`, and a compact optional deal payload.
- The route rejects prospect-sourced leads with `PROSPECT_CUSTOMER_CONVERSION_REQUIRED`; these must use the dedicated prospect-to-customer workflow.
- Repeating conversion after `convertedCustomerId` is set returns the existing customer/deal and `duplicate: true`.
- Create mode copies lead company/country/contact/owner/team/source into a new customer. Existing mode requires `findWritableCustomer`.
- Optional deal creation links the deal to that customer and creates a deal-created event.
- The lead is then marked `status=converted`, `stage=已转化`, and receives `convertedCustomerId` / `convertedDealId` references plus a system activity.
- The route mutates customer, optional deal, deal event, lead and lead activity in memory and calls `store.persist()` once. There is no explicit idempotency key, transaction boundary or unique conversion record in this route.

### Migration requirements

1. Implement one domain command, `convertLeadToCustomer`, not a client-side sequence of collection creates.
2. Require the lead to be visible, active and not deleted; enforce customer ownership/write policy server-side.
3. Persist lead, customer (new or existing link), optional deal, source/activity events and conversion record in one database transaction.
4. Add a unique conversion constraint on `lead_id`; use a request idempotency key and canonical request hash. Same key + same hash replays the original result; same key + different hash conflicts. A second distinct request for an already-converted lead returns the existing linkage only if the requested semantics are identical; otherwise reject.
5. Preserve prospect-origin routing restrictions and never bypass contactability/qualification approvals by calling generic lead conversion.
6. Keep matching suggestions as suggestions. Company/email/domain similarity must not silently merge two organizations or customers.
7. Preserve the original lead and its source evidence as an immutable conversion lineage; do not delete the source lead after conversion.

## 3. Customer lifecycle and customer pool

### Observed contract

- Customer lifecycle is `open|won`, distinct from deal stage and order status. Updating a customer to `won` sets `wonAt`; setting it back to `open` clears `wonAt` and `wonByDealId`.
- Customer list scopes are `mine|public|team`; public customers are team-scoped.
- Release requires a reason, permission and ownership visibility. It rejects customers already public and customers with an active deal (not archived, and stage neither `成交` nor `丢单`).
- Claim is restricted to a public customer in the actor's team and requires `customer.pool.claim`.
- Both routes accept optional `expectedVersion`; the domain increments `ownershipVersion`.
- Release clears owner, marks the customer public, stores previous owner/reason/actor/time, and cancels unfinished customer todos. Claim assigns the actor and marks the customer owned.
- Ownership changes create `customer_ownership_events`.
- MySQL implementation uses a transaction and `SELECT ... FROM customers WHERE id=? FOR UPDATE`, checks the ownership version, updates customer with a version predicate, locks unfinished todos, updates them, inserts the ownership event, reloads the customer and commits. This is a real row-lock/CAS implementation, not merely an in-memory check.
- The route exposes release and claim; no separate general transfer endpoint was observed in the inspected customer route sections. Claim/release must not be misrepresented as an arbitrary owner-to-owner transfer.

### Risks and target decisions

- The MySQL transaction protects the customer row and todo/event writes, but the active-deal predicate is derived from the in-memory store/domain check rather than visibly locking all relevant deal rows in the inspected repository section. Concurrent deal creation or stage changes could race a release. Target release must lock/check active deals in the same transaction, or enforce a serializable aggregate command with a customer/deal concurrency strategy.
- Optional `expectedVersion` means callers can omit the client version. Target APIs should require an expected version for interactive ownership mutations (or use a mandatory server-generated command version) and return a conflict on stale state.
- Release and claim must be team-scoped. Do not expose a public-pool customer across teams.
- Cancelling todos must be explicit, scoped by `customer_id`, and preserve cancellation reason/history. Do not use fuzzy customer-name matching.
- A dedicated transfer command should record from/to owner, reason, actor, timestamp and version increment, and should not be implemented as a silent claim/release shortcut.
- Customer ownership is distinct from lead assignment, prospect candidate owner and deal owner. A customer transfer must not implicitly rewrite those other ownership domains.

## 4. Deal lifecycle and closure

### Observed contract

- Deal stages: `询盘`, `已联系`, `已报价`, `样品`, `谈判`, `成交`, `丢单`.
- Deal creation requires a writable customer. Multi-line items are supported; when items exist, amount is calculated from line items and rounded to cents. Otherwise amount may be explicit or derived from quantity × unit price.
- Generic deal PATCH is a full deal-body contract, not a narrow stage update. Archived deals cannot be edited; the existing and replacement customer must both be writable.
- Dedicated `PATCH /api/deals/:id/stage` requires result, next action and next-action date. Default progression is one adjacent active stage; skipping more than one requires elevated scope and a transition reason. Entering quote and later stages requires expected close date. Won requires a written customer-confirmation basis.
- Won changes deal amount type to `won`, sets closure timestamp/reason, and marks the associated customer lifecycle `won`, retaining `wonByDealId` if not already set.
- Won also records acquisition outcome feedback and attempts automatic order creation. Failure is caught/logged and does not roll back the won deal.
- Lost is a separate command requiring category and reason, with optional revisit date. A won deal cannot be marked lost.
- Only won deals can be archived. Restore only removes the archive marker; it does not reopen or change the won stage. Duplicating a deal creates a new inquiry-stage deal and does not copy its history/documents.
- Deal event persistence is not consistently awaited in all endpoints; e.g. ordinary event append uses fire-and-forget persistence. The main stage route awaits persistence.
- Deal deletion removes associated deal events, quote history and todos; it is blocked when linked trade documents exist (inspect route guard before implementation).

### Migration requirements

1. Model stage transitions as explicit commands and a server-side transition table. Do not permit generic collection PATCH to set `成交` or `丢单`.
2. Preserve stage history and required evidence. Won requires customer confirmation basis; lost requires category/reason and optional revisit plan.
3. Keep `Customer.lifecycleStatus`, `Deal.stage` and `Order.status` as independent state machines. A won deal may set customer lifecycle to won, but reopening customer lifecycle must not silently reopen or rewrite a deal.
4. Make event writes transactional with the aggregate state change. Avoid fire-and-forget persistence for business facts.
5. Enforce same-team and customer-write policies for every deal command, including archive, restore, duplicate and delete.
6. Protect deal deletion against linked trade documents, orders, shipments and other durable references. Prefer archive/soft-delete plus retention over destructive cascades for commercial records.

## 5. Won deal → Order handoff

### Observed contract

- `ensureOrderForWonDeal` checks the in-memory order collection for `dealId + splitSeq=1`; if found, it returns the existing order/items. Otherwise it builds one order and its items, appends an order-created event and writes `deal.orderId`.
- Auto-generated order has `source=deal_auto`, `splitSeq=1`, customer/deal ownership, customer default Incoterm/payment/discharge port, and pending status. Company order number remains blank for manual entry.
- Deal line items are copied to order items; if no deal items exist, one fallback line is created from deal product/title, quantity and unit price.
- This helper is synchronous over the in-memory store. Its lookup is not a database unique constraint or atomic upsert; concurrent processes can race.
- The deal stage route catches auto-order creation failure and continues committing the won deal. Orders API exposes missing won-deal orders and a backfill endpoint. Backfill defaults to dry-run and can create missing orders when explicitly requested.
- Manual order creation accepts a customer and optional deal. It calculates a split sequence, stores order/items/event and updates `deal.orderId`. The route must validate the deal/customer relationship, team and write scope; do not trust a supplied deal ID alone.
- Order edit accepts `expectedUpdatedAt` and rejects stale updates when supplied. Substantive commercial fields are locked after shipped/delivered/completed/cancelled; order numbers and notes remain editable. Status command accepts `expectedStatus` and runs document/transition/override/second-confirm checks.
- Order status and fulfillment are distinct from deal closure. Shipment-derived shipped quantities recalculate from shipment facts rather than additive increments.

### Target design: durable handoff

Use a transaction + outbox/reconciliation model:

1. `transitionDealToWon` locks the deal and customer rows, validates the current stage/version and won evidence, updates deal/customer, inserts the stage event and inserts an `order_handoff_jobs` outbox row in one transaction.
2. A worker claims the handoff job with a lease/fencing token. The order creation transaction locks the deal, checks unique `(deal_id, split_seq)`, creates the order, order items, order event, sets `deal.order_id`, and marks the handoff job complete atomically.
3. Add a unique database constraint on `(deal_id, split_seq)`; enforce at most one auto-generated `split_seq=1` order per deal. Manual split orders may use later sequence numbers only through an explicit command.
4. Store immutable source snapshot/hash for copied deal items, currency and customer defaults. Later deal edits must not rewrite the order.
5. On transient failure, retry safely. On unknown commit outcome, query by unique source identity before retrying. Never create a second order because a worker timed out.
6. Keep a reconciliation screen/report for won deals without an order, failed handoff jobs and mismatched `deal.order_id` pointers. Backfill must be dry-run by default, permission-gated, bounded, idempotent and auditable.
7. Keep order numbering and split-sequence allocation database-backed; the current in-memory max+1 calculation is not safe across multiple app processes.
8. Preserve manual order creation as a distinct workflow. Validate that the selected deal belongs to the selected customer and the actor's authorized team/scope. Do not overwrite an existing primary order pointer without an explicit split/replace decision.

## 6. Customer and deal deletion integrity

- Lead permanent deletion is blocked after conversion because the source lead is required for traceability.
- Customer bulk deletion currently removes customer activities, customer-intelligence suggestions, all deals for the customer, deal events, quote history and matching todos. Todo matching uses customer company-name substring checks in title/related text, which is not a reliable foreign-key cascade and may remove unrelated todos.
- The inspected bulk-delete route does not visibly provide an equivalent explicit protection check for active deals, orders, shipments, trade documents or other durable commercial records before removing the customer. Treat this as a source risk, not a behavior to copy.
- Deal deletion checks linked trade documents and removes some dependent history/todos. Verify the complete guard and all order/shipment references before defining parity; the target must not cascade-delete executed commercial records.

Target rule: use foreign keys/restrict semantics for durable commercial references, explicit archive/retention for customer/deal records, and a preview of all dependencies before any privileged purge. Todos must be linked by IDs, never inferred by company-name text.

## 7. NocoBase 3 target collections and services

### Collections (provisional)

| Collection | Important fields / constraints |
| --- | --- |
| `crm_leads` | team/owner, status/stage, source lineage, deleted metadata, converted customer/deal refs, version |
| `crm_lead_conversions` | unique lead, idempotency key/hash, chosen mode, resulting customer/deal, actor, timestamps |
| `crm_customers` | team/owner, lifecycle status, pool status, previous owner, ownership version, billing/contact defaults |
| `crm_customer_ownership_events` | customer/team, from/to owner, action, reason, actor, occurredAt |
| `crm_customer_transfers` | explicit from/to transfer command, version, reason and approval if policy requires |
| `crm_deals` | customer, team/owner, stage, line items, amount/currency, closure evidence, version, archive marker |
| `crm_deal_events` | immutable from/to stage, event type, reason/evidence, actor and time |
| `trade_orders` | unique order number, deal/customer, split sequence, source, status, version, terms and immutable handoff source |
| `trade_order_items` | order, line number, product/spec, quantity, unit price, amount, shipped quantity derived from shipment facts |
| `trade_order_events` | immutable status/creation/note history |
| `order_handoff_jobs` | unique source deal + handoff type, payload hash, status, attempts, lease/fencing, last error, completed order |

### Domain services / commands

- `LeadConversionService.convert`
- `CustomerOwnershipService.claim`, `.release`, `.transfer`
- `CustomerLifecycleService.markWon`, `.reopen` (explicitly authorized and audited)
- `DealLifecycleService.create`, `.edit`, `.advanceStage`, `.markWon`, `.markLost`, `.archive`, `.restore`, `.duplicate`
- `OrderHandoffService.enqueueForWonDeal`, `.process`, `.reconcile`, `.backfill`
- `OrderService.createManual`, `.edit`, `.changeStatus`

NocoBase collection ACL and UI actions are not sufficient by themselves. Every command must re-check team, owner, customer write scope, expected version and linked-record invariants server-side.

## 8. Transaction and event map

| Command | Atomic write set |
| --- | --- |
| Lead conversion | lead + customer or customer link + optional deal + conversion record + lead/deal events |
| Customer release | customer version/owner/pool fields + ownership event + customer todos cancellation |
| Customer claim | customer version/owner/pool fields + ownership event |
| Customer transfer | customer owner/version + transfer event; optional approval record |
| Deal stage advance | deal stage/version + deal event |
| Deal won | deal + customer lifecycle + deal event + outcome feedback + handoff outbox |
| Deal lost | deal closure fields + lost event + outcome feedback |
| Handoff worker | order + order items + order event + deal order pointer + outbox completion |
| Manual order create | validated customer/deal + order + items + order event + split sequence allocation |
| Order status | order status/timestamps/version + order event + document/override evidence |

External side effects are not part of these DB transactions. Use outbox workers and reconciliation. All outbound email, website publishing and other external communications remain human-approval gated.

## 9. Acceptance tests required before declaring parity

### Lead conversion
- Create customer and link existing customer modes.
- Optional deal creation with multi-field defaults and source lineage.
- Prospect-origin lead rejected by generic conversion.
- Duplicate conversion replay and conflicting request behavior.
- Concurrent conversion attempts yield one customer/deal linkage and one conversion record.
- Deleted, inaccessible or already-converted lead cannot be converted incorrectly.

### Customer pool
- Release with/without reason and permissions; reject active deal.
- Claim public customer within team; reject cross-team and already-claimed customer.
- Concurrent claim by two users yields one winner.
- Stale expected ownership version returns conflict.
- Release cancels only unfinished todos linked by customer ID and writes event in same transaction.
- Transfer does not rewrite lead/prospect/deal ownership unexpectedly.

### Deal lifecycle
- Adjacent stage progression, blocked skip, authorized skip with reason.
- Quote+ stages require expected close date; won requires confirmation evidence.
- Won cannot become lost; lost requires category/reason; archived deal cannot edit/advance.
- Customer lifecycle won update is distinct from order status; restore archive preserves stage.
- Deal event is committed atomically with stage transition.

### Order handoff
- Won creates exactly one primary auto order under duplicate requests and concurrent workers.
- Worker crash before commit, after commit but before acknowledgement, and unknown commit outcome are safely reconciled.
- Handoff failure leaves won deal intact and exposes actionable reconciliation.
- Backfill dry-run has no side effects; actual backfill is permission-gated/idempotent.
- Manual deal-linked order validates customer/deal/team consistency and split sequence.
- Order items and copied terms remain stable after later deal/customer edits.
- Order status checks, shipment-derived fulfillment and document constraints remain intact.

### Referential integrity
- Customer deletion with deals/orders/shipments/documents is blocked or handled by explicit privileged retention workflow.
- Deal deletion with order/trade document references is blocked.
- No fuzzy company-name todo deletion.
- Every event and conversion remains attributable to actor and source record.

## 10. Implementation status and blockers

- Source audit for the listed paths completed at the pinned GoodJob revision.
- This pass creates migration requirements and acceptance tests; it does not create runtime NocoBase collections, routes or UI.
- The current GitHub connector can commit source/document files but cannot run the NocoBase workspace, official generators, pnpm checks or end-to-end tests. The target application scaffold must still be generated in a runnable checkout using the repository's official NocoBase 3 generators.
- No source or target build/test result is claimed by this document.
