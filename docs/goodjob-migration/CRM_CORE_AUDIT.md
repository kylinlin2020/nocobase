# CRM Core Behavior Audit — GoodJob Source

Source revision: `huangguojia/GoodJob@master`. This audit covers selected CRM core services and regression tests. It is a behavior audit of the listed flows, not a claim that every CRM route is fully traced.

## 1. Customer records and ownership

### Observed behavior

- Customer records carry company name, country, one primary contact, phone/email/WhatsApp/WeChat, website, billing identity/address, document contact, default trade terms, owner/team, lifecycle, grade/health, reminders and customer-pool ownership state.
- Customer pool supports owned/public states with explicit claim/release operations and ownership event history.
- Ownership mutation includes expected version and authorization context; the mutation result includes related todo cancellation IDs.
- The target should use NocoBase Users/Authorization for identity and access, but preserve GoodJob's business-level customer-pool state machine and ownership event history.

### Regression evidence

- `backend/src/customer-contact-visibility-test.ts`: owner, admin and authorized same-team colleague all receive the same WhatsApp number when they can view the customer; read operations must not silently blank persisted contact data.
- `backend/src/customer-activity-edit-test.ts`: real HTTP tests cover authentication and reversible edit behavior for customer activities.
- Customer pool behavior is also represented in `frontend/tests/customer-pool-whatsapp.spec.ts` and the customer pool domain service.

### NocoBase acceptance

- Customer list/detail, search/filter, owner/team scopes and public-pool views.
- Claim/release/reassign guarded by permissions and expected version.
- Ownership event timeline and reason.
- Contact data remains consistent across permitted viewers; unauthorized viewers receive no data.
- Reading/editing unrelated customer fields never clears contact channels.

## 2. Customer intake and intelligence

### Observed behavior

- Customer intake accepts business-card, contract, inquiry-email, spreadsheet and other supported source files for extraction.
- Extraction runs through the local Runner/CLI, with strict read-only file access and a field allowlist.
- The result is normalized and bounded; invalid/unknown fields and invalid WhatsApp values are rejected.
- A successful parse with zero usable fields is distinguished from malformed JSON, truncated output, no output or failed execution.
- Intake pre-fills a draft only. The user reviews and explicitly saves the customer.
- Customer intelligence suggestions are created as pending proposals and do not mutate the canonical customer. Accept/reject is a separate review action; generation is idempotent for the same source evidence.

### Regression evidence

- `backend/src/customer-intake-parse-test.ts`: normal parse, empty valid result, unparsable prose, truncated output, no output, failed run, full-width punctuation/newline tolerance, field allowlist, length and WhatsApp normalization.
- `backend/src/customer-intelligence-test.ts`: generating a suggestion leaves customer unchanged, replay does not create duplicates, accepted fields are explicitly selected and rejected suggestions remain non-mutating.

### NocoBase acceptance

- Upload → extraction job → editable draft → user confirmation; never auto-create on OCR/AI success.
- Preserve warnings and failure classification to help the user correct the source.
- Store extraction provenance, model/runner version, source file hash and confidence.
- Suggestions are pending records; selected fields and reviewer identity/time are recorded.
- Duplicate submissions with same idempotency key return the existing suggestion.

## 3. Leads and assignment

### Observed behavior

- Leads preserve original inquiry content separately from internal remarks, source type/channel/campaign/external ID/URL, owner/team, lifecycle state, activity and conversion links.
- Lead assignment is permission-aware: managers/admins can assign within their team; cross-team assignment is denied.
- Sales users need the appropriate `lead.assign` permission scope and may only reassign leads they own or previously assigned, subject to the configured scope.
- Assignment history is reflected in lead activity/assignment metadata.

### Regression evidence

- `backend/src/lead-assignment-test.ts`: legacy role compatibility, IAM permission scopes, team boundary, recipient eligibility and reassignment rules.
- `backend/src/prospect-lead-conversion-test.ts` and MySQL variants: lead conversion behavior.
- `backend/src/prospect-identity-bootstrap-http-test.ts`: identity bootstrap HTTP boundary.

### NocoBase acceptance

- Lead assignment APIs enforce the same server-side scope; UI filters are not an authorization boundary.
- Preserve source attribution and original inquiry.
- Conversion preview, conversion and identity linking are explicit operations with idempotency.
- Assignment and conversion produce audit/activity events.

## 4. Deals and sales pipeline

### Observed behavior

- Deal stages are `询盘`, `已联系`, `已报价`, `样品`, `谈判`, `成交`, `丢单`.
- Deals support multiple line items; amount is calculated from item quantity × unit price when items are supplied.
- Currency is an ISO 4217-like three-letter code.
- Stage changes produce events and include reasons for lost outcomes; archive/restore and duplicate are explicit operations.
- Deal operations verify customer write scope.
- Winning a deal can create an order; order creation failure must not roll back the won state, and the order creation operation is idempotent.

### Regression/source evidence

- `backend/src/routes/deals.ts`: schema and route behavior for line items, amount calculation, stage event type, customer write check, recommendation dismissal/linking.
- `backend/src/order-service.ts`: order lifecycle, order number, amount derivation and won-deal handoff.
- `backend/src/order-service-test.ts`: order domain tests (file exists; individual assertions require a full test audit).
- `backend/src/prospect-outcome-feedback-test.ts`: acquisition outcome feedback.

### NocoBase acceptance

- Kanban/list/detail with explicit guarded stage transitions.
- Event timeline with actor, prior/next stage, reason and timestamp.
- Multi-item deal line editor and server-side amount calculation.
- Won-deal handoff creates at most one initial order for the deal; failure is visible/recoverable.
- Lost/archived deals cannot be modified through generic CRUD if their state forbids it.

## 5. Orders and fulfillment

### Observed behavior

- Order is a customer-side fulfillment view after deal closure; it does not implement inventory, production costing, tax or invoicing.
- Order has separate system-generated `orderNo` and user-entered `companyOrderNo`; customer name is snapshotted at signing.
- Order items carry their own order ID and line number.
- Amount is derived from line items; no external overwrite of the contract amount.
- Status transitions are guarded and generally forward-only; backward transitions require permission and a reason.
- Shipment and trade-document records can reference an order; legacy order file links are reconciled with the file center.

### Regression/source evidence

- `backend/src/order-service.ts` defines the allowed status transition graph and amount calculation.
- Runtime MySQL schema in `backend/src/mysql-store.ts` creates `orders`, `order_items`, `order_events` and `order_files`; they are absent from the static `schema.mysql.sql` table list and would be missed by a static-schema-only audit.

### NocoBase acceptance

- Order lifecycle state machine with guarded transitions, status timeline and reason.
- Unique order number generation and separate company order number.
- Item amount and order amount consistency.
- Idempotent deal handoff and split-order support.
- File-center migration preserves legacy-to-new file mapping without duplicate display.

## 6. Core implementation priority

| Feature | Priority | Source behavior audit | NocoBase code |
| --- | --- | --- | --- |
| Customers and customer scopes | P0 | Partial audit complete | Not started |
| Customer pool ownership | P0 | Partial audit complete | Not started |
| Customer activity timeline/edit | P0 | Partial audit complete | Not started |
| Customer intake/AI extraction | P1 | Partial audit complete | Not started |
| Customer intelligence review | P1 | Partial audit complete | Not started |
| Leads and assignment | P0 | Partial audit complete | Not started |
| Deal pipeline and line items | P0 | Partial audit complete | Not started |
| Won-deal order handoff | P1 | Partial audit complete | Not started |
| Order fulfillment lifecycle | P1 | Partial audit complete | Not started |

P0/P1 are sequencing labels only; none of these capabilities are removed from the full migration scope.

## 7. Remaining core audit work

- [ ] Trace every customer and lead route's validation, permission predicate and side effects.
- [ ] Audit customer pool MySQL persistence and concurrent claim/release behavior.
- [ ] Audit customer activity create/edit/delete rules, including automatic WhatsApp-synced activity provenance.
- [ ] Audit all lead source ingress/webhook signature and dedupe behavior.
- [ ] Trace every deal stage transition, lost reason, won reason and recommendation lifecycle.
- [ ] Trace order/shipment/file/document cross-links and backfill routines.
- [ ] Map each behavior to a destination NocoBase API, collection and automated test.
