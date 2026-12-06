# Shipment API and fulfillment audit — Pass 5

Source: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb`.

## Correction to Pass 4

Pass 4 stated that shipment CRUD routes could not be found in the inspected route surface. That conclusion was incorrect. The complete shipment routes are registered inside `backend/src/routes/tools.ts` under `/api/tools/shipments`, rather than a dedicated `shipments.ts` route module. The route module inventory already listed `tools.ts` (28 declarations). This pass supersedes the earlier route-gap statement: shipment CRUD and tracking endpoints do exist.

## Confirmed HTTP surface

| Method | Path | Behavior |
| --- | --- | --- |
| GET | `/api/tools/shipments` | Lists shipments owned by current user, newest updated first |
| POST | `/api/tools/shipments` | Creates or updates a shipment; optionally links an order; recalculates order fulfillment |
| DELETE | `/api/tools/shipments/:id` | Deletes owned shipment; recalculates linked order fulfillment |
| POST | `/api/tools/shipments/:id/sync` | Queries configured carrier for one shipment |
| POST | `/api/tools/shipments/sync-all` | Sequentially syncs current user's eligible shipments |
| Shipment OCR | tool routes in same module | Tracking-code recognition is imported from `shipment-ocr.ts`; OCR route details require separate endpoint/test mapping |

## Request and domain behavior

- Shipment create/update accepts shipment number, deal/order association, customer/destination, courier, tracking code/image, status, carrier/local status source, last-sync/error metadata, tracking events, shipped/ETA dates, note and up to 100 item rows.
- Status enum: `draft`, `shipped`, `in_transit`, `delivered`, `exception`.
- Shipment item normalization accepts order-item ID, product/model, HS code, quantity/unit, net/gross weight, dimensions, volume and note. Numeric values are coerced with `Number()`; invalid/non-finite values become zero.
- A linked order must be visible to `ordCanLink`; the order must not be pending, cancelled or completed. `ordCanLink` checks same team, platform identity, role and `order.read` scopes; admin/manager roles can link team orders.
- On save, `syncOrderFulfillment` recomputes shipped quantities from all non-draft shipment items. Matching priority is orderItemId, then normalized product + optional model. It replaces derived shipped quantities rather than incrementing them.
- Deleting a shipment also recomputes fulfillment, allowing the order to return from shipped to ready-to-ship.
- Carrier sync uses `getTrackingProvider`, `isSyncable` and `buildTrackingUpdate`. Delivered is treated as terminal for provider sync. A provider error is saved as `syncError` and returned as a non-success sync result; batch sync continues across other shipments.
- Shipment CRUD persists the shipment table through `persistShipments()`, then separately persists the full store after recalculating linked order progress.

## Migration findings and risks

1. **Owner-only shipment list and mutation policy.** GET, update, delete, single sync and batch sync all filter by exact `ownerId`. This differs from order linking, which allows team-level access based on role/scope. NocoBase must make the intended policy explicit: preserve owner-only behavior or deliberately extend team visibility with an approved parity decision. Do not silently broaden access.
2. **Non-atomic shipment/order writes.** Shipment rows are persisted first; derived order quantities/status/events are persisted in a second operation. Both errors are caught and logged rather than propagated. A request can return a successful response despite persistence failure, or leave shipment and order state inconsistent. Destination must commit shipment mutation, derived order item quantities, order status and order event in one database transaction.
3. **Update semantics can retain old order link.** `orderId: body.orderId || existing?.orderId || ""` means an empty string cannot unlink an existing order. The destination API should define explicit omitted / null / empty semantics and require a deliberate unlink command with validation.
4. **Shipment ownership and order authorization are separate.** Updating an existing shipment requires exact ownership, while linking its order uses `ordCanLink`. Destination must validate both shipment ownership and target order write/link permissions, including on reassignment.
5. **No shipment optimistic concurrency token is visible in this route.** Concurrent edits can overwrite each other. Add a version or updatedAt compare-and-swap contract.
6. **Carrier sync race and freshness.** Single and batch sync can race with user edits or another sync; provider responses should be applied only if the tracking code/provider snapshot still matches the version queried. Store provider, queried-at, normalized events and error state separately from user-entered status.
7. **Batch sync is serial and user-scoped.** Preserve bounded provider concurrency, per-shipment failure isolation, cancellation/timeouts, rate limits and a durable sync job for large batches rather than one long HTTP request.
8. **Carrier status is not the same as order fulfillment.** Shipment tracking states include in_transit/delivered/exception, while order shipped quantity is based on shipment status being anything except draft. Preserve this distinction; do not equate carrier delivery with order completion.
9. **Validation gaps.** `items` uses `z.any()` before local coercion; quantities/weights can become zero from invalid input and negative finite values are not rejected in `coerceShipmentItems`. Destination needs strict item schemas, nonnegative bounds, quantity precision/unit rules, order-item membership checks and over-shipment policy.
10. **Shipment number uniqueness and immutable history.** No route-level uniqueness or immutable event history is visible in this handler. Define team-scoped shipment-number uniqueness (if required), carrier status event history, audit actor/time, and soft-delete/restore policy.
11. **Tracking image and uploads.** `trackingImageUrl` is accepted as a string; enforce NocoBase file ownership, allowed MIME/size, private access and malware/content validation instead of trusting arbitrary URLs.
12. **Shipment OCR remains a distinct workflow.** Keep OCR extraction separate from confirmed tracking-code writes; capture confidence, source file, reviewer and audit event.

## NocoBase 3 target design

- Collections: `trade_shipments`, `trade_shipment_items`, `trade_shipment_events`, `carrier_sync_jobs` (or reuse an established job subsystem), with relations to orders, order items, customers/deals and files.
- Service commands: `createShipment`, `updateShipment`, `unlinkShipmentOrder`, `deleteShipment`, `syncShipmentTracking`, `scheduleShipmentSyncBatch`, `applyShipmentOcrResult`.
- A single transaction owns shipment rows, derived shipped quantities, order status changes and order events. Carrier HTTP calls happen outside the DB transaction; apply the result in a second short transaction guarded by shipment version/tracking-code hash.
- Permissions: distinct `shipment.read`, `shipment.create`, `shipment.update`, `shipment.delete`, `shipment.sync`, plus order-link permission. Data scope must be explicit and testable.
- Use NocoBase file service for private tracking images and OCR source images; never expose private files through a public static uploads directory.
- Use scheduled/background jobs for batch sync with bounded concurrency, retries, provider rate limits and idempotency. Manual outbound communications remain separately approval-gated.

## Acceptance tests required

- Owner can list/edit/delete own shipment; another user cannot access it unless an explicit team-scope policy grants access.
- Same-team admin/manager and scoped users can link only permitted orders; cross-team and platform identities are rejected.
- Cannot link pending/cancelled/completed orders.
- Draft shipments do not contribute shipped quantity; changing draft to shipped/in_transit updates derived quantity once.
- Save repeated shipment does not double-count; deleting or editing shipment recomputes quantities exactly.
- Item ID matching takes precedence; fallback matching is normalized and deterministic; unmatched lines are reported rather than silently guessed.
- Over-shipment, negative quantities, invalid units and foreign order-item IDs are rejected or handled by an explicit policy.
- Concurrent shipment edits and concurrent carrier sync cannot overwrite newer data.
- Carrier errors are visible and do not prevent other batch items from syncing.
- A database failure cannot return a false success or leave shipment/order aggregates inconsistent.
- Shipment OCR proposal requires review before tracking data is committed.

## Source files inspected

- `backend/src/routes/tools.ts` — shipment list/create/update/delete/sync/sync-all and OCR utilities.
- `backend/src/order-service.ts` — shipment-derived order fulfillment and state transition rules.
- `backend/src/tracking-provider.ts` — carrier provider contract and status normalization (follow-up source audit).
- `backend/src/shipment-ocr.ts` — tracking OCR (follow-up source audit).
