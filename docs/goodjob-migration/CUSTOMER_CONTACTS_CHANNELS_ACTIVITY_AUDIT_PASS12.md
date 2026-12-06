# Customer Contacts, Channel Identity and Activity Audit — Pass 12

Source revision: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb`  
Target: NocoBase 3 application on `feat/v3-goodjob-crm-migration`  
Scope: customer contact shape, channel-specific identifiers, CRM-to-Communication linkage, customer activity durability/edit/delete, and safe migration to a multi-contact model.

This is a source behavior audit and target design. It does not claim that the target collections or UI have been implemented or that source tests/builds were run.

## 1. Source files inspected

- `backend/src/types.ts` — canonical `Customer`, `CustomerActivity` and ownership-related types.
- `frontend/src/modules/models.ts` — frontend customer contract.
- `backend/src/routes/customers.ts` — customer create, delete, activities, meeting notes and supplier attachment cleanup.
- `backend/src/mysql-store.ts` — runtime DDL and persistence mapping for customers and customer activities.
- `backend/schema.mysql.sql` — static SQL baseline.
- `backend/src/server-core.ts` — customer development-email recipient resolution, WhatsApp/Communication contact matching and customer pipeline aggregation.
- `backend/src/self-test.ts` — related route/self-test evidence was searched; this pass does not claim a complete test-to-route mapping.

## 2. Current CRM contact model: one primary contact embedded in Customer

### Observed fields

The CRM `Customer` interface stores a single set of contact-like values directly on the customer row:

- `contact`: primary contact display name.
- `email`: one email address.
- `phone`: one phone value.
- `whatsapp`: one WhatsApp number.
- `wechat`: one WeChat identifier/value.
- `documentContact`: free-form contact details used for trade documents.
- `contactRemark`: free-form notes about contact methods.
- `website`: company website, not a person-level channel identity.

The customer create route accepts these fields directly. The MySQL `customers` table stores them as scalar columns. The inspected static schema and runtime DDL do not define a dedicated CRM `customer_contacts` / `contacts` table or a normalized customer-to-contact relation.

### Consequences

- One customer cannot cleanly represent multiple people with independent titles, departments, email addresses, phone numbers, channel preferences or status.
- `documentContact` and `contactRemark` are free text, not structured contact records.
- The same person can appear in different fields without a stable identity key; a phone or email change has no explicit history.
- Channel-specific suppression, unsubscribe, bounce and verification cannot be reliably attached to a person/channel pair if only one scalar field exists.
- Existing CRM contact data must be migrated as a primary/default contact, not silently interpreted as a complete contact directory.

### Migration decision

Create a first-class `crm_contacts` collection linked to `crm_customers`, with:

- customer/team scope, display name, title, department, role and primary flag;
- contact lifecycle (active, inactive, archived) and source/provenance;
- created/updated actor and timestamps, version and soft-delete metadata.

Create `crm_contact_channels` as child records:

- contact, channel type (email, phone, WhatsApp, WeChat, other), normalized value and display value;
- verification status, verified-at/by, source/evidence and last-verified-at;
- consent/contactability state, unsubscribe/bounce/complaint flags and effective dates;
- preferred flag, validity period, status and version.

Use unique constraints only where semantics are clear (for example, unique normalized channel within a tenant where policy permits). Do not globally unique email/phone across customers: shared company inboxes, agents and switchboard numbers are legitimate. Duplicate candidates should be reviewed, not silently merged.

During migration, create one primary contact per legacy customer when at least one meaningful contact value exists. Map `contact` to display name, scalar email/phone/WhatsApp/WeChat to channel records, and retain `documentContact` / `contactRemark` as legacy notes. Preserve original values in a migration snapshot so normalization does not destroy source text. If there is no person name but a channel exists, use an explicitly flagged unnamed legacy contact rather than inventing a person's name.

## 3. Communication/WhatsApp identity is separate from CRM contact

### Observed behavior

- GoodJob's separate Communication service has its own accounts, contacts, conversations and messages.
- In the CRM Agent WhatsApp path, GoodJob fetches Communication contacts for the selected account and matches by normalized phone (removing spaces, parentheses and hyphens).
- If no Communication contact matches, it creates one using the CRM customer's contact name/company and phone, with `createCrmContact: false`. That flag is evidence that creating a Communication contact does not create a CRM contact.
- The unread-conversation lookup searches CRM customers owned by the actor and matches the customer's single `whatsapp` field against the conversation phone. It is not a robust many-to-many contact association.
- The separate Communication service is a distinct license/runtime boundary; its contact/session database is not the CRM source of truth.

### Migration requirements

1. Model a link table such as `crm_contact_channel_bindings` between a CRM contact channel and an external Communication contact/account identity.
2. Store provider, external account ID, external contact ID, normalized channel hash/value reference, link status, linked-by/time and reconciliation state.
3. Match by normalized verified channel value only within the correct provider account. Do not assume that equal phone numbers always mean the same human across tenants/accounts.
4. Support explicit human review for ambiguous matches, shared numbers and changed numbers.
5. Inbound conversation association must resolve through the binding/contact/customer relation, not search only the current owner's single customer WhatsApp field.
6. Keep Communication sessions, authentication state and provider secrets in their existing isolated service; never copy them into CRM contact collections.
7. Keep the WhatsApp service boundary and license constraints documented in `COMMUNICATION_AUDIT.md`; do not fold GPL-licensed runtime code into the Apache-licensed CRM core.

## 4. Customer email recipient resolution

The customer development-email context builder has a deliberate fallback:

- First accepts `customer.email` only if it matches a basic email pattern.
- Otherwise extracts the first email-like value from `documentContact` and `contact`.
- The selected recipient name is `customer.contact`; if empty it falls back to a generic greeting.
- A source comment records why this fallback exists: customer records can have a valid email in the dedicated column even when the contact text does not contain it.

Migration must preserve legacy recipient resolution until all old scalar fields have been mapped and verified. New behavior should select a contact channel explicitly, show the recipient identity/address in the draft, check current channel suppression immediately before dispatch, and require the existing explicit human approval before any external email is sent. Do not silently choose an arbitrary first contact when a customer has multiple active email channels.

## 5. Customer activity lifecycle

### Data contract

Customer activity types are `call`, `email`, `whatsapp`, `wechat`, `meeting` and `note`. Records carry customer ID, content, operator/creator, next reminder and created time. The later edit audit fields `updatedAt` and `editedBy` distinguish the last editor from the original creator.

The static/runtime schema stores activities in `customer_activities`, indexed by customer ID. No full immutable revision table was observed in the inspected schema.

### Route behavior and risks

- `POST /api/customers/:id/activities` validates type/content/reminder, checks writable customer and creates an activity. If a reminder is supplied, it also updates the customer's next reminder. It calls `store.persist()` without awaiting it and responds immediately.
- `PATCH /api/customers/:id/activities/:activityId` verifies that the activity belongs to the requested customer, updates content/type/reminder and records `updatedAt` / `editedBy`. It also persists fire-and-forget.
- `DELETE /api/customers/:id/activities/:activityId` verifies the same customer relationship and hard-deletes the activity, again with fire-and-forget persistence.
- Meeting-note creation writes activity and up to five customer-linked todos; that route awaits persistence. On AI failure it still saves a bounded raw transcript as a meeting activity.
- Other background/Agent flows create customer activities for successful email/WhatsApp actions and persist in their own workflow. These paths must not be assumed to share the interactive route's persistence semantics.
- Customer activity history is used by customer detail/pipeline, reporting and outreach reply/stop checks. It is operational data, not disposable UI notes.

### Target design

1. Persist activity creation/edit/deletion through awaited repository commands and database transactions. Return success only after commit.
2. Add optimistic concurrency (`version` or `expectedUpdatedAt`) to edit/delete to prevent overwriting a concurrent correction.
3. Preserve original creator/time permanently. Add `crm_activity_revisions` (or append-only activity events) for before/after content, editor, time and reason. A normal edit must not erase the previous content.
4. Prefer soft-delete/retraction with reason and actor for business activity records. A hard purge should be a privileged retention operation, not the normal UI delete.
5. Record source type (human, inbound email, WhatsApp sync, Agent, system, import), external message/event ID and idempotency key. Enforce uniqueness for provider event IDs so webhook retries cannot create duplicate touchpoints.
6. Store structured channel/contact references separately from free-text content. A communication event should point to the exact contact/channel and provider message/conversation.
7. Create activity and linked todo/reminder atomically. Updating a customer's next reminder must be a deliberate aggregate rule, not an incidental side effect that can be overwritten by a stale activity edit.
8. Keep activity read access, customer personal-data scope and edit/delete permissions separate. A user who can read a customer is not automatically allowed to alter historical communication evidence.

## 6. Customer deletion and dependent data

The inspected bulk-delete route is destructive:

- It filters selected customers to non-public records visible to the actor.
- Removes the customer records, customer activities and customer intelligence suggestions.
- Removes every deal whose `customerId` is selected and its deal events.
- Removes todos by testing whether the deleted company name appears in todo `related` or `title` for personal todos visible to the actor.
- It persists the in-memory store and returns deleted customer records.

This route does not show a complete preflight for orders, shipments, trade documents, quote history, communication identities or other commercial evidence. The fuzzy todo-name predicate can also remove unrelated work when company names overlap. These are source risks and must not be copied. Related concerns about customer deletion and supplier file cleanup were already identified in CRM workflow audit pass 3; this pass adds the contact and communication identity dependencies.

Target policy:

- Default customer operation is archive/deactivate, not hard delete.
- Before any privileged purge, calculate and display a dependency manifest: leads/conversions, contacts/channels, activities/revisions, deals/events, orders/items/events, shipments/events, trade documents/revisions/assets, quote history, todos, intelligence, communication bindings and files.
- Restrict deletion when executed commercial records, legal holds, audit evidence or external communication records exist. Use anonymization or retention policy where legally appropriate rather than cascading deletion.
- Use explicit foreign-key relations and ID-based cleanup. Never infer relationships from company-name substrings.
- If contact/channel is removed, preserve message and suppression history; unlink or deactivate the binding without deleting provider conversation evidence.

## 7. NocoBase 3 collections and services

### Collections (provisional)

| Collection | Purpose |
| --- | --- |
| `crm_customers` | Company/account identity, ownership, lifecycle and commercial defaults |
| `crm_contacts` | People at a customer; title, department, role, primary flag and lifecycle |
| `crm_contact_channels` | Email/phone/WhatsApp/WeChat identities, verification, preference and suppression |
| `crm_contact_channel_bindings` | External provider account/contact linkage and reconciliation |
| `crm_customer_activities` | Customer timeline and structured interaction metadata |
| `crm_activity_revisions` | Append-only before/after edit and retraction history |
| `crm_activity_external_events` | Provider event idempotency and inbound/outbound message linkage |
| `crm_customer_deletion_reviews` | Dependency snapshot, reviewer, decision and purge execution audit |

### Services / commands

- `CustomerContactService.create/update/archive/setPrimary`
- `ContactChannelService.add/verify/setPreferred/suppress/revoke`
- `CommunicationContactLinkService.match/propose/confirm/unlink/reconcile`
- `CustomerActivityService.create/edit/retract/list`
- `CustomerDeletionService.preview/archive/purge`

Contact resolution, channel suppression and tenant/team scope must be enforced server-side. NocoBase relation fields and UI filters alone are not authorization boundaries.

## 8. Migration mapping

| Legacy source | Target |
| --- | --- |
| `customers.contact` | primary contact display name |
| `customers.email` | email channel; retain exact original value |
| `customers.phone` | phone channel |
| `customers.whatsapp` | WhatsApp channel |
| `customers.wechat` | WeChat channel |
| `customers.document_contact` | legacy contact note / document-specific contact snapshot; do not parse blindly into verified person data |
| `customers.contact_remark` | legacy contact note |
| `customer_activities` | customer timeline; preserve creator/time and edit metadata |
| Communication contacts | external provider contact identity; create binding only after verified match |

Migration should be repeatable and resumable. Each converted customer/contact/channel row needs source table/ID and migration batch ID. Invalid or ambiguous channel values should be retained as unverified legacy text and surfaced for review, not discarded or auto-corrected.

## 9. Acceptance tests required

### Contact model
- Migrate legacy scalar fields into a primary contact and typed channels without losing original values.
- Multiple contacts per customer with independent titles, departments and channels.
- Shared company inbox/phone is allowed where policy permits; no global false uniqueness.
- Verification, preferred channel and contactability/suppression are channel-specific.
- A channel change retains history and does not rewrite prior message recipients.

### Communication binding
- Match a provider contact only within the correct account/tenant.
- Ambiguous or shared phone match requires review.
- Existing Communication contact creation does not auto-create a CRM person.
- Inbound message resolves to the correct CRM contact/customer or remains unassigned for review.
- Revoking a binding does not delete provider conversation/message evidence.

### Activities
- Create/edit/retract waits for database commit.
- Stale edit returns conflict; original creator/time remain unchanged.
- Revision records contain before/after and editor.
- Duplicate webhook/provider event creates one activity.
- Activity and reminder/todo writes are atomic.
- Inbound reply and unsubscribe/bounce activities stop future outreach via central suppression.

### Deletion
- Archive retains all relations and history.
- Purge preview enumerates every dependency and blocks on protected trade/audit/legal records.
- No fuzzy name-based todo deletion.
- Contact deletion preserves channel suppression and communication audit history.

## 10. Implementation status and blockers

- Source contact shape, customer activity routes, MySQL DDL and Communication linkage behavior inspected at the pinned source revision.
- This pass documents target requirements only; no NocoBase runtime collections, routes or UI are claimed as implemented.
- The current GitHub connector can commit repository files but cannot run pnpm, official NocoBase generators, scoped package checks or end-to-end tests. A runnable local checkout is still required for executable implementation and verification.
