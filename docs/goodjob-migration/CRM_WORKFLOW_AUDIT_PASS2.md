# CRM Workflow Audit — Pass 2: Ownership, Intelligence, Conversion and Closure

Source baseline: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb`.
This pass deepens customer ownership, customer intelligence, customer activities, lead conversion/retention, and deal loss/recommendation behavior. It records source behavior and target requirements; it does not represent implemented NocoBase code.

## 1. Customer pool ownership — transactional contract

Sources:
- `backend/src/customer-public-pool.ts`
- `backend/src/routes/customers.ts`
- `backend/src/mysql-store.ts`

### Release

The MySQL implementation runs inside a transaction and:
1. Locks the customer row with `SELECT ... FOR UPDATE`.
2. Checks optional `expectedVersion` against `ownership_version`.
3. Rejects already-public customers and checks release permission.
4. Rejects release while any non-archived deal is not won/lost.
5. Locks open, non-cancelled customer todos with `FOR UPDATE`.
6. Changes owner to empty, marks pool public, preserves previous owner/reason/released metadata, increments version with a conditional update.
7. Cancels related open todos and records cancellation reason.
8. Inserts an immutable ownership event.
9. Reads the updated customer and commits.
10. Refreshes in-process cache after commit.

### Claim

- Requires same team and `customer.pool.claim` (or legacy role policy).
- Requires `pool_status='public'`.
- Conditional update checks team, public state and current ownership version.
- Increments ownership version and inserts claim event in the same transaction.
- Competing claims serialize on row lock; the loser receives a conflict rather than overwriting the winner.

### Critical implementation note

The memory adapter calls `mutateCustomerOwnershipMemory` and is not a concurrency proof. The MySQL implementation is the authoritative transactional behavior. NocoBase must use row-level lock/CAS, ownership history and todo cancellation in one database transaction. Do not implement pool changes as separate generic updates.

## 2. Customer activities and meeting notes

Source: `backend/src/routes/customers.ts`.

- Activity types: call, email, WhatsApp, WeChat, meeting, note.
- Create requires writable customer; optional reminder updates the customer reminder.
- Edit requires activity ID and customer ID to match, preventing cross-customer IDOR.
- Edit preserves original `createdAt` and `operatorId`; only `updatedAt` and `editedBy` record later edits.
- Delete also verifies the activity belongs to the writable customer.
- Meeting-note endpoint saves raw transcript when AI is unavailable or fails. On success, it creates a meeting activity and up to five todos from AI action items.
- Important weakness: create/edit/delete activity handlers and lead activity handlers sometimes call `void store.persist().catch(...)` and send success before durable persistence has completed. The NocoBase destination must await committed writes before returning success.
- Another behavior to preserve: activity records feed performance follow-up counts; deletion is a real removal in the source, not merely UI hiding. The destination should make retention/audit policy explicit before choosing soft delete.

## 3. Customer intelligence is a proposal workflow, not automatic CRM mutation

Sources:
- `backend/src/customer-intelligence.ts`
- `backend/src/customer-intelligence-test.ts`
- `backend/src/routes/customers.ts`
- `frontend/src/modules/customer-detail.ts`

### Generation

- A suggestion is generated only when the candidate and customer have matching team and owner.
- It records proposed field changes (company, country, contact, document contact), website/business/contact facts, evidence summary and evidence URLs.
- Payload SHA-256 provides deterministic identity; duplicate payloads for the same team/owner/customer are not inserted twice.
- New suggestions begin in `pending`; generation does not mutate customer master data.
- Evidence references and source metadata must remain attached to the suggestion.

### Accept

- Only the suggestion's team/owner and matching customer can be acted on.
- Only explicitly selected fields are applied.
- Before applying each field, the current customer value must still equal the snapshot `currentValue`; if it changed since suggestion generation, accept fails rather than overwriting a human edit.
- The suggestion becomes `accepted`, records selected field keys, reviewer, time and review note.
- An activity is appended with the accepted evidence and review outcome.
- Accepting zero fields is allowed: the operator can accept evidence without changing the canonical customer.

### Reject

- Requires the same owner/team scope and a still-pending suggestion.
- Records `rejected`, reviewer, timestamp and optional reason.
- Does not mutate the customer or create an activity.
- A second accept/reject is rejected because the suggestion is no longer pending.

### Tests inspected

The source unit test covers deterministic duplicate suppression, no mutation during generation, selected-field acceptance, stale-field conflict, owner/team isolation, rejection without customer mutation, and empty/irrelevant suggestions. These are unit tests against an in-memory store, not proof of database transaction safety.

### Target requirements

- Separate `customer_intelligence_suggestions` from `customers`.
- Use pending → accepted/rejected compare-and-set to make review single-use under concurrent requests.
- Apply selected customer fields + suggestion review state + activity in one transaction.
- Persist evidence/provenance; never silently overwrite changed customer fields.
- UI must expose field-by-field selection and explicit accept/reject reason, not a bulk auto-apply action.

## 4. Lead lifecycle and conversion

Source: `backend/src/routes/leads.ts`.

### Create and update

- Authenticated lead creation checks duplicate company/country within team.
- Website intake is a separate server-to-server endpoint: HMAC/signature validity, replay detection, configured owner and rate limiting are required. It accepts lead data only and returns a minimal receipt; it is not a general CRM API.
- `/api/leads/ingest` preserves source event/raw payload semantics.
- Generic PATCH currently accepts writable lead fields plus status. It records stage-change activity when stage changes; destination should constrain lifecycle/status transitions rather than permit arbitrary stage/status combinations.

### Soft delete, restore and permanent purge

- Soft delete stores prior status, reason, actor and a 30-day purge time; moves status to invalid and appends an activity.
- Restore clears deletion metadata and restores prior status (fallback following).
- Permanent delete is only allowed from trash; converted leads cannot be permanently deleted because source traceability must remain. It removes lead activities and source events.
- NocoBase should model retention with a scheduled purge command and explicit legal/audit policy; converted lead lineage must remain immutable.

### Conversion

- A lead can convert to a new customer or an existing writable customer; optional deal creation is part of the same user-confirmed conversion command.
- Repeated conversion returns the already linked customer/deal and `duplicate: true`.
- AI prospecting-origin leads are blocked from this generic conversion route and must use the dedicated prospect-candidate conversion workflow.
- New customer inherits lead owner/team and selected contact/source data. Optional deal inherits customer owner/team and gets a created event.
- Lead becomes converted and stores `convertedCustomerId` and optional `convertedDealId`; a system activity records the lineage.
- Source currently updates in-memory lead/customer/deal then calls broad `store.persist()`. Destination should commit customer + optional deal + deal event + lead conversion + activity atomically, and enforce one-time conversion with a unique/conditional state transition.

## 5. Deal loss, recommendations and closure

Source: `backend/src/routes/deals.ts`.

### Lost deal

- Requires non-empty category and reason; optional revisit date.
- Archived deals cannot be marked lost; won deals cannot be marked lost.
- Sets stage to lost, close time and stage-change time; stores category/reason/revisit date and next action.
- Appends a lost event and acquisition-outcome feedback in the same application operation.
- Target must preserve the structured lost reason taxonomy and feedback linkage. A generic status update would lose important sales analytics.

### Recommendations

- Dismiss requires a suggestion owned by current user/team and still actionable; reason is stored.
- Linking to an existing deal requires the recommendation and deal to belong to the same current user/team and recommendation to remain generated.
- Conversion from recommendation to deal requires candidate already confirmed to the same canonical customer; recommendation state and deal association are updated.
- These are explicit review/convert commands, not automatic deal creation from an AI recommendation.

### Archive, restore and duplicate

- Only won deals can be archived.
- Restore only removes archive marker; it deliberately does not change stage or related commission/customer/report facts.
- Duplicate starts a new deal at inquiry stage with new deal/item IDs; it does not copy the original event timeline or documents.
- Delete is blocked if trade documents are linked; otherwise it removes events, todos and quote history as well as deal.
- Target should retain the explicit destructive-operation guards and avoid accidental deletion of linked trade records.

## 6. NocoBase 3 target transaction map

| Command | Atomic writes expected |
|---|---|
| Release customer | Customer ownership CAS + ownership event + open todo cancellation |
| Claim customer | Customer ownership CAS + ownership event |
| Accept intelligence | Customer selected fields + suggestion review state + activity |
| Reject intelligence | Suggestion review state only |
| Create/edit/delete activity | Activity mutation + reminder/customer projection where applicable |
| Convert lead | Customer (if new) + optional deal + deal event + lead link/status + lead activity |
| Mark deal lost | Deal stage/reason + deal event + acquisition outcome feedback |
| Link recommendation | Recommendation state + deal association |
| Archive/restore deal | Deal archive marker + event |
| Delete deal | Guard checks and coordinated dependent-record cleanup; linked documents block deletion |

All commands must use server-side scope predicates, transactional writes, unique constraints or compare-and-set, and audit fields. NocoBase collection permissions alone are not sufficient if a service command can be invoked directly.

## 7. Acceptance tests to add

- Ownership: two simultaneous claims; release concurrent with todo creation; active deal blocks release; stale ownership version; wrong team and missing permission; release cancellation and event atomicity.
- Intelligence: two simultaneous accepts; accept vs reject race; field changed after suggestion; partial selected fields; zero selected fields; evidence retained; duplicate payload idempotency.
- Activities: cross-customer activity IDOR; immutable creator/time; persist failure must not return success; delete affects report counts according to explicit policy.
- Lead: website signature expiry/replay/rate limit; duplicate create race; conversion retry; simultaneous conversion; existing customer scope; prospect-origin conversion route restriction; converted lead permanent purge blocked.
- Deal: lost reason required; won cannot become lost; archive restrictions; restore doesn't mutate stage; recommendation single-use; delete with linked trade docs blocked.
- Run MySQL integration tests for locks, transactions, unique constraints and CAS; mocked unit tests alone are insufficient.

## 8. Remaining CRM audit items

- [x] Customer ownership release/claim MySQL transaction and todo cancellation.
- [x] Customer activities create/edit/delete and meeting notes.
- [x] Customer intelligence generation/accept/reject and source unit tests.
- [x] Lead soft-delete/restore/permanent-delete and conversion behavior.
- [x] Deal lost, recommendation, archive/restore/duplicate/delete behavior.
- [ ] Audit customer bulk delete and supplier side effects, customer PATCH validation and lifecycle consistency.
- [ ] Audit lead source ingestion, outbound email, conversion-to-prospect and prospect-specific conversion paths.
- [ ] Complete quote history, win-probability and customs generation service details.
- [ ] Map UI controls and exact test cases for all commands.
- [ ] Implement and run NocoBase 3 migrations/services/UI/tests (requires runnable checkout).

## Primary source files

- `backend/src/customer-public-pool.ts`
- `backend/src/customer-intelligence.ts`
- `backend/src/customer-intelligence-test.ts`
- `backend/src/mysql-store.ts`
- `backend/src/routes/customers.ts`
- `backend/src/routes/leads.ts`
- `backend/src/routes/deals.ts`
- `frontend/src/modules/customer-detail.ts`
