# GoodJob Integration Center and Worker Audit

Source revision: `huangguojia/GoodJob@master`. This document captures the current integration architecture and its security boundaries for NocoBase 3 parity.

## 1. Runtime split

GoodJob separates integration control from external execution:

- CRM backend owns connector catalog, connection metadata, credential references, authorization/approval policy, tool reviews, request records and UI-facing APIs.
- Integration Worker owns external connector drivers, OAuth token operations, MCP sessions, remote tool invocation, queue workers, webhooks and provider-specific execution.
- Integration SDK defines connector manifests/contracts and compliance checks.
- Redis/BullMQ provides wake-up/queue behavior; MySQL remains authoritative for persisted business and execution state.

The NocoBase migration should preserve this separation. Do not execute arbitrary remote provider calls inside ordinary page request handlers or treat Redis as the source of truth.

## 2. Connector drivers observed

| Driver | Source file | Capability |
| --- | --- | --- |
| Native MCP | `integration-worker/src/drivers/native-mcp-connector-driver.ts` | Discover and invoke approved MCP tools |
| Microsoft Graph | `microsoft-graph-connector-driver.ts` | Microsoft 365 mail/calendar |
| Google Workspace | `google-workspace-connector-driver.ts` | Gmail/Calendar |
| Google Drive | `google-drive-connector-driver.ts` | Trade document file access |
| ERPNext | `erpnext-connector-driver.ts` | ERP REST API |
| EasyPost | `easypost-connector-driver.ts` | Shipping and tracking API |
| WeCom | `wecom-connector-driver.ts` | Enterprise WeChat official API |

The catalog also supports planned connectors whose manifests remain in a draft/planned state until the required server-side configuration exists. A connector being present in the catalog is not evidence that it is production-ready.

## 3. Security controls observed in source

### Connector manifests and endpoint policy

- Connector manifests are validated against the Integration SDK contract.
- Approved hosts and ports are declared by the server-side manifest; arbitrary user-supplied MCP endpoints are not accepted in production.
- HTTPS is required outside test-only loopback exceptions.
- Redirects, response sizes, timeouts and allowed hosts are constrained by the worker network policy.
- Tool schemas are discovered, reviewed and snapshotted; runtime calls use the approved tool/parameter contract.

### Credential vault

- `backend/src/integrations/integration-credential-vault.ts` uses AES-256-GCM.
- The master key must be at least 32 characters.
- Authenticated additional data binds ciphertext to `teamId`, `ownerId`, `connectionId` and `artifactType`; ciphertext cannot be moved to another connection context and remain valid.
- Secrets are not returned as ordinary UI values.
- Provider and AI/mail credential helpers are separately present in the backend store.

### OAuth

- Worker OAuth uses MCP OAuth discovery/client functions.
- The source README describes metadata discovery, state/nonce, PKCE S256 and one-time callback transactions.
- OAuth client secret environment variable names are validated against an allowlisted pattern; credentials are resolved on the server.
- Resource/issuer binding is validated; access tokens are refreshed and revoked through driver methods.
- Invalid grant transitions a connection to a reauthorization-required state rather than silently retrying forever.

### Webhooks

- `integration-webhook.ts` derives a per-connection webhook secret using HMAC-SHA256.
- HMAC signatures include timestamp and nonce; verification enforces a time window and constant-time comparison.
- Normalized events need dedupe/idempotency and persisted processing state; webhook delivery must not directly bypass business authorization.

### Write-capable tools

- Read-only and write-capable tools are separate policy classes.
- Tool reviews bind allowed roles, fields, data classifications, approved hosts and evidence requirements.
- R4/R5 or always-approval operations freeze the exact request parameters for approval.
- A timeout after dispatch may produce an unknown outcome; the source uses explicit reconciliation instead of blindly repeating a possibly successful external write.
- External execution evidence is stored separately from the initial approval.

## 4. NocoBase 3 destination

| GoodJob responsibility | Proposed destination |
| --- | --- |
| Connector catalog and manifest review | App-local Integrations domain plugin |
| Connection metadata and owner/team scope | App collections plus NocoBase authorization/data scopes |
| Credential encryption/decryption | Dedicated credential service, never generic collection field exposure |
| OAuth transaction lifecycle | Integrations service with one-time transaction records |
| MCP tool discovery and approval | Integrations control plane with immutable tool snapshots |
| External execution | Worker service with driver registry and persistent queue |
| Webhook intake | Authenticated provider-specific endpoints with replay/dedupe ledger |
| Approval and reconciliation | NocoBase approval capabilities plus GoodJob execution evidence |
| Connector UI | App-local integration center pages |

## 5. Migration and compatibility rules

- Reuse NocoBase approval, notification, scheduler and authorization capabilities where their semantics match.
- Do not expose provider access tokens, refresh tokens, API keys, webhook secrets or encrypted payloads through collection APIs.
- Keep provider credentials out of client-side configuration and Git history.
- Reauthorize provider connections after migration; do not import live OAuth refresh tokens unless a separately reviewed re-encryption path is approved.
- Preserve connector manifest versions, approved host lists, tool schema hashes, approval snapshots and execution evidence.
- Preserve idempotency keys and external request IDs for reconciliation.
- Keep worker execution independent from browser sessions and request lifetimes.
- Use provider-specific fake servers in CI; production credentials must not be required for tests.

## 6. Test evidence found

Backend integration tests:
- `integration-foundation-test.ts`
- `integration-runtime-config-test.ts`
- `integration-repository-test.ts`
- `integration-service-test.ts`
- `integration-oauth-service-test.ts`
- `integration-webhook-test.ts`
- `integration-approval-service-test.ts`
- `integration-http-routes-test.ts`
- `integration-api-token-service-test.ts`
- `local-runner-mysql-test.ts`

Worker tests:
- Connector driver compliance and failure boundaries.
- Native MCP client and integration execution.
- OAuth client lifecycle.
- Microsoft Graph and Google Workspace drivers.
- Second-batch connectors including Drive/ERPNext/EasyPost.
- WeCom driver.
- Webhook event and lease behavior.

## 7. Acceptance requirements

- [ ] Every provider's manifest, approved hosts, OAuth scopes and credential lifecycle mapped.
- [ ] Tool catalog and review workflow parity complete.
- [ ] Read-only tools cannot invoke write-capable operations.
- [ ] Write approvals bind to exact parameters and target resource.
- [ ] Duplicate requests and webhooks are idempotent.
- [ ] Timeout/unknown outcome enters reconciliation, not blind retry.
- [ ] Credential and token values never appear in browser responses/logs.
- [ ] Worker recovery, lease expiry and dead-letter behavior pass integration tests.
- [ ] Real Microsoft, Google, ERPNext, EasyPost and WeCom test accounts pass end-to-end validation before production enablement.
