# Trade Workflow Audit — Pass 4: Orders, Shipment Fulfillment, Quote History and Trade Documents

Source baseline: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb`.

This pass inspects the registered order/trade-document routes, pure order rules, core type contracts and MySQL DDL. It records source behavior and migration requirements; it does not claim that the target implementation or tests exist.

## 1. Order aggregate and lifecycle

Sources:
- `backend/src/routes/orders.ts`
- `backend/src/order-service.ts`
- `backend/src/types.ts`
- `backend/src/mysql-store.ts`

### Aggregate boundary

GoodJob explicitly treats the order as the post-deal customer fulfillment record. It stores commercial terms, status, timeline and files, and receives shipment/document writeback. It is not the accounting/ERP ledger: tax, FX, inventory, production cost and customer follow-up activity are outside this aggregate.

Important fields:
- System number `orderNo` (GJ-SO-YYMM-NNNN) is distinct from company/customer-facing `companyOrderNo`.
- `dealId + splitSeq` supports split orders; `(deal_id, split_seq)` is unique in MySQL.
- Manual orders must persist `deal_id = NULL`, not empty string, because the unique key treats empty strings as equal.
- `customerName` is a snapshot so historical orders retain the signing name after a customer rename.
- Amount is derived from order lines, not accepted as an independently editable total.
- `shippedQty` is derived from shipment facts, not a manually maintained progress field.
- ERP order number and sync status are separate from the CRM system number.

### Create and update

- Create validates a visible customer and, if supplied, a visible deal; a deal's customer must be used consistently.
- Order lines are normalized with line number, quantity, unit price and rounded amount. The order total is the sum of lines.
- A created event is recorded and the linked deal's `orderId` is set.
- Update supports commercial terms, identifiers, notes and line changes. It uses optional `expectedUpdatedAt` for stale-write detection.
- Once status is shipped/delivered/completed/cancelled, substantive fields (currency, terms, ports, production requirement, expected ship date and lines) are locked; identifiers and notes remain editable.
- If any shipment exists, order line quantity changes are rejected.
- Updating the order writes an order timeline event and persists the store.

### Status command

- Status transitions are a dedicated command with optional `expectedStatus`, not generic PATCH.
- Forward movement is adjacent-only. Backward movement requires a reason and `order.status.override`.
- Manual transition to `shipped` is prohibited: shipment facts own this transition.
- Confirm requires Incoterm, payment term, non-empty lines and positive total.
- Production status requires `productionRequired`.
- Cancel requires a reason; cancelling after shipped/delivered needs override permission and second confirmation.
- Delivered/completed checks required documents; a waiver is a separately explicit decision and can require elevated permission.
- Status changes clear timestamps for later stages when moving backward and append an event.
- `expectedStatus` and update's `expectedUpdatedAt` are separate concurrency contracts; preserve both.

### Auto-order from won deal

- Won-deal order creation is idempotent in memory on `dealId + splitSeq=1`.
- If order creation fails, deal closure is not rolled back (documented in previous CRM audit). Destination must provide durable retry/reconciliation.
- The MySQL unique key provides a useful final guard but a proper transaction/upsert and duplicate-race handling are still required.

## 2. Shipment facts and fulfillment writeback — critical scope gap

Sources:
- `backend/src/types.ts` (`Shipment`, `ShipmentItem`)
- `backend/src/order-service.ts` (`recalcShippedQty`, `syncOrderFulfillment`, `orderShipments`)
- `backend/src/mysql-store.ts` (`shipments` table)
- registered route modules in `backend/src/server.ts`

### Shipment model

Shipment status is `draft | shipped | in_transit | delivered | exception`. It stores shipment number, deal/order links, customer and destination snapshots, courier/tracking information, status source, last sync/error, tracking events, shipped/ETA dates, note, item JSON, owner and team. A shipment can have no `orderId` for historical deal-only records.

Each shipment line stores `orderItemId` where possible, product/model, HS code, quantity/unit, net/gross weight, dimensions, volume and note.

### Derived shipped quantity

- Only non-draft shipments contribute to fulfillment.
- Recalculation is replacement-based (sum current shipment facts), not additive delta; this makes repeated recalculation safe and allows deletion/correction to reduce shipped quantity.
- Line matching prefers exact `orderItemId`; fallback uses normalized product name and, when supplied, model/spec. Unmatched lines are skipped rather than guessed.
- Total progress is capped at 100% for display, while stored shipped quantities may exceed ordered quantity; target should explicitly decide whether over-shipment is permitted and preserve the raw evidence.

### Automatic order status sync

- If shipment facts cover all order lines and at least one non-draft shipment exists, confirmed/in-production/ready-to-ship can move to shipped.
- Partial shipment can move confirmed/in-production to ready-to-ship.
- If shipped quantity later falls below ordered quantity while order is shipped, status returns to ready-to-ship.
- If all non-draft shipments disappear while ready-to-ship, status returns to in-production or confirmed depending on `productionRequired`.
- These fact-driven transitions append order events and maintain shipped timestamp semantics.

### Confirmed implementation gap

The registered route inventory in `backend/src/server.ts` includes `registerOrdersRoutes` and `registerTradeDocumentsRoutes`. The inspected `orders.ts` exposes order CRUD/status/files/recalc/backfill routes, but no shipment create/update/delete or carrier-sync endpoint. The trade-document router also has no shipment CRUD routes. Shipment types, MySQL storage and fulfillment rules exist, and order detail reads `orderShipments`, but a complete externally reachable shipment management API was not found in this registered route surface.

This must be treated as a source capability gap / unexposed workflow, not silently described as a fully implemented shipment module. Before migration implementation, inspect frontend call sites and any background worker/provider adapter that may populate shipments. If no such execution path exists, mark shipment CRUD/tracking as partial or unreachable in the source inventory and define the missing behavior explicitly rather than inventing source semantics.

### Target requirements

- Create `shipments` and `shipment_items` collections (or a JSON payload only if preserving the current opaque payload is an intentional transitional choice); prefer normalized line records for referential integrity and reporting.
- Preserve historical deal-only shipments with nullable order relation.
- Use FK-backed order-line relation; reject cross-order item references.
- Recalculate shipped quantity transactionally from shipment rows; never increment by request delta.
- Use idempotent carrier event ingestion keyed by provider event identity, with event ordering and source precedence rules.
- Do not let a carrier update overwrite manually corrected facts without conflict policy.
- Keep automatic status changes as domain events, not UI-side status patches.
- Provide explicit over-shipment and unmatched-line exception handling.

## 3. Trade documents — lifecycle, revisions, approvals and sending

Sources:
- `backend/src/routes/trade-documents.ts`
- `backend/src/types.ts`
- `backend/src/mysql-store.ts`

### Associations and snapshots

- Documents may link customer, deal and order. The route validates that a document customer matches the linked deal's customer.
- Owner/team are assigned from the authenticated session, not client-supplied ownership.
- Defaults can be sourced from customer/deal and team document settings.
- Document line items retain product identity, product/model, HS code, origin, weight and package count, plus optional customs/branding/inspection metadata.
- Seller, buyer and address fields are snapshots on the document; do not render historical documents from live customer/product data alone.
- Optional letterhead, stamp and signature selections are validated and snapshot into the document to preserve issued appearance.

### Edit and revision

- Only draft/ready/rejected documents can be edited by the normal patch route. Approved/exported documents cannot be overwritten.
- Once created, a document cannot change its linked deal.
- Revisions clone the source document and line items, reset status to draft, clear approval and send history, create fresh audit history, and link `derivedFromDocumentId` / `derivedFromType`.
- Conversion to another allowed document type creates a new draft with lineage to the source document.
- The revision and conversion route code uses timestamp-derived IDs; destination must use collision-resistant IDs and a unique revision/number constraint.

### Approval and send record

- Submit approval accepts draft/ready/rejected and changes to pending_approval.
- Only users with `approval.task.act` can approve/reject; only pending_approval documents can be decided.
- Reject requires a non-empty reason.
- Send records are allowed only after approved/exported and record channel, recipient, message, operator and time. Channels include email, WhatsApp, WeChat and manual.
- This endpoint records the send; it is not itself proof that a remote email/WhatsApp delivery succeeded. Target must distinguish approved-to-send, queued, provider-accepted, delivered, failed and unknown outcomes if real sending is integrated.
- Preserve manual approval as a hard gate for outbound external communication; do not auto-send on document approval or export.

### PDF / Excel export

- Formal PDF export requires approved/exported status.
- Advanced Excel export validates template existence and supported document type; team setting can require approval for formal Excel export.
- Excel preview is a separate non-final path and does not itself mark the document exported.
- Export marks document status exported, records export job and stamps matching quote-history fingerprint with exportedAt.
- The source response for PDF export reports a job record but does not itself return generated PDF bytes in the inspected handler; preserve actual export pipeline behavior only after tracing the frontend/download handler and renderer.
- Export jobs currently use a done state in the route after generation path; target background jobs must represent actual queued/running/succeeded/failed states rather than marking work done before durable artifact storage.

## 4. Quote history and pricing synchronization

Sources:
- `backend/src/routes/trade-documents.ts` (quote fingerprint, diff, sync)
- `backend/src/types.ts` (`QuoteHistoryRecord`)
- `backend/src/mysql-store.ts` (`quote_history`)

- Quote history is generated from PI and QUOTATION documents linked to a deal.
- Fingerprint is SHA-256 over document type, uppercase currency and normalized item identity/product/model/quantity/unit/unitPrice. Non-pricing fields (buyer/seller address, payment terms, Incoterm, bank details, notes and document appearance) do not change this fingerprint.
- Item matching uses productId if present, otherwise normalized product + model. Diffs capture added/removed lines, quantity, unit price, currency and total changes.
- Sync copies document items and currency into deal pricing fields (product summary, quantity, unit price, amount, currency); if deal is not already won, amountType becomes quoted.
- A quote-history record is unique per `(documentId, fingerprint)`, so re-exporting identical pricing does not create a duplicate history snapshot.
- A deal event and document audit are created when pricing changes or a new history snapshot is recorded.
- The latest prior quote is selected by quotedAt. A separate immutable snapshot per document fingerprint preserves price evolution.
- Target must ensure document save, deal pricing sync, quote snapshot and deal event commit atomically. Current route mutates document/deal/history in memory then calls broad store persistence; transaction and concurrent edit behavior are not demonstrated.
- Quote history is not a replacement for document revisions: it captures price composition, while revisions preserve full legal/commercial document state.

## 5. Customs/export data

- The customs export endpoint accepts a customs payload plus deal/customer IDs, checks the deal and same customer relation, validates required export fields, generates XLSX and records an export job.
- Customs export fields cover shipper/consignee/manufacturer, tax numbers, transport/vessel/exit port/date, trade/supervision modes, trade/destination countries, package/weight, contract/payment/currency/Incoterm and item-level HS/origin/quantity/weight/package data.
- The endpoint generates from request payload; it does not visibly persist a canonical `CustomsDocument` record in this handler. The `CustomsDocument` type exists separately, and trade document type CUSTOMS also exists. Audit their usage and frontend flow before choosing one canonical source of truth.
- Target should persist an immutable export snapshot and generated file metadata, not rely only on a transient client payload; validate that customer and deal belong to same team and owner visibility scope.

## 6. NocoBase 3 target model

| Collection / service | Required responsibility |
| --- | --- |
| `orders` | Order header, lifecycle, optimistic version, owner/team ACL |
| `order_items` | Normalized lines, immutable line IDs, amount derivation |
| `order_events` | Append-only timeline and actor/source references |
| `shipments` | Shipment header, nullable order link for legacy records, tracking state |
| `shipment_items` | Shipment lines and exact order-item references |
| `shipment_tracking_events` | Carrier/local tracking event ledger and dedupe keys |
| `trade_documents` | Legal/commercial snapshots, status, approval and lineage |
| `trade_document_items` | Normalized product/customs line data |
| `trade_document_audits` | Append-only field/status audit |
| `trade_document_send_records` | Human-approved send intent and provider delivery state |
| `quote_history` | Immutable pricing snapshots keyed by document fingerprint |
| `customs_export_snapshots` | Frozen customs payload, validation report and output artifact |
| `document_export_jobs` | Durable export job state and artifact references |
| Domain services | Order status command, shipment reconciliation, document approval, quote sync and customs export |

## 7. Required acceptance tests

1. Concurrent order creation for same deal/split sequence is idempotent and cannot create duplicate splitSeq.
2. Manual orders with no deal coexist because dealId is NULL, not empty string.
3. Order total always equals line sum; stale expectedUpdatedAt is rejected.
4. Shipped+ orders reject substantive commercial edits but allow company order number, buyer PO, ERP number and note updates.
5. Manual shipped transition is rejected; shipment facts alone drive shipped status.
6. Confirm, production, cancellation, backward transition and completion document guards match source policy and permission checks.
7. Recalculating shipment facts repeatedly produces the same shippedQty; deleting/cancelling shipment facts reduces it correctly.
8. Exact orderItemId matching takes precedence; cross-order item IDs are rejected; fallback matching is deterministic and unmatched lines are visible exceptions.
9. Partial shipment, full shipment, deleted final shipment and over-shipment have explicit status/progress outcomes.
10. Carrier webhook replay/out-of-order events cannot duplicate or regress tracking state.
11. Approved/exported documents cannot be overwritten; revision resets approval/send records and preserves lineage.
12. Document customer/deal/order associations are same-team and consistent; seller/buyer snapshots remain stable after master-data changes.
13. Approval/rejection permissions and mandatory rejection reason are enforced server-side.
14. External send is impossible without human approval; delivery outcome is distinct from send record creation.
15. Same document pricing fingerprint produces one quote-history record; changed quantity/price/currency produces a new snapshot and accurate diff.
16. Document, deal pricing, quote history and deal event commit atomically under concurrent updates.
17. Customs export validates same customer/deal relationship, stores an immutable payload snapshot and records artifact/job outcome.
18. Failed export leaves document status and quote exportedAt consistent with actual artifact existence.

## 8. Source evidence still required

- Trace frontend shipment management screens/API call sites and any carrier polling/worker adapter; the registered backend route audit did not locate a shipment CRUD endpoint.
- Trace document PDF renderer and actual artifact persistence/download path.
- Trace trade-document import/confirm transaction, OCR review and source-file retention to ensure imported records cannot bypass manual review.
- Audit document template/assets deletion dependencies and whether used letterhead/stamp/signature assets can be removed while documents still reference snapshots.
- Run MySQL integration tests and concurrency tests in a runnable source checkout; this audit has not executed tests.
