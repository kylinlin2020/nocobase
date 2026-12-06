# GoodJob Security, Privacy and License Constraints

Source revision: `huangguojia/GoodJob@master`. This is an engineering compliance inventory, not legal advice. Any redistribution or hosted commercial offering should receive a final license review.

## 1. License boundaries

| Component | Source declaration | Migration rule |
| --- | --- | --- |
| GoodJob CRM core | Apache-2.0 (`LICENSE`, root `NOTICE`) | Retain Apache license, copyright, NOTICE and third-party notices for copied/derived core code. |
| GoodJob Communication/WhatsApp independent service | GPL-3.0-only (`whatsapp-plugin/LICENSE`, package manifest) | Keep as a separately identified service/package unless an alternative implementation or licensing permission is obtained. If conveyed/distributed, satisfy GPL source and notice obligations. Do not relicense as Apache-only or proprietary. |
| Baileys | MIT | Retain upstream license notice. |
| libsignal | GPL-3.0 | Its runtime dependency is the stated reason the Communication service is GPL-3.0-only. |
| whatsapp-web.js | Apache-2.0 | This is a separate legacy CRM backend integration, not the same component as the independent Communication service. |
| node-webpmux | LGPL-3.0-or-later | Preserve license and applicable relinking/notice obligations if included. |
| Twilio SDK | MIT | Retain notice; use remains subject to Twilio service terms. |
| Meta Graph API / WhatsApp Business Platform | External platform terms | Not a project-licensed component. Follow Meta/WhatsApp terms, templates, privacy and account policies. |

The source root `NOTICE` expressly distinguishes the Apache-2.0 core from the separately distributed GPL-3.0 Communication plugin. The root `THIRD_PARTY_NOTICES.md` and `whatsapp-plugin/THIRD_PARTY_NOTICES.md` identify dependencies and operational restrictions. Preserve these documents and the relevant `LICENSES/` texts in the migrated distribution.

## 2. Security invariants to preserve

### Identity and record-level authorization

- Enforce tenant/team/owner scopes on every server-side query and mutation.
- Preserve explicit checks such as `canSeeOwner`, `canSeePersonalData`, `hasIamPermission`, `hasIamScope` and customer writable checks as domain policies mapped to NocoBase authorization/data scopes.
- Never treat authenticated login as sufficient permission to read or mutate every CRM record.
- Keep platform operator/support access separate from normal tenant user access, with explicit approval, limited sessions, termination and audit.

### Personal and customer data

- Personal/contact details, emails, phone numbers, WhatsApp numbers, identity documents and private notes require scoped visibility.
- Exports must use field allowlists and record-level authorization; export jobs must record actor, filters, fields, count, timestamp and approval where required.
- Bulk updates/deletes must report affected records and reject out-of-scope IDs.
- Customer intake/OCR/AI extraction creates a draft only. The source explicitly requires user review before saving the customer or syncing a lead.
- Keep source provenance and conflict evidence for inferred/AI-generated data; never silently overwrite canonical customer identity.

### Credentials, OAuth and webhooks

- Keep provider secrets and refresh tokens out of source code, collection responses, browser bundles, logs and exception text.
- Use encrypted credential storage, key separation and rotation; the source describes AES-GCM token storage for integration credentials.
- OAuth must validate state/nonce and PKCE where supported, use one-time callback state, bind redirect URI and provider identity, and handle refresh/revocation safely.
- Webhooks require signature validation, timestamp/replay controls, idempotency, deduplication and safe retry/dead-letter behavior.
- MCP tool execution must separate read-only from write-capable scopes and preserve approved arguments and execution evidence.

### External side effects

- Sending email, WhatsApp messages, WeCom messages, external exchange messages, CRM writes via integrations, and publishing content must be explicit actions.
- Write operations require a permission check and, where configured by policy, human approval bound to the exact target and parameters.
- Ambiguous provider outcomes must enter reconciliation rather than automatic blind retries.
- Maintain audit evidence for the initiating user, approver, request, provider response, final state and retries.

### File and document security

- Preserve upload size/type validation, chunk completion, file ownership, access scopes, version history, recycle/restore, legal hold, share-token expiry/unlock and download audit.
- OCR/extraction output is untrusted; validate all fields and require confirmation before canonical record writes.
- Trade documents have revision, approval, send and export as separate state transitions.

## 3. NocoBase 3 implementation mapping

- Use NocoBase authentication and authorization as the identity foundation; do not migrate GoodJob password/session endpoints as a parallel auth system unless a compatibility adapter is temporarily required.
- Translate GoodJob role and record-scope policies into NocoBase roles, permissions, data scopes and narrowly scoped domain services.
- Keep platform-operator and support-session governance as a separate administrative domain if native NocoBase controls do not provide equivalent behavior.
- Use platform secret facilities or an isolated credential service; never put raw credentials in ordinary collection fields.
- Keep Communication as an independently deployed service behind an authenticated API gateway, with only the minimum CRM data exposed.
- Record security parity tests for every migration gate.

## 4. Required security acceptance tests

- Cross-tenant, cross-team and cross-owner read/write denial.
- Field-level personal data visibility and export denial.
- Temporary grants expiry/revocation and audit.
- Approval required for governed external writes; parameter changes invalidate approval.
- OAuth state replay, redirect mismatch, invalid PKCE, token refresh and revocation.
- Webhook invalid signature, replay, duplicate event and retry behavior.
- Provider timeout with unknown outcome and human reconciliation.
- File share token expiry, wrong password, revoked share, legal hold and unauthorized raw download.
- OCR/AI injection and malformed output cannot directly create or overwrite canonical CRM data.
- Communication gateway cannot access unrelated tenant/customer data.

## 5. Review status

- [x] Read root Apache license, NOTICE and third-party notices.
- [x] Read Communication service GPL license and dedicated notices.
- [x] Separate the legacy backend WhatsApp integration from the GPL Communication service in the license inventory.
- [ ] Audit every direct/transitive dependency in both lockfiles and map license provenance to copied code.
- [ ] Decide whether the independent Communication service is retained, reimplemented, or replaced with an official API adapter.
- [ ] Complete threat model and security test mapping before enabling external write actions.


## 6. Seed/demo account handling

The source `backend/src/data.ts` contains seeded/demo users with sample passwords. These are development/demo fixtures, not credentials to migrate into a production NocoBase deployment. The migration must:

- Never copy sample passwords or seeded demo account secrets into production.
- Create the initial administrator through the NocoBase installer/bootstrap process or a secure one-time provisioning flow.
- Import legitimate user identities without importing legacy password hashes unless a separately reviewed, compatible password-hash migration is implemented.
- Require password reset/invitation for migrated users and invalidate legacy sessions/tokens.
- Ensure demo fixtures are isolated to an explicitly enabled demo/test seed and cannot run in production.
