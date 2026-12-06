# Integration HTTP Route Audit

## Scope and evidence

- Source: `huangguojia/GoodJob`
- Audited ref: `23b744551c52625e1dbc9e71b782f94de8c199eb`
- File: `backend/src/integrations/integration-http-routes.ts`
- This document audits the HTTP boundary only. Service implementations, worker execution, provider SDK behavior and test assertions must be traced separately before claiming full endpoint parity.
- Paths below are relative to this Express router; the mount prefix is intentionally not guessed.

## Router boundary and middleware order

1. OAuth callback is registered before authentication. It is rate-limited (60/min outside tests), validates the connector code, delegates state/code/error handling to the control-plane service, sets no-store/CSP/frame-deny headers, and redirects only to the configured success URL or returns a minimal acknowledgement page.
2. Webhook validation and delivery routes are registered before authentication. They are rate-limited (600/min outside tests). Validation handshake returns the supplied validation token only after the connection endpoint is validated. Delivery forwards parsed body, raw body, signature, nonce, event ID and event type to the control plane.
3. `localRunnerAgentRouter` is mounted before the general `requireAuth` middleware. It therefore owns its own authentication boundary and must be audited independently; it must not accidentally inherit assumptions from the later middleware.
4. Remaining routes require authenticated identity. Platform identities are restricted to connector review operations and require `platform.integration.connector.review`.
5. Company identities receive a permission code selected from method/path:
   - GET/HEAD: `integration.read`, except connector reviews use `integration.manage`.
   - Runner pairing/revocation and connection operations: `integration.connect`.
   - Private connector registration, tool approve/reject and call reconciliation: `integration.manage`.
   - Execution approval decisions: `integration.approval.act`.
   - Other write operations: `integration.execute`.
6. Data scope is resolved through `resolveIamDataScope` when available; otherwise a fallback derives tenant-wide and owner IDs from permission scopes. The result is attached to the request as `iamDataScope`.
7. `localRunnerWebRouter` is mounted after the company/platform permission middleware.

**Migration rule:** preserve this separation explicitly. Do not place public OAuth/webhook callbacks behind end-user login, do not expose Runner agent endpoints merely because they precede `requireAuth`, and do not rely on a single generic NocoBase role check to replace provider-level identity verification.

## Endpoint inventory

| Relative method and path | Permission boundary | Input validation observed | Side effect / behavior |
| --- | --- | --- | --- |
| GET `/oauth/callback/:connectorCode` | Public callback + rate limit | connector code regex; OAuth query values normalized | Completes OAuth callback transaction; may redirect |
| GET `/webhooks/:connectorCode/:connectionPublicId` | Public handshake + rate limit | connector/public ID regex; validation token 1–500 chars | Validates webhook endpoint and echoes challenge token |
| POST `/webhooks/:connectorCode/:connectionPublicId` | Public delivery + rate limit | connector/public ID regex; body/signature metadata passed to service | Accepts webhook asynchronously; validation-token handshake also supported |
| GET `/catalog` | Auth + integration.read | None at route | Lists connector catalog |
| POST `/connectors/private` | Auth + integration.manage | strict body; name/code/version/description/teamId/manifest | Registers private connector for review |
| GET `/connectors/reviews` | Auth + integration.manage; platform IAM review permission | status enum | Lists private connector reviews |
| POST `/connectors/:id/review` | Auth + integration.manage; platform IAM review permission | decision enum, note max 1,000 | Approves/rejects private connector |
| GET `/connections` | Auth + integration.read | teamId string normalization | Lists scoped connections |
| POST `/connections` | Auth + integration.connect | strict connection schema; scope personal/team/platform; credentials max 8 fields and 2,000 chars each | Creates connection |
| GET `/connections/:id` | Auth + integration.read | teamId string normalization | Reads connection |
| POST `/connections/:id/auth/start` | Auth + integration.connect | None at route | Starts OAuth authorization |
| GET `/auth/transactions/:id` | Auth + integration.read | None at route | Reads authorization transaction status |
| POST `/connections/:id/confirm` | Auth + integration.connect | strict transactionId max 64 | Confirms OAuth connection |
| POST `/connections/:id/reauthorize` | Auth + integration.connect | None at route | Starts reauthorization |
| POST `/connections/:id/credentials` | Auth + integration.connect | credentials record; max 8 keys, each value max 2,000 | Replaces API credentials |
| POST `/connections/:id/refresh-tools` | Auth + integration.connect | None at route | Refreshes connector tool catalog |
| POST `/connections/:id/pause` | Auth + integration.connect | None at route | Pauses connection |
| POST `/connections/:id/resume` | Auth + integration.connect | None at route | Resumes connection |
| POST `/connections/:id/disconnect` | Auth + integration.connect | None at route | Disconnects connection |
| GET `/tools` | Auth + integration.read | connectionId/teamId normalized | Lists tools |
| POST `/tools/:id/approve` | Auth + integration.manage | strict review schema; alias, risk 0–5, permission, allowlist, daily limit, data classes, approval policy and completion evidence | Approves tool capability and its risk policy |
| POST `/tools/:id/reject` | Auth + integration.manage | strict note max 500 | Rejects tool |
| POST `/tools/:id/test` | Auth + integration.execute | None at route | Starts tool test |
| GET `/approvals` | Auth + integration.read | status normalized | Lists execution approvals |
| GET `/approvals/:id` | Auth + integration.read | None at route | Reads approval |
| POST `/approvals/:id/approve` | Auth + integration.approval.act | None at route | Approves external execution |
| POST `/approvals/:id/reject` | Auth + integration.approval.act | strict note max 1,000 | Rejects external execution |
| GET `/calls` | Auth + integration.read | teamId normalized | Lists execution calls |
| GET `/usage` | Auth + integration.read | optional YYYY-MM-DD | Reads daily usage |
| GET `/calls/:id` | Auth + integration.read | teamId normalized | Reads execution call |
| GET `/events` | Auth + integration.read | status normalized | Lists webhook events |
| POST `/events/:id/replay` | Auth + integration.execute | None at route | Replays webhook event |
| POST `/events/:id/link-customer` | Auth + integration.execute | strict customerId 1–64 | Links webhook event to customer |
| POST `/calls/:id/reconcile` | Auth + integration.manage | strict outcome succeeded/failed, required note, optional receipt | Manually reconciles uncertain external execution |
| GET `/microsoft/mail/messages` | Auth + integration.read | bounded query/sender/domain/folder/pageSize/offset | Searches Microsoft mail |
| GET `/microsoft/mail/messages/:messageId` | Auth + integration.read | message ID 1–512 | Reads Microsoft message |
| POST `/microsoft/mail/send` | Auth + integration.execute | strict recipient, subject/body, max 5 attachments, conversation and follow-up fields | Sends external email |
| GET `/microsoft/calendar/events` | Auth + integration.read | offset-aware UTC dates, timezone, bounded pagination | Lists Microsoft calendar events |
| POST `/microsoft/calendar/availability` | Auth + integration.execute | up to 20 schedules, UTC range, timezone, 5–1,440 minute interval | Queries availability |
| POST `/microsoft/calendar/events` | Auth + integration.execute | strict event/customer/attendee/time fields | Creates external calendar event |
| PATCH `/microsoft/calendar/events/:eventId` | Auth + integration.execute | strict patch; required customerId and ETag | Updates external event using ETag |
| GET `/microsoft/business-calls/:id` | Auth + integration.read | call ID 1–64 | Reads linked business call |
| GET `/google/mail/messages` | Auth + integration.read | bounded query/sender/domain/folder/pageSize/pageToken | Searches Google mail |
| GET `/google/mail/messages/:messageId` | Auth + integration.read | message ID 1–512 | Reads Google message |
| POST `/google/mail/send` | Auth + integration.execute | strict recipient, subject/body, max 5 attachments, conversation/reply/follow-up fields | Sends external email |
| GET `/google/calendar/events` | Auth + integration.read | offset-aware UTC dates, timezone, bounded pagination | Lists Google calendar events |
| POST `/google/calendar/availability` | Auth + integration.execute | up to 20 schedules, UTC range, timezone, 5–1,440 minute interval | Queries availability |
| POST `/google/calendar/events` | Auth + integration.execute | strict event/customer/attendee/time fields | Creates external calendar event |
| PATCH `/google/calendar/events/:eventId` | Auth + integration.execute | strict patch; required customerId and ETag | Updates external event using ETag |
| GET `/google/business-calls/:id` | Auth + integration.read | call ID 1–64 | Reads linked business call |

The inventory above covers the route declarations visible in the audited file. Runner subrouters are mounted from separate files and are not expanded in this table.

## Validation and authorization findings

### Positive controls to preserve

- Strict Zod object schemas are used for connection creation, connector review, approval decisions, external email, calendar create/update and reconciliation.
- Email addresses, attachment counts, payload sizes, pagination and date-time formats have explicit bounds.
- OAuth callback and webhook endpoints have separate rate limits and security headers/handshake behavior.
- Integration operations use distinct read, connect, execute, manage and approval-action permissions.
- Company data scopes are resolved and passed into service calls through the authenticated request context.
- External write operations are not represented as ordinary collection CRUD; they are explicit service actions.

### Risks and gaps requiring service/test tracing

1. **Webhook raw-body dependency:** signature verification requires the exact raw bytes. The route falls back to re-serializing parsed JSON when `integrationRawBody` is absent. That fallback may not equal the provider's original bytes. The target must guarantee raw-body capture at ingress and reject unverifiable deliveries rather than silently relying on re-serialization.
2. **Public callback replay/state:** the route delegates state validation and one-time transaction consumption to `receiveOAuthCallback`. Confirm state/nonce/PKCE binding, expiry, one-time use, connector/tenant binding and concurrent callback behavior in the service and tests.
3. **Service-level record scope:** route middleware computes a scope, but this alone does not prove each service query enforces tenant/team/owner boundaries. Trace every service method for object-level authorization, especially connection IDs, tool IDs, approval IDs, event IDs and call IDs supplied by the caller.
4. **Path identifiers:** most `:id` parameters are passed through without route-level format checks. Service lookups must use parameterized queries and return consistent not-found/forbidden behavior without leaking cross-tenant object existence.
5. **External mail send:** both Microsoft and Google send endpoints are immediately classified as integration.execute and call provider send methods. Preserve GoodJob's approval policy at the service/tool execution layer and add an application-level outbound-send approval gate; do not infer that route permission alone is equivalent to explicit human approval.
6. **Calendar invariants:** date-time formats are validated, but this file does not compare start and end ordering. The service must reject end <= start and validate provider timezone/attendee constraints. PATCH also requires an ETag, which must remain a concurrency precondition.
7. **Webhook replay:** replay is an explicit write action. Confirm idempotency keys, replay authorization, original event signature/provenance retention and duplicate-delivery handling.
8. **Error handling:** the common handler normalizes Zod errors and selected recoverable statuses. Public OAuth/webhook paths use separate error serializers. Preserve request correlation and avoid returning secrets, provider tokens or internal stack details.
9. **Permission classification by path strings:** the current middleware uses method/path pattern matching. In NocoBase, declare each resource/action explicitly and test every action; avoid a broad fallback that silently maps new write endpoints to a permissive grant.
10. **Runner router boundary:** audit `local-runner-http-routes.ts` separately, including pairing secrets, signed messages, revocation, browser-facing session controls and whether any route is unintentionally reachable without the intended authentication.

## NocoBase 3 implementation mapping

- Use an app-local Integration plugin with explicit server resource actions and service providers; keep provider execution and long-running work behind a job/worker abstraction.
- Declare permission resources/actions in NocoBase Authorization and enforce record-level scope in repositories/services. A visible UI permission is not sufficient.
- Keep OAuth callback and webhook ingress as narrowly scoped public routes with dedicated rate limiting, raw-body handling, signature verification, replay protection and audit records.
- Store OAuth transactions and webhook receipts as durable, expiring, one-time/idempotent records. Do not copy provider access tokens into ordinary readable collections.
- Model connection, connector review, tool policy, execution approval, call, usage and webhook event as separate lifecycle entities.
- Keep external mail/calendar write actions disabled by default or approval-gated until explicit operator configuration and end-to-end provider tests pass.
- Use an ETag/version precondition for external calendar updates and explicit reconciliation for unknown external outcomes.
- Preserve request IDs and structured error codes across HTTP, service, worker and audit log layers.

## Test cases required before parity is claimed

- Unauthenticated access to each protected route is denied; public callback/webhook routes remain reachable only through their own verification contracts.
- Platform identity can only review connectors with the dedicated platform IAM permission and cannot enumerate or manage company connections.
- Personal/team/platform connection scopes cannot be crossed by guessing IDs or supplying another teamId.
- Invalid and replayed OAuth state, expired transactions, wrong connector binding and duplicate callback race are rejected safely.
- Webhook signature mismatch, stale timestamp, duplicate nonce/event ID, malformed raw body and wrong connection binding are rejected; legitimate provider challenge is handled.
- Tool approval policy, field allowlist, risk level, data classes and daily call limit are enforced by the execution service, not just stored.
- A user with integration.execute but without approval authority cannot bypass a required approval.
- Repeated send/replay requests do not duplicate external side effects; unknown provider outcome transitions to reconciliation rather than blind retry.
- Microsoft/Google calendar update with stale ETag conflicts; invalid time ranges are rejected.
- Cross-tenant event/call/approval/connection identifiers do not reveal protected record details.
- Error responses and logs never expose credentials, OAuth codes, access tokens or message attachment content.

## Completion status

- [x] Audited the HTTP route file, middleware order, permission classification and route-level Zod schemas.
- [x] Enumerated the primary Integration Center, Microsoft and Google endpoints.
- [ ] Trace each service method to repository predicates, worker job and provider side effects.
- [ ] Trace the separate Local Runner routers.
- [ ] Map endpoint cases to source tests.
- [ ] Implement the NocoBase app-local plugin and execute its authorization/security tests.
