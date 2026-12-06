# Integration Control Repository Transaction and Concurrency Audit

## Evidence

- Source: `huangguojia/GoodJob`
- Audited ref: `23b744551c52625e1dbc9e71b782f94de8c199eb`
- File: `backend/src/integrations/integration-control-repository.ts`
- Related route and service audits:
  - `INTEGRATION_HTTP_ROUTE_AUDIT.md`
  - `INTEGRATION_SERVICE_AUDIT.md`
- Scope: SQL predicates, transaction boundaries, idempotency, deduplication and concurrency. Worker claim/execution behavior and deployed MySQL indexes/configuration still require independent verification.

## Confirmed guarantees

### OAuth transaction lifecycle

- OAuth transaction creation persists state/nonce hashes and encrypted context; the transaction has a bounded expiry supplied by the service.
- Callback lookup binds the state hash to the connector code through the connection/connector join.
- `markAuthCallbackReceived` is a conditional state transition: only `authorize_url_ready` and unexpired transactions can move to `callback_received`. Concurrent/replayed callback updates lose the compare-and-set and receive a conflict.
- Completion is not consumption. `consumeAuthTransaction` only moves the matching connection's `completed` transaction to `consumed`, and only before expiry. This is another conditional one-time transition.
- API credential replacement locks the connection row and requires matching team plus `authorizing` state before replacing encrypted credentials.

### Webhook deduplication and atomic raw payload storage

- Raw webhook artifact insertion and event insertion occur in one database transaction. If event insertion fails, the artifact insert rolls back too.
- Duplicate-key handling queries by `(connection_id, external_event_id)` and returns the already persisted event as a duplicate.
- Event replay is a conditional update restricted to `dead_letter` and the caller's connection scope; it clears prior processing lease/error fields.
- Customer linking is a conditional update restricted to processed events that are in `needs_match` or `failed` writeback state and are visible through the caller's connection scope.

### Approval creation and consumption

- Approval call creation, encrypted input artifact, call row, approval row, event history and optional business link are inserted in a single transaction.
- Approval consumption locks the approval/call/connection/tool/user context, checks expiry, frozen input hash, tool-policy hash, active connection/tool/user, current user auth version and active grant.
- Approval state changes to `consumed` and call state changes from `awaiting_approval` to `queued` in the same transaction; an audit event is inserted in that transaction.
- Approval rejection and expiry update approval and call state together in transactions.
- Expiry sweeper uses `UTC_TIMESTAMP(3)` for expiry selection and row locking.

### Quota and call creation

- Daily quota reservation uses an atomic `INSERT IGNORE` for the daily counter followed by a conditional increment where `call_count < dailyCallLimit`.
- The increment, circuit-breaker row locks, encrypted input artifact, call row, call event and optional business link are in one transaction. A later insert failure rolls back the quota reservation.
- Read and approval call creation therefore do not permanently consume quota if their database transaction fails.
- Circuit-breaker state is selected `FOR UPDATE`; connection-level open circuits block execution, while tool-level circuits allow a single half-open probe under the row lock.
- Call request ID and idempotency behavior also depend on the service's preflight lookup and database unique constraints; inspect the schema/indexes and service race path before claiming exactly-once request creation.

### Unknown external outcomes

- Stale running calls are recovered transactionally. Risk R3+ calls become `unknown_outcome` rather than being blindly retried; lower-risk calls become failed.
- Reconciliation locks the call row and only permits `unknown_outcome` or `reconciliation_required` states. Successful reconciliation stores an encrypted result artifact and evidence; confirmed non-execution moves to failed.
- This is the correct safety pattern for external writes whose response may have been lost.

## Gaps and risks found

1. **Approval consume partial-commit branch:** after locking the approval context, the method updates the approval to `consumed`, then updates the call to `queued`. If either affected-row count is not one, it returns a `state` outcome from inside the transaction callback. The transaction helper commits on normal return, not on a returned error value. Therefore, if the first update succeeds and the second affects zero rows, the transaction can commit an approval consumed while its call remains `awaiting_approval`. The lock makes this an exceptional race/state anomaly, but the failure branch must throw to force rollback or explicitly restore state. Add a regression test that simulates the second conditional update affecting zero rows.
2. **Webhook/business writeback worker claiming:** `listPendingWebhookWritebacks` and `listPendingBusinessWritebacks` read pending rows without a claim lease or `FOR UPDATE SKIP LOCKED`; completion is conditional only after the external write. If multiple workers can run concurrently, they can select the same pending item and duplicate a downstream CRM write before either marks it complete. Verify actual worker concurrency. If parallel execution is possible, add atomic claim/lease/fencing or downstream idempotency keys.
3. **Webhook dedupe identity:** duplicate detection is by connection plus external event ID, which is appropriate only if the provider guarantees stable unique event IDs within a connection. Verify every connector's event-ID semantics and define a deterministic fallback where a provider lacks IDs.
4. **Webhook duplicate payload mismatch:** the duplicate branch returns the existing event without comparing the existing payload hash to the newly received payload hash. A provider retry with the same event ID but different body is silently treated as a duplicate. Record and alert on same-ID/different-payload collisions; do not overwrite the original event.
5. **Webhook writeback claim/state model:** the event state and business writeback state are separate. Replays clear event processing leases but must not accidentally reapply a completed business writeback. Tests should cover replay after processed/failed/needs_match/completed states.
6. **Timezone consistency:** some predicates use `UTC_TIMESTAMP(3)`, while OAuth callback/consume and most transitions compare ISO strings generated by Node. Confirm database column types and session timezone behavior; standardize comparisons to a UTC database expression or a documented UTC connection/session setting. Add tests under a non-UTC MySQL session.
7. **Reconciliation actor attribution:** repository reconciliation writes `input.actorId` into call event history, while the method's scope enforces row visibility. Verify the service derives actorId from the authenticated session and never trusts a client-supplied actor identifier.
8. **Approval nonce use:** the schema stores a hash of a single-use nonce, but the repository consume method shown here uses row state and frozen input/policy context; it does not compare a nonce argument. Verify nonce validation is performed in the service layer and bound to the approving actor/session. If it is not, remove the misleading unused field or enforce it.
9. **Review and grant concurrency:** tool review uses a read-then-conditional-update compare-and-set, while grant replacement is transactional. Verify grants cannot be replaced concurrently with approval consumption in a way that bypasses or unexpectedly races the approval's grant recheck.
10. **Quota key and limits:** daily quota is keyed by date/team/connection/tool. Verify this matches the intended policy (per tool per connection, not per actor) and that the daily usage table has a unique key on that composite. Test simultaneous calls at the final remaining quota slot.
11. **Reconciliation and side effects:** repository state transitions are transactional, but they cannot make a provider's external operation transactional. Workers must persist an attempt/receipt and reconcile unknown outcomes rather than retrying a potentially completed write.

## NocoBase 3 target requirements

- Implement OAuth state transitions as explicit conditional service transitions backed by unique indexes and atomic updates; never infer one-time use from UI state.
- Store webhook raw artifact and event in one transaction; use a unique key for connection/provider event identity and preserve original payload hash.
- Add collision detection for repeated external event ID with a different payload hash.
- Add a durable event/writeback claim lease with owner, expiry, attempt and fencing generation if workers can run in parallel. Claim with a transaction/conditional update; downstream writes should also carry an idempotency key where supported.
- Approval consumption must be all-or-nothing: lock context, revalidate policy/user/grant, consume approval and queue call in one transaction; any failed compare-and-set must throw and rollback.
- Quota reservation, circuit-breaker check, encrypted artifact, call row and audit event must commit together.
- Store actor attribution from the authenticated execution context, not request-body fields.
- Normalize UTC handling and test with MySQL session timezone changed from UTC.
- Preserve the unknown-outcome/reconciliation state machine for external write operations.

## Required acceptance tests

- OAuth callback replay and concurrent callback: exactly one transition to `callback_received`; expired/wrong-connector state is rejected.
- OAuth completion consumption: exactly one matching transaction can transition from completed to consumed; a different connection cannot consume it.
- Webhook duplicate delivery creates one event and one raw artifact; same event ID with different payload hash is detected and surfaced.
- Parallel webhook workers cannot process the same event concurrently; crash after provider write but before writeback completion reconciles without duplicate downstream write.
- Approval consumption under simultaneous approvals yields one queued call; if the call transition fails after approval update, the entire transaction rolls back.
- Approval is rejected if input hash, tool policy hash, connection status, tool status, user status, auth version or grant changes after request.
- Approval nonce is validated against the correct approver/session if the nonce is part of the protocol.
- Concurrent requests at the daily quota boundary never exceed the configured limit; failed call insertion rolls back the quota increment.
- Open circuit blocks calls; only one half-open probe is admitted; worker failure/success updates circuit state consistently.
- Stale R3+ write calls transition to unknown outcome and are never automatically re-executed.
- Reconciliation requires an authenticated actor and cannot overwrite terminal call state.
- All expiry behavior is correct with MySQL session timezone set to a non-UTC zone.

## Completion status

- [x] Audited OAuth conditional transitions and credential row locking.
- [x] Audited webhook event/artifact transaction, dedupe key behavior and replay/link state guards.
- [x] Audited approval creation/consumption and identified a partial-commit failure branch.
- [x] Audited atomic daily quota reservation, circuit-breaker locking and call transaction.
- [x] Inspect integration schema unique indexes and timestamp column types; key constraints and DATETIME(3) usage are recorded.
- [x] Trace webhook/business writeback workers; current single-instance timer and deterministic internal IDs are documented, with no distributed writeback claim.
- [x] Trace reconciliation actor attribution to authenticated session; clarify approval nonce is stored but not passed as a consumed bearer token.
- [ ] Map all invariants to source tests and implement NocoBase equivalents.


## Schema/index cross-check

Source: `backend/src/integrations/integration-mysql-schema.ts`.

- OAuth transaction state and nonce hashes each have unique indexes; expiry/status and connection/status indexes support cleanup and lookup.
- Webhook event identity has a unique key on `(connection_id, external_event_id)`; event status, retry and processing-lease indexes are present.
- Daily quota uses a primary key on `(usage_date, team_id, connection_id, tool_snapshot_id)`, matching the atomic increment predicate.
- Tool calls have unique keys on request ID and on `(idempotency_key_hash, connection_id, tool_snapshot_id)`.
- Approval nonce hash is unique; approval status, expiry and call indexes are present.
- Business writeback has a status/update index and a unique call ID; webhook writeback uses the event row's writeback status.
- The tables use InnoDB and timestamp columns are `DATETIME(3)`, not timezone-aware SQL timestamp types. Session/Node timezone consistency therefore matters.

This confirms the intended uniqueness constraints for OAuth state/nonce, webhook identity, daily quota, tool-call request/idempotency and approval nonce. It does not by itself prove every migration/upgrade path has successfully applied those indexes in an existing production database; the schema initializer uses conditional column/index helpers and must be exercised against a real upgrade fixture.

## Writeback worker cross-check

Source: `backend/src/integrations/integration-service.ts`.

- A per-service maintenance timer runs a sweep every 60 seconds and immediately once on startup. The sweep calls business writeback and inbound webhook writeback sequentially.
- Both processors read pending rows in batches and process them in a loop. The repository query does not claim a row or acquire a distributed worker lease for the writeback status.
- Business writeback uses deterministic activity/todo IDs derived from the call ID and checks for an existing activity/todo before inserting. This is an application-level idempotency safeguard for the current CRM store.
- Inbound webhook writeback derives a deterministic activity ID from the event ID and checks for an existing activity before persistence. It then records the writeback state as completed or needs_match.
- This reduces duplicate CRM activity/todo creation in the current single-backend deployment model. It is not a distributed claim protocol: if the backend is horizontally scaled or multiple maintenance loops run concurrently, both can read the same pending row. Notifications can also be duplicated, and check-then-insert against a shared JSON/store abstraction is not a substitute for a database unique constraint.
- The schema's `integration_events.processing_lease_id` and `processing_lease_expires_at` fields belong to event processing state; the writeback selection methods inspected here do not use those fields to claim CRM writeback work.

**Operational classification:** current writeback is a single-instance maintenance workflow with deterministic internal record IDs, not a horizontally safe queue consumer. Preserve single-instance deployment until an atomic claim/fencing protocol and shared-store idempotency are implemented and tested. Do not horizontally scale the Integration Control Plane maintenance loop based only on the presence of lease columns.

## Approval nonce clarification

The service generates a random value and stores only its SHA-256 hash in `single_use_nonce_hash`; the inspected approve HTTP contract does not accept a nonce value. The actual one-time approval gate is the locked pending-state compare-and-set plus frozen-input/policy/user/grant revalidation. Therefore the nonce column is not demonstrated as a bearer nonce consumed by the approver. Treat it as an opaque unique audit/security field unless another consumer is found; do not claim it independently enforces approval authorization.


## Source test coverage cross-check

- `backend/src/integrations/integration-approval-service-test.ts` exercises the service contract with a fake repository: secret egress denial, frozen approval preview, cross-team visibility, approval single-use, queue-once behavior, changed-context cancellation and unknown-outcome reconciliation.
- `backend/src/integrations/integration-service-test.ts` exercises integration service flows using an in-memory/fake repository, including daily usage counters and writeback processing.
- These tests are valuable service-level behavior checks but do **not** execute the MySQL repository SQL or prove InnoDB lock/rollback/unique-index behavior. No dedicated MySQL repository integration test was located in the inspected integration test files.
- Consequently, the approval partial-commit branch, duplicate webhook payload collision, quota boundary under concurrent SQL transactions and multi-worker writeback behavior need real MySQL integration tests; fake repositories cannot validate these concurrency properties.
