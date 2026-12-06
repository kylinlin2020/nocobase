# Integration Control Plane and Local Runner Service Audit

## Evidence and scope

- Source repository: `huangguojia/GoodJob`
- Source ref: `23b744551c52625e1dbc9e71b782f94de8c199eb`
- Files inspected:
  - `backend/src/integrations/integration-service.ts`
  - `backend/src/integrations/local-runner-service.ts`
  - Route contracts documented in `INTEGRATION_HTTP_ROUTE_AUDIT.md`
- This is a service-level source audit. Repository SQL/transactions, queue workers, provider adapters and end-to-end tests remain separate verification tasks.

## Integration Control Plane

### Connector registration and review

- Private connector registration is restricted to a company identity with `integration.manage`; platform identities cannot submit company-private connectors.
- A submitted connector is restricted to the actor's own team, validated as a Native MCP manifest, canonicalized and hashed, then persisted with a review record.
- **Important behavior correction:** after creating the review record, `registerPrivateConnector` immediately calls `decideConnectorReview(..., "approved", ...)` and returns the approved connector. The source comment explains this is intentional for the single-machine/personal business deployment model: private connector submission should not wait for a separate platform super-admin. The review record remains for audit.
- This automatic connector activation does **not** approve discovered tools. Each tool still requires a separate review, policy configuration and grant. Preserve this distinction in the target; do not accidentally leave every private connector stuck in pending platform review, and do not interpret connector activation as permission to execute its tools.

### Connection scope and credential handling

- Personal and team connections are supported; team creation requires the actor to hold tenant-wide `integration.connect` scope.
- Platform-scope connections cannot be created through the ordinary company API and must use a platform configuration path.
- Connections are created in a draft → authorizing state. OAuth connections return for authorization; API-token connections validate credentials against manifest-declared fields, encrypt them with tenant/owner/connection/artifact context, then progress through confirmation/discovery.
- Reauthorization is state-gated. API-token connectors require fresh credentials; OAuth connectors use a new authorization transaction.
- OAuth state and nonce are generated from 32 random bytes, hashed for lookup, and the transaction context is encrypted with associated data binding team, owner, connection and artifact type. Transactions expire after 10 minutes. Callback validates state format, transaction expiry, constant-time state equality, connector binding and issuer when one is supplied. The callback stores the authorization code only inside the encrypted transaction context and queues completion; the user must then confirm the authorization before discovery.
- The HTTP route/service pair must preserve this two-step completion; receiving an OAuth callback alone must not activate a connection.

### Tool review and execution policy

- Tool review enforces a stable alias format, risk range R0–R5, minimum risk for known remote tool names, allowlisted fields that actually exist in the input schema, permitted data classifications and required completion evidence for write-capable tools.
- R3+ write tools require at least one completion-evidence type. Known tools have additional mandatory evidence mappings (for example, mail send requires external receipt and delivery acceptance).
- R4+ tools are forced to `approvalPolicy: "always"`. Automation is disabled by default (`automationAllowed: false`).
- Tool approval creates a team grant with daily quota and field allowlist constraints. A connection becomes active only after there are no pending tools and at least one active tool.
- Before creating a call, the service checks the actor's tool grant, applies the reviewed field allowlist, performs data-egress classification, denies secret fields or disallowed classifications, validates the filtered input against the connector JSON schema, and computes a canonical input hash.
- Calls are idempotent by request ID, actor, tool snapshot and input hash. Reusing a request ID with different parameters is rejected as a conflict.
- Input payloads are encrypted into short-lived artifacts with tenant/owner/connection/artifact associated data; the durable call record stores hashes, summaries, field names and evidence metadata rather than plaintext tool input.
- If risk is R4+ or policy is always, the service creates a pending approval with frozen encrypted input, input hash, a uniquely stored nonce-hash field and a 10-minute expiry. The repository enforces single-use through a locked pending-state transition; the nonce hash is not passed as an approver bearer token in the inspected HTTP contract; approvers are notified. The approval action is distinct from tool review and execution permission.
- A pending/unknown external outcome is surfaced for reconciliation; maintenance notifies the owner/managers and explicitly warns not to repeat the operation blindly.

**NocoBase mapping:** implement separate Connector, Connection, ToolSnapshot/ToolPolicy, ToolGrant, ToolCall, ExecutionApproval, WebhookEvent and encrypted Artifact lifecycles. Use app-owned services for state transitions and external side effects. NocoBase collection permissions alone do not replace the per-call tool grant, field egress, schema validation, idempotency and frozen-approval checks.

## Local Runner Service

### Pairing and credentials

- Pairing code is generated from 6 random bytes, normalized to uppercase and stored as SHA-256 hash; default TTL is 30 minutes, configurable from 10 minutes to 7 days.
- Pairing is consumed by the repository during runner registration. The runner must report at least one normalized absolute workspace path.
- Runner token contains a random 32-byte secret; only its SHA-256 hash and a short fingerprint are persisted. Authentication checks runner active status and uses constant-time hash comparison.
- Revocation disables the runner and clears its token hash in the returned representation.
- Runner visibility is team-scoped and owner-scoped unless the request carries tenant-wide scope. Cross-team access returns not-found behavior.

### Workspace and task controls

- Reported workspaces are normalized to unique absolute paths and bounded to 20 entries. A heartbeat may only reduce the runner's workspace list to paths already authorized at pairing; it cannot add new workspace roots.
- Task creation verifies the runner is active, the actor can access its owner/team scope, the selected workspace exactly matches an authorized workspace, and the requested adapter is in the runner's advertised capabilities.
- Task prompt is bounded to 200,000 characters. Task timeout is bounded to 30–86,400 seconds. Default execution mode is `read_only`.
- Task result text is bounded to 200,000 characters and error text to 4,000; lease hashes are removed from public task responses.
- Task listing/detail triggers stale-task recovery. Cancellation uses a repository state transition and emits a task event.

### Lease and task lifecycle

- Claim recovers stale tasks, generates a fresh 32-byte lease token and persists only its hash with a 30-second expiry.
- Heartbeat can renew the lease only when task ID and lease token are present; the lease token is hashed before repository use.
- Event writes require the task to belong to the authenticated runner and the stored lease hash to match. Batch writes are bounded to 50 events.
- Completion delegates to a repository conditional update with runner ID, lease hash and terminal status; a false result becomes a lease/state conflict. The repository implementation still needs inspection to verify expiry and atomic fencing predicates.
- Stale-task recovery, retry limits, claim concurrency and cancellation races depend on repository and worker behavior and are not proven by the service class alone.

### Important route/service mismatch

- Runner service capability normalization and adapter handling recognize `muse`, and runner identity reports `museVersion`.
- The user-facing task-creation HTTP schema currently allows only `codex` and `workbuddy`. As a result, the service's Muse adapter capability is not reachable through this route contract at the audited source ref. The migration should classify Muse as implemented-but-not-exposed/partial until the worker, CLI and intended UI support are verified; do not silently expose it without completing those layers.

### Workspace-write policy gap to verify

- The task service accepts and persists `executionMode`, and the HTTP layer allows `read_only` or `workspace_write`. In the inspected `createTask` service method, the visible authorization checks cover runner visibility, exact workspace membership and adapter capability, but do not show a separate approval/permission check for `workspace_write`.
- This is not enough evidence to conclude that workspace writes are unrestricted: the Runner executor may enforce the mode locally. The CLI executor and task execution implementation must be traced before migration. The target must enforce read-only/write policy at the execution boundary, not merely store an enum or hide a UI option.

## Required regression tests

### Integration Control Plane

- Private connector registration is team-bound and immediately activates only the connector; tool snapshots remain unapproved until separately reviewed.
- A company user cannot create platform connections; team connections require tenant-wide connect scope.
- OAuth transaction state/nonce are unpredictable, stored hashed/encrypted, expire, bind to connector/team/owner/connection, reject replay and require explicit post-callback confirmation.
- Credentials and raw webhook artifacts are encrypted with associated data; cross-connection ciphertext cannot be decrypted in another context.
- Connector manifests reject unsafe endpoints/drivers/schema; tool policies enforce minimum risk and evidence.
- Secret fields and disallowed data classifications are blocked before external egress.
- Field allowlists and JSON schemas are applied before call creation; request ID reuse with changed input is rejected.
- R4+ and always-policy calls cannot execute before a distinct approval; approval is single-use, expires, and executes only the frozen input.
- Daily quotas, queue failures, unknown provider outcomes and reconciliation are durable and idempotent.

### Local Runner

- Pairing codes are hashed, expire, are single-use and cannot cross owner/team boundaries.
- Runner token is stored hashed, cannot be replayed after revocation, and is checked on every agent endpoint.
- Heartbeat cannot broaden authorized workspace roots.
- Task creation cannot target an unapproved workspace or another owner's runner.
- Read-only mode prevents writes at the executor/OS boundary; workspace-write mode requires the intended explicit grant/approval and is confined to approved roots.
- Stale/expired leases cannot heartbeat, append events or complete tasks; simultaneous claims cannot give two active leases.
- Completion/cancel/retry races produce one consistent terminal state.
- Muse task support is either completed across API, CLI, worker and tests or explicitly marked unavailable.

## Completion status

- [x] Audited Integration Control Plane connector registration, connection scopes, OAuth transaction flow, credential encryption, tool review, egress policy, idempotency and approval creation.
- [x] Audited Local Runner pairing code, runner token, workspace scope, task creation, lease and completion service paths.
- [x] Inspect Local Runner repository SQL for pairing consumption, claim locking, stale recovery and lease updates; expired-lease predicates and revoke atomicity are identified as gaps.
- [x] Inspect Integration Control Plane repository SQL for OAuth one-time transitions, webhook dedupe, approval state transitions and quota atomicity (see `INTEGRATION_REPOSITORY_AUDIT.md`).
- [ ] Trace integration and Runner queue workers, provider drivers and actual local execution-mode enforcement.
- [ ] Map service invariants to source tests and NocoBase acceptance tests.


## Local Runner MySQL repository cross-check

Source: `backend/src/integrations/local-runner-repository.ts`.

### Confirmed persistence guarantees

- Pairing consumption runs in a transaction, locks the unconsumed/non-expired pairing row with `SELECT ... FOR UPDATE`, inserts the runner and marks the pairing consumed in the same transaction.
- Runner task claim runs in a transaction, locks the active runner row, prevents a second running/cancelling task for that runner, selects the oldest queued task with `FOR UPDATE SKIP LOCKED`, and conditionally changes it from queued to running while writing the lease hash/expiry.
- Stale recovery clears lease fields and requeues once (attempt count below 2); after the retry threshold it marks the task failed.
- Heartbeat and completion updates are conditional on task ID, runner ID, lease hash and active task status.
- Repository SQL deliberately uses `UTC_TIMESTAMP(3)` for comparisons because timestamps are written from a UTC Node process while the production MySQL session timezone may be CST. This is a critical operational invariant for pairing expiry, online status and task leases.

### Newly identified correctness/security gaps

1. **Expired lease is not part of heartbeat predicate:** `heartbeatTask` checks task ID, runner ID, lease hash and status, but does not require the existing `lease_expires_at` to still be in the future. If the lease has expired but stale recovery has not yet run, a delayed heartbeat carrying the old token can extend it. The target should require `lease_expires_at > UTC_TIMESTAMP(3)` in the conditional update.
2. **Expired lease is not part of completion predicate:** `completeTask` likewise checks task ID, runner ID, lease hash and status but not lease expiry. A late completion can win a race against stale recovery. Require an unexpired lease and use a fencing/version token so only the current attempt can complete.
3. **Runner revocation is not transactional with task cancellation:** `revokeRunner` first revokes the runner, then separately cancels queued/running/cancelling tasks. A process/database failure between the two updates can leave tasks apparently active even though the runner token is revoked. Target implementation should use one transaction and an explicit terminal/revoked event.
4. **Workspace-write enforcement is not visible in the persistence layer:** task rows store `execution_mode`; repository claim returns the task. This is expected for persistence, but the actual local executor must enforce read-only vs workspace-write at OS/sandbox boundary. Do not treat DB state as enforcement.
5. **Time correctness is non-negotiable:** retain UTC-based expiry comparisons in the target regardless of database server/session timezone. Add tests with a non-UTC database session.

### Target acceptance additions

- An expired lease token cannot heartbeat or complete even if stale recovery has not yet run.
- A delayed heartbeat racing with recovery and a new claim cannot resurrect or overwrite the new attempt.
- A completion racing with recovery is accepted only for the current unexpired lease/fencing generation.
- Revocation and cancellation are atomic; after a successful revoke no queued/running/cancelling task remains executable.
- Pairing, task lease and online status tests pass with the database session timezone deliberately set away from UTC.

Repository inspection has therefore partially completed the earlier TODO: Runner claim and pairing transaction behavior is now source-audited; Integration Control Plane transaction predicates remain open.
