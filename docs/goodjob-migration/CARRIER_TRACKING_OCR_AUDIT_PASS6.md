# Carrier Tracking and Shipment OCR Audit — Pass 6

Source revision: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb`.

## Scope

Inspected:
- `backend/src/tracking-provider.ts`
- `backend/src/shipment-ocr.ts`
- `backend/src/routes/tools.ts` (shipment and OCR route registration/handlers)
- Prior shipment/order contracts in `SHIPMENT_API_AUDIT_PASS5.md`.

## Carrier provider behavior

### Provider selection

- `getTrackingProvider()` selects the deterministic mock only when `TRACKING_PROVIDER=mock` or `NODE_ENV=test`.
- Otherwise it selects the 17TRACK adapter. The real adapter is considered supported when `TRACKING_17TRACK_TOKEN` is non-empty.
- The 17TRACK request uses POST to `/track/v2.1/register` and `/gettrackinfo`, with a 20-second abort timeout and token in the `17token` header.
- Registration errors are ignored only when the message looks like duplicate/already registered; other errors stop the query.
- Accepted/rejected results are parsed; events are normalized, deduplicated by time/location/description and sorted ascending.
- The mock provider is time-driven and deterministic in status storyline, but it generates fresh UUIDs for event IDs on each query. It must never be used as a production source of carrier facts.

### Status normalization and update

- Raw status strings map to delivered, exception, in_transit or shipped using keyword matching.
- `buildTrackingUpdate` replaces the shipment's entire tracking event array with the provider snapshot, sets statusSource=carrier, lastSyncedAt and clears/sets syncError.
- Existing estimatedArrival is retained when the provider returns no estimate.
- Delivered is terminal in the route: it is not queried again. Provider status may otherwise replace the locally stored status.

## Tracking findings and target requirements

1. **Provider selection/configuration visibility.** Production uses 17TRACK whenever not explicitly in mock/test mode. A missing token results in an explicit error, not automatic mock fallback. The NocoBase provider registry must expose configured/healthy state and fail closed; never silently show synthetic tracking as real carrier data.
2. **Courier is not passed to 17TRACK.** The request payload contains only the tracking number, despite the shared query contract carrying courier. Persist carrier identity and provider detection/registration response; avoid assuming the external provider matched the user-selected courier.
3. **Status mapping is heuristic.** Keyword matching can misclassify unknown/localized statuses. Preserve raw provider status and raw payload (with secrets/PII redacted), normalized status, mapping version and review/override provenance. Unknown status should map to an explicit unknown/needs-review state rather than confidently to shipped.
4. **Event IDs are regenerated on every query.** UUIDs are not stable; event replacement can create noisy history and make audit comparisons difficult. Use provider event IDs when available, otherwise deterministic hash of provider + tracking number + event timestamp + location + description. Upsert events; preserve first-seen and last-seen timestamps.
5. **Full event-array replacement can erase history.** Provider snapshots may omit older events or return partial data. Merge/upsert provider events, retain prior events, and distinguish provider snapshot completeness from incremental update.
6. **Delivered terminal rule is one-way.** It prevents provider corrections after delivery, even if carrier later corrects a false delivery. Define an audited correction/reopen command with evidence and elevated permission; do not let routine sync downgrade delivery.
7. **Tracking sync race.** Capture shipment version and tracking-code hash before external request; after response, apply only if both still match. Carrier calls stay outside DB transactions; writeback is a short transaction with a sync-run record.
8. **External request resilience.** Keep timeout, add bounded retry with jitter for transient errors, provider rate limiting, circuit breaker, request correlation and sanitized error messages. Do not retry invalid credentials or permanent rejected tracking numbers.
9. **Privacy and retention.** Tracking event locations and descriptions may contain personal data. Apply team scope, retention, export/redaction policy and private access; never expose raw provider payload publicly.
10. **Provider contract tests.** Cover duplicate registration, accepted/rejected responses, malformed JSON, HTTP/API errors, partial event arrays, duplicate events, localized statuses, unknown statuses, timezone parsing and delivered corrections.

## Shipment OCR behavior

- OCR accepts an image data URL/base64 and configured AI model; supports Anthropic, Gemini and OpenAI-compatible multimodal request formats.
- The configured endpoint is wrapped by `createAiHttpClient`; timeout is 120 seconds.
- The prompt asks for a JSON object containing only `trackingCode`; parser accepts JSON keys trackingCode/tracking_code/code/waybill, then falls back to a regex requiring at least six characters and at least one digit while excluding known noise tokens.
- The route uses the existing private OCR image storage path and requires an authenticated user-owned shipment/OCR workflow. The recognizer returns a string only; it does not create or update a shipment itself.

### OCR risks and migration requirements

1. **Recognition is a proposal, not verified truth.** Keep recognized number in a pending result; require user confirmation before writing shipment.trackingCode or triggering a carrier lookup.
2. **No confidence/provenance in the return contract.** Store model/provider, model version, prompt version, source file ID/hash, extracted candidate, confidence if available, reviewer, confirmedAt and correction history.
3. **Regex fallback can select the wrong long token.** Present candidate and source image to user; do not auto-commit the longest token. Add carrier-specific checksum/format hints only as advisory validation.
4. **Image input security.** Reuse the existing strict MIME/byte signature and size validation from the OCR upload route; store in NocoBase private file service, enforce owner/team access, scan/retention controls.
5. **AI endpoint security.** Preserve SSRF-safe AI HTTP client and allowed base URL validation; never accept arbitrary model endpoint or API key from an untrusted request.
6. **Timeout and cost controls.** Enforce per-user/team quotas, request-size limits, cancellation, job state and bounded concurrency. Avoid holding a long HTTP request open for 120 seconds.
7. **No shipment write coupling.** OCR output must not change shipment status, shipped quantity or order state until a human confirms the tracking code and shipment association.

## NocoBase 3 target components

- Provider interface: `TrackingProvider` with capability/config health, register/query, normalized snapshot and typed errors.
- Collections: `carrier_connections`, `carrier_sync_runs`, `trade_shipment_events`, `shipment_ocr_jobs`; provider raw payload stored encrypted or redacted with explicit retention.
- Commands: `requestTrackingSync`, `applyTrackingSnapshot`, `correctDeliveredStatus`, `createShipmentOcrJob`, `confirmShipmentOcrCandidate`.
- Background execution for OCR and batch tracking sync; idempotency key per shipment + tracking-code hash + provider + sync window.
- Use NocoBase private file service; permissions for shipment read/update, tracking sync, OCR submit/review and delivered correction.
- External carrier lookup is read-only; no shipment status or order mutation until a validated snapshot is transactionally applied.

## Acceptance tests

- Missing provider token reports unconfigured and never falls back to mock.
- Mock provider is unavailable in production configuration.
- Provider timeout, invalid JSON, API error and rejected tracking number produce typed visible failures.
- Duplicate event snapshots do not create duplicate event rows; partial snapshots do not erase older history.
- Unknown/localized statuses are preserved and flagged for review.
- Sync response cannot overwrite a shipment edited after the request began.
- Delivered cannot be downgraded by routine sync; correction requires elevated audited command.
- OCR result is a proposal; no tracking number write or carrier query occurs before user confirmation.
- Invalid MIME, mismatched file signature, oversized image and unauthorized file access are rejected.
- AI endpoint SSRF restrictions, quota, timeout and cancellation are tested.
- OCR source image and extracted value retain provenance and reviewer audit.

## Test inventory note

Repository code search did not locate dedicated test files matching the provider normalization or shipment OCR functions in the queried source snapshot. This is not proof that no indirect route/integration tests exist. The migration test plan must add explicit provider contract, OCR parser and shipment route tests; actual test execution remains pending a runnable source checkout.
