# Trade Documents, Quote History and Customs Export Audit — Pass 7

Source repository: `huangguojia/GoodJob`  
Source snapshot: `23b744551c52625e1dbc9e71b782f94de8c199eb`  
Primary source: `backend/src/routes/trade-documents.ts` (blob `a7acc794796e8cb65826de17994de3b3e42ed9ed`, 2,265 lines)  
Supporting sources:
- `backend/src/advanced-document-templates.ts` (blob `ab1872bbbcbfc194bd8d319981db0b6ff39a07ba`)
- `backend/src/customs-export.ts` (blob `8f07488e49f8c97c299cdf88a14daf5c9ad89575`)
- `backend/src/trade-document-excel-workflow-test.ts` (blob `3f85a5c401ef64b0c5a6e936ba7a50cd27dfe7ea`)
- `backend/src/agent-api-contracts.ts` (schema and agent-facing contract declarations)

This is a source audit and migration design, not an implementation or test run in the NocoBase target.

## 1. Capability and endpoint inventory

| Capability | Source endpoint(s) | Observed behavior |
| --- | --- | --- |
| Recent documents | `GET /api/trade-documents` | Owner/team visibility; optional order filter; returns at most 9 by default or 100 for an order |
| Document history | `GET /api/trade-documents/history` | Filters by query, type, status, customer, deal and issue-date range; page size 10–50 |
| Document templates | `GET /api/trade-document-templates` | Lists advanced Excel templates |
| Create/update | `POST /api/trade-documents`, `PATCH /api/trade-documents/:id` | Zod validation; deal/customer consistency; creation defaults; document asset snapshots; quote/deal sync |
| New revision | `POST /api/trade-documents/:id/revision` | Copies source into a new draft, increments revision and resets approval/audit/send state |
| Convert | `POST /api/trade-documents/:id/convert` | Creates a separate draft of another supported document type, retaining source link |
| Approval | `POST /api/trade-documents/:id/submit-approval`, `/approve`, `/reject` | Submitter visibility check; approver requires IAM `approval.task.act`; reject requires a reason |
| Send record | `POST /api/trade-documents/:id/send` | Only approved/exported documents; records channel, recipient, message and operator; does not itself deliver a message |
| PDF formal export | `POST /api/trade-documents/:id/export` | Requires approved/exported; changes status to exported and records an export job; response supplies filename, not PDF bytes |
| XLSX export | `POST /api/trade-documents/:id/export-xlsx` | Template/type validation; approval requirement is team-configurable; returns XLSX bytes and SHA-256 header |
| XLSX preview | `POST /api/trade-documents/:id/preview-xlsx` | Generates workbook then converts to PDF; no status mutation in this handler |
| Customs export | `POST /api/customs-documents/export` | Accepts a customs document payload, validates related deal/customer and required fields, returns XLSX |
| Document assets/defaults | `GET/PUT /api/document-defaults`, `GET /api/document-assets`, asset CRUD routes | Team-scoped seller letterheads, stamps, signatures and defaults |
| Asset upload | `POST /api/document-assets/upload` | Base64 PNG/JPEG, 2 MiB maximum, signature sniffing, writes to uploads directory |
| Quote history | `GET /api/quote-history`, `GET /api/quote-history/:id` | Owner/team scoped filter, paging, summary and product analysis |

The source route module also contains import analysis/recognition and related helper flows; those need a separate import/OCR-focused pass rather than being treated as fully covered by this export audit.

## 2. Document domain contract

Supported types in the source contract are `PI`, `CI`, `PO`, `CUSTOMS`, `PL`, `CONTRACT`, `QUOTATION`, `COO`, `SHIPPING`, and `MARKS`.

The document body includes:
- Business links: customer, deal and order IDs; source-document ID/type for conversions.
- Identity and revision: type, title, number, issue date, revision.
- Buyer/seller identity and contact/address/tax details.
- Currency, Incoterm, payment term, shipping method, loading/discharge ports, validity, bank details and notes.
- Language and template style.
- Up to 80 line items, including product/model/SKU/material/finish/HS code, quantity/unit/price, origin, weight and package count.
- Template-specific JSON data including packages (up to 60), discount/deposit and packaging-plan snapshot.
- Status, approval note, approver/time, audit entries and send records.
- Seller letterhead/stamp/signature selections and snapshots, plus product-image options.

Migration must preserve the distinction between document commercial data and order accounting. The source comment explicitly states that a document may be prefilled from an order, but document amount does not write back to the order. PI/QUOTATION pricing can, however, synchronize to the related deal and quote-history record. Do not conflate these three aggregates.

## 3. Lifecycle and state transitions

### Create and edit
- Creation verifies that a supplied deal and customer are visible to the caller and that a separately supplied customer matches the deal's customer.
- Customer may be inferred from the deal. Creation defaults are applied before normalization.
- Revision defaults to 1 without a deal, or max revision + 1 for the same deal/type.
- A document creation event is added to the deal timeline. PI and QUOTATION documents synchronize line items, amount and currency to the deal, create quote history and add a deal event.
- PATCH rejects approved/exported documents with 409 and prevents changing the linked deal. It preserves the existing customer/deal/revision, normalizes the replacement body, audits selected field changes and synchronizes deal pricing.
- PATCH accepts a full document body rather than a narrow patch schema. The target should expose explicit commands/validated partial updates to avoid accidental resets of optional fields and to enforce immutable fields.

### Revision and conversion
- Revision copies the source document into a new draft, creates a new number suffix `-R<n>`, increments revision and resets approval metadata, audits and send records.
- Conversion creates a separate draft with `derivedFromDocumentId` and `derivedFromType`, and retains source items.
- Both source handlers use timestamp-derived IDs for the new document and item rows. The target must use database-generated IDs and unique constraints.
- Revision calculation currently scans documents in memory; concurrent requests can calculate the same revision/number. Use a transaction plus a uniqueness rule for team/document type/number or the chosen business numbering scope.

### Approval and sending
- Submission accepts draft/ready/rejected and changes status to pending_approval.
- Approval/rejection requires IAM `approval.task.act`; only pending_approval can transition. Rejection requires a non-empty reason.
- Send is a send-history recorder only: it requires approved/exported, a non-empty recipient, and stores channel, recipient, message and operator. It does not invoke email/WhatsApp delivery.
- Preserve this distinction. Any actual external send must be a separate action with explicit user approval, frozen recipient/content/attachment snapshot, idempotency key, delivery outcome and reconciliation. A send-history row must never be presented as proof that a message was delivered.

## 4. Quote history and deal synchronization

The source builds quote line snapshots from document items and calculates a SHA-256 fingerprint over document type, uppercased currency and normalized item pricing fields. Item matching uses product ID where present, otherwise normalized product + model. Changes include added/removed items, quantity, unit price, currency and total amount.

For PI/QUOTATION documents with a deal:
- Deal items, product summary, quantity, unit price, amount, currency and quoted amount type may be overwritten from the document.
- A quote-history record is created once per document/fingerprint, with customer/deal/document identity, revision, item snapshot, change summary, operator, owner/team and timestamp.
- A deal event and document audit are written when pricing changes or a new quote record is created.
- If the deal owner differs from the operator, an internal notification is added.

Migration requirements:
1. Persist quote-history as an immutable snapshot with a unique key on document ID + pricing fingerprint (or equivalent).
2. Perform document save, deal pricing synchronization, quote snapshot, deal event and notification-outbox insertion in one transaction/outbox workflow. The source mutates in-memory aggregates and calls global `store.persist()`; this is not a sufficient target transaction contract.
3. Use decimal-safe money arithmetic and explicit currency precision; do not use binary floating point as the authoritative financial representation.
4. Keep the distinction between a quote snapshot and a document revision. A revision may have changed terms without being a new quote snapshot until its pricing fingerprint changes.
5. Define behavior when a document changes type from PI/QUOTATION to another type. Current PATCH accepts a document body with a type field while quote sync only handles PI/QUOTATION; existing deal pricing/history may therefore remain after a type change. Prefer making type immutable after creation or implement an explicit audited conversion command with compensating deal-pricing behavior.
6. Product analysis and country/customer/deal filters must remain team/owner scoped; never expose aggregate detailRecords across unauthorized records.

## 5. Templates, assets and exports

### Advanced Excel templates
- Template metadata includes supported document types, maximum item count, dynamic-item capability, compatibility, warnings and supported assets.
- Export rejects missing templates, unsupported document types, empty item lists and fixed-template item overflow.
- Export removes legacy template branding, sanitizes workbook branding and adds selected seller/product images, stamps and signatures.
- Dynamic packing-list tests verify more than three rows, formulas, print area and repeated headers.
- Preview generates XLSX and converts it to PDF. It returns the SHA-256 of the underlying workbook so preview/export can be compared.
- Preview may return 503 when the Excel-to-PDF conversion runtime is unavailable; this dependency must be explicit in deployment checks.

### Asset and snapshot semantics
- Letterhead, stamp and signature assets are team-scoped. Deleting an asset referenced by a document disables it rather than removing it; otherwise it is deleted.
- Seller letterhead snapshot is refreshed from the current selected letterhead on each save. Stamp/signature snapshots are retained when the same asset remains selected, preserving the historical visual mark.
- Product IDs are checked against team and owner visibility.
- Upload accepts PNG/JPEG only, checks image signature and limits payload to 2 MiB; asset paths are generated server-side.
- Target storage should use NocoBase File collection/private storage, team ACL, MIME/signature verification, file-size limits, malware scanning where available and retention policy. Do not expose private assets as predictable public static paths.
- Decide and document whether the seller-company snapshot is intended to be mutable on save or immutable per document revision. Current source treats letterhead and stamp/signature snapshots differently; preserve intentionally or normalize this behavior explicitly.

### Formal PDF endpoint caveat
The `/export` handler requires approved/exported status, marks the document exported and writes an export-job record, but the shown route returns a filename and job metadata rather than rendering or streaming PDF bytes. The frontend/other rendering path must be traced separately before claiming this endpoint itself produces a PDF file.

### XLSX approval policy
- Team setting `requireDocumentExcelApproval` defaults to false.
- When enabled, XLSX export requires approved/exported status; when disabled, draft export is permitted.
- The Excel workflow test covers both default-disabled direct draft export and enabled-policy blocking. Preview is separate and does not mutate document status.
- Export marks the document exported and updates matching quote-history `exportedAt`.
- NocoBase should implement a named policy setting with a clear distinction between preview permission and formal export permission. Export should record the exact template/version, source document revision, generated file hash, operator and timestamp.

## 6. Customs export is a separate contract

`POST /api/customs-documents/export`:
- Reads `customsDocument` from request body.
- Requires a deal ID, checks deal visibility, then checks that the customer matches the deal's customer and is visible.
- Calls `customsDocumentExportIssues` and returns 422 with missing fields when required values are absent.
- Generates an XLSX workbook, records a completed export job and returns XLSX bytes.

Important differences and risks:
1. This route does not load a persisted TradeDocument by ID. It exports a client-supplied customs-document payload.
2. The route does not invoke `canApproveTradeDocuments` and does not check `requireDocumentExcelApproval`. Thus, unlike formal document PDF and policy-controlled XLSX export, this route has no visible document approval gate in this handler.
3. The route validates deal and customer relationship but does not visibly compare every payload field/item against persisted order/document/product facts. A caller with access to the deal/customer may submit altered declaration data. The target should use a persisted, versioned customs dossier or create a durable export snapshot with provenance and an explicit reviewer/approval policy.
4. This endpoint must be separately permissioned (e.g. customs.export) and must record source document/order IDs, data snapshot hash, schema/version, exporter, reviewer/approval decision and file hash.
5. Add a policy decision before implementation: whether customs export requires approval for all teams or is controlled by a separate team setting/permission. Do not silently inherit the ordinary Excel setting without product-level confirmation.
6. Validate numeric precision, quantities, weights, HS codes, country/port identifiers, tax identifiers and consistency between declaration totals and source documents. Keep missing-field validation but add semantic and cross-record validation.

The exporter writes multiple workbook sheets from precomputed values; the export function itself should be treated as a deterministic renderer over a validated snapshot, not as the source of truth.

## 7. Source test evidence and gaps

The source contains `backend/src/trade-document-excel-workflow-test.ts` (717 lines). Its cases include:
- Approval setting defaults off and salesperson cannot change team settings.
- Draft XLSX export succeeds when approval is disabled; resulting bytes are a valid ZIP/XLSX package and carry a SHA-256 response header.
- Product-image snapshots can render without a product-library ID.
- Template availability and fixed/dynamic item capacity.
- Dynamic packing-list preview/export parity, 12th item retention, formulas, print area and repeated print headers.
- Variable template preview PDF and export workbook checks, including source template immutability.
- Enabling approval blocks draft formal XLSX export.
- Additional template rendering checks later in the test.

The inspected test file demonstrates meaningful Excel workflow coverage, but does not by itself establish full coverage of document authorization, revision collisions, concurrent approvals, quote-history idempotency, customs payload tampering, customs approval, asset ACLs or external send delivery. No tests were executed during this audit.

## 8. NocoBase 3 target design

Recommended app-local domain boundaries:

### Collections
- `trade_documents`: document identity, links, type, number, revision, status, terms, buyer/seller fields, template data, asset references/snapshots, owner/team, timestamps.
- `trade_document_items`: normalized line items; unique document + line ID/order; decimal columns for quantity/price/weight.
- `trade_document_revisions`: immutable revision lineage and source revision.
- `trade_document_audits`: append-only field/state audit.
- `trade_document_approvals`: submission, reviewer, decision, note, timestamp and policy snapshot.
- `trade_document_send_records`: send intent/history distinct from delivery attempts.
- `trade_document_export_runs`: export type, template/version, source revision, file ID/hash, operator, status and timestamps.
- `trade_document_assets` or native Files with domain metadata: team, kind, enabled/default, file ID and placement configuration.
- `quote_history` and `quote_history_items`: immutable price snapshot and normalized item rows; unique document + fingerprint.
- `customs_dossiers`, `customs_dossier_items`, `customs_export_runs`: persisted declaration facts and immutable export snapshots.
- `trade_document_number_counters`: transactional numbering per team/type/period if required.

### Services and commands
- `createTradeDocument`, `updateDraftTradeDocument`, `createDocumentRevision`, `convertTradeDocument`.
- `submitTradeDocumentForApproval`, `approveTradeDocument`, `rejectTradeDocument`.
- `recordDocumentSendIntent`; a separate approved outbound delivery command for actual mail/WhatsApp transmission.
- `previewTradeDocumentWorkbook`, `exportTradeDocumentWorkbook`, `exportTradeDocumentPdf`.
- `createCustomsDossierSnapshot`, `validateCustomsDossier`, `approveCustomsDossier`, `exportCustomsDossier`.
- `syncDealPricingFromQuote` and `recordQuoteHistorySnapshot` in a transaction with outbox notifications.

### Required invariants
- All reads and writes enforce team scope and owner/data scope in service layer, not just page filters.
- Approved/exported document revisions are immutable. Changes create a new revision.
- Approval applies to an exact content hash/revision; any content change invalidates or requires a new approval.
- Revision numbering and document numbering are concurrency-safe.
- Quote history is immutable and idempotent; deal sync is transactional and auditable.
- Export artifacts are immutable and tied to exact source revision/template version.
- Customs export consumes validated persisted snapshots, not arbitrary request-body business facts.
- Preview is not formal export and must not mutate status.
- Sending history is not delivery; external side effects require explicit human approval and delivery reconciliation.
- Never bundle GPL-3.0-only WhatsApp implementation code into the Apache-2.0 GoodJob core migration.

## 9. Acceptance tests to add in the target

1. Cross-team and owner-scope access for list/detail/create/update/revision/convert/approval/export/assets/quote history.
2. Draft update rejects immutable type/deal/customer changes or routes them through explicit commands.
3. Concurrent revision creation cannot duplicate revision or document number.
4. Approval is bound to a stable document content hash; edit after approval is rejected or creates a new revision.
5. Submit/approve/reject transitions enforce state, permission and required rejection note.
6. Quote snapshot unique constraint prevents duplicate history under retry/concurrency.
7. Document + deal price + quote history + event + notification outbox commit atomically.
8. Decimal and currency rounding cases; item add/remove/reorder/model matching and currency changes.
9. Quote history filters and product-analysis aggregates cannot leak unauthorized customer/deal records.
10. Preview and export use identical workbook bytes for the same immutable source/template version; preview does not mutate status.
11. XLSX approval setting default and enabled/disabled behavior, with separate preview permission.
12. Template compatibility, 80-item cap, dynamic packing list, formula totals, print area and image/signature/stamp embedding.
13. Asset upload rejects invalid MIME/signature, oversized payload and cross-team references; deletion preserves historical snapshots.
14. Customs export rejects altered or mismatched source facts, invalid HS/country/quantity/weight values and unauthorized roles.
15. Customs export approval policy is tested independently from ordinary XLSX approval.
16. Export run records exact file hash, source revision, template version and operator; failed generation leaves no false completed job.
17. Send-record endpoint cannot trigger delivery; actual delivery requires a separate approval and idempotent outbox workflow.
18. PDF export contract is tested end-to-end, including actual generated file bytes and renderer availability.

## 10. Migration disposition

| Area | Disposition |
| --- | --- |
| Trade document CRUD and lifecycle | Migrate as domain commands + normalized collections |
| Revision/conversion | Preserve lineage; replace timestamp IDs and in-memory revision scans |
| Approval | Use NocoBase permission integration plus app-owned content-bound approval record |
| Quote history | Immutable snapshot repository with transactional deal sync |
| Excel templates | Port template metadata/renderers and verify asset/license provenance; store template version |
| Preview/PDF | Separate preview from formal export; make renderer dependency explicit |
| Seller assets | NocoBase Files/private ACL + metadata and snapshot rules |
| Send history | Keep as audit record; do not imply delivery |
| Customs export | Separate persisted dossier and approval policy; do not accept arbitrary payload as authoritative |
| Legacy API compatibility | Optional adapter layer only; do not expose source routes as the permanent domain model |

## 11. Execution boundary

This pass used the pinned GoodJob source snapshot and GitHub file contents. It did not modify application code, run the source test, generate NocoBase plugins, run pnpm/build, or run integration tests. The target branch currently remains an audit/design workstream until a runnable checkout and generator/build environment are available.
