# GoodJob WhatsApp / Communication Service Audit

Source revision: `huangguojia/GoodJob@master`. This audit is based on the Communication service architecture and production deployment documents, source package manifest, server/config/provider code and license notices.

## 1. Product and deployment status

The separate `whatsapp-plugin/` is documented as version 0.1.0 and a **single-tenant, single-instance, private-network production candidate**. It is not documented as a generally available public multi-tenant SaaS service. The architecture document explicitly says it has not passed real production acceptance.

Existing capabilities include:
- Baileys WhatsApp Web channel with QR login, encrypted AuthState, reconnect and message events.
- Meta WhatsApp Cloud API official channel, webhook signature validation, templates and status callbacks.
- Account/contact/conversation/message models and provider manager.
- Real-time Socket.IO updates.
- Original message and translated message stored separately.
- AI translation and conversation intelligence.
- CRM context/adapter code, follow-up synchronization and training/automation features.
- MySQL production repository and local PGlite development mode.
- Operational console, diagnostics, health/readiness and deployment scripts.

Known production limits include:
- Single application instance; no horizontal multi-instance coordination.
- No organization-level RBAC or tenant model inside the Communication service.
- Socket.IO broadcast is global in the current architecture and lacks tenant ACL/room isolation.
- The independent React console is a test/operations console, not a complete seat-based CRM UI.
- Baileys uses WhatsApp Web protocols, not the official Business Platform API; no official SLA is promised.
- Meta Business App Coexistence is not implemented.
- Translation and some automation execute in-process; there is no durable queue/replay guarantee for every background task.
- Outbound message may enter an unknown state if the process stops after provider acceptance but before local confirmation; manual reconciliation is required.

## 2. Service boundary

- CRM owns customer identity, owner/team authorization, business activity and the canonical customer record.
- Communication owns provider accounts, sessions, contacts, conversations, messages, delivery status and translation records.
- The service calls the CRM through an authenticated adapter/gateway; it must not become a second source of truth for customer data.
- Session/AuthState material remains private to the Communication service and must never be imported into NocoBase collections or browser responses.
- Provider identity is determined by the persisted account record, not the UI's current filter.

The architecture diagram still labels the future real CRM Adapter as not fully implemented. The migration must audit actual adapter routes and test behavior before treating CRM integration as production-complete.

## 3. Provider-specific constraints

### Baileys

- Uses the Baileys Web protocol implementation and encrypted AuthState.
- Supports QR login, account reconnect and message events.
- It is not the official Meta WhatsApp Business Platform API.
- Protocol changes, account restrictions and platform risk can interrupt service.
- Do not promise permanent connection or official delivery SLA.

### Meta Cloud API

- Uses the official Graph API.
- Webhooks verify signatures and bind account/WABA/phone-number identity.
- Standard Cloud API does not enumerate a general address book.
- Free-form outbound messages are constrained by the 24-hour customer service window; outside the window, approved templates are required.
- Real Meta credentials, test number, webhook setup and end-to-end acceptance are required before production enablement.

## 4. Data and message behavior

- Account/contact/conversation/message identity is scoped by `accountId`.
- Contact deduplication uses account-scoped phone/provider IDs; the same phone can be represented separately in distinct accounts.
- Inbound messages are deduplicated by provider message ID and persisted before realtime broadcast.
- Original content is not overwritten by translation; translations are separate derived records.
- Outbound calls require account/conversation/client message IDs and use idempotency keys.
- Message states include accepted/delivered/read/failed/unknown; unknown provider outcomes need reconciliation, not blind resend.
- CRM follow-up sync must remain explicit and auditable; it must not silently create canonical CRM customers from chat data.

## 5. License and distribution boundary

- `whatsapp-plugin/package.json` declares `GPL-3.0-only`.
- Root `NOTICE` states that the GoodJob core is Apache-2.0 and Communication is a separate GPL-3.0 service because its runtime dependency chain includes `libsignal`.
- Baileys is MIT; `libsignal` is GPL-3.0; `whatsapp-web.js` is Apache-2.0 and belongs to a separate legacy CRM backend integration.
- Keep Communication separately identifiable and preserve its GPL source/notice obligations if distributed.
- Do not fold Communication code into an Apache-only or proprietary NocoBase package without a reviewed alternative implementation or licensing permission.

## 6. NocoBase 3 integration options

**Preferred parity-safe path:** keep Communication as an independent service, but place it behind an authenticated NocoBase gateway that supplies user, tenant/team, customer and permission context. Replace its current global realtime broadcast with account/tenant-scoped rooms and authorization checks before exposing it beyond a private single-tenant deployment.

**Alternative path:** reimplement the communication adapter using official Meta APIs only. This avoids importing the Baileys/libsignal GPL runtime, but does not provide Baileys Web QR pairing or the exact same provider behavior. It is not a drop-in parity replacement.

Do not merge the existing GPL service into the main NocoBase application simply to simplify deployment.

## 7. Required migration gates

- [ ] Decide whether to retain the separate GPL Communication service or implement a new official-API-only service.
- [ ] Audit all communication service APIs and CRM adapter calls, including auth and customer-scope enforcement.
- [ ] Replace global Socket.IO broadcast with authenticated account/tenant/team rooms before multi-user exposure.
- [ ] Implement durable job/outbox semantics or document all in-process background-task loss windows.
- [ ] Preserve encrypted AuthState only if migration and key-rotation requirements are reviewed; otherwise require account re-pairing.
- [ ] Test real Meta webhook, template send, status callback and service-window rules.
- [ ] Test Baileys QR, reconnect, send, inbound, delivery/read and unknown outcome recovery in isolated accounts.
- [ ] Validate MySQL migration, backup/restore and single-instance deployment.
- [ ] Confirm GPL-3.0-only source distribution and third-party notice obligations.
- [ ] Do not mark public multi-tenant or multi-instance production as supported until the above gates pass.
