# Organization identity, lifecycle and suppression audit — Pass 10

Source revision: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb`. This pass deepens the cross-domain contract from prospect candidate through canonical organization, tenant prospect, lead and customer, with emphasis on identity conflict review, aliases/group relations, qualification freshness, suppression and conversion boundaries. It is an audit of the source implementation; it does not claim that these features have been migrated to NocoBase.

## 1. Source files and route surface inspected

| Source file | Scope |
| --- | --- |
| `backend/src/routes/prospect-list.ts` | prospect touchpoints/replies, qualification, suppression, identity bootstrap and candidate mutation |
| `backend/src/prospect-qualification-workflow.ts` | company/ICP/channel/contactability qualification and suppression commands |
| `backend/src/prospect-qualification.ts` | append-only qualification facts, revisions, current-stage checks and command idempotency |
| `backend/src/routes/organizations.ts` | organization conflict review, identity profile, aliases, group relations |
| `backend/src/organization-identity-conflict-review.ts` | reviewer permission, If-Match/ETag, canonical mapping, cycle prevention |
| `backend/src/organization-relations.ts` | alias/relation evidence, canonical identity resolution, hierarchy validation |
| `backend/src/prospect-coverage-memory.ts` | team coverage classification, evidence fingerprint, exclusions, dispositions |
| `backend/src/prospect-candidate-actions.ts` | candidate status synchronization with tenant prospect coverage |
| `backend/src/routes/leads.ts` | website intake, duplicate detection, lead edit/trash/restore/permanent delete and activities |
| `backend/src/routes/customers.ts` | customer intake and human confirmation; customer lifecycle context |
| `backend/src/prospect-lead-conversion.ts` | idempotent prospect-to-lead conversion (detailed in Pass 9) |
| `backend/src/server-core.ts` | shared lead creation, duplicate matching and outbound dispatch helpers |

## 2. Identity layers — do not collapse these entities

The source distinguishes at least five identities:

1. **Provider raw record / source hit** — a provider response and a particular hit within a search run/shard. It carries provider, connection, endpoint, raw artifact and source-run provenance.
2. **Organization** — a canonical legal/business entity, supported by identity claims, identifiers and source bindings.
3. **Tenant prospect** — a team-scoped coverage/relationship record for an organization, with status, disposition, review schedule and links to CRM entities.
4. **Prospect candidate** — a user/owner-scoped working item generated from search and enrichment, carrying campaign/run context and qualification state.
5. **Lead / customer** — CRM execution entities with separate ownership, lifecycle, activity and conversion semantics.

A provider result must not directly become a lead/customer. The supported path is evidence → identity resolution/binding → team prospect coverage → candidate qualification and approval → prospect-to-lead conversion → normal CRM lead/customer workflow. Candidate and tenant prospect IDs are distinct; organization ID is not a lead/customer ID.

## 3. Organization identity conflict review

Routes:
- `GET /api/organization-identity-conflicts?status=open|resolved|all`
- `POST /api/organization-identity-conflicts/:id/review`
- `GET /api/organizations/:id/identity-profile`
- `POST /api/organizations/:id/aliases`
- `POST /api/organization-relations`

Observed contract:

- Conflict review is team-scoped and requires `prospect.execute` (team supervisor/admin policy); read profile requires `prospect.read`.
- Review list returns a revision and ETag. Review command requires `If-Match`; missing precondition returns 428, stale revision returns 412. A conflict can be reviewed only once; history is immutable.
- Actions are `keep_separate` or `merge`. Merge must choose a canonical organization that is one of the conflict members; all members must exist in the same team.
- Canonical mapping is represented as source organization → canonical organization, not destructive deletion of the source entity. Mapping chains are resolved with a depth bound and cycle detection. Existing mappings to another canonical entity reject a second merge.
- Review and mapping records have SHA-256 hashes over canonical JSON contract payloads. Review records preserve reviewer, timestamp and note.
- Conflict list reports affected candidate count; canonical IDs in identity profile are resolved through the team's mapping set.

### Migration decisions

- Keep source organizations and their raw claims/bindings. Canonicalization must be a reversible/auditable mapping, not a destructive row merge.
- Add DB uniqueness for one active source→canonical mapping per team and transactional cycle checks; in-memory validation alone is race-prone.
- Use a versioned identity-resolution/review contract and require optimistic concurrency (ETag/row version) on review.
- When canonical mapping changes, recompute affected candidate/tenant prospect references and invalidate dependent qualification checkpoints where identity basis changed.
- A `keep_separate` decision is a durable business decision; do not let later fuzzy matching silently re-merge those entities.
- Preserve exact reviewer permissions; generic NocoBase collection update permission is insufficient.

## 4. Organization aliases and corporate relationships

Aliases support legal name, trading name, brand, previous name and localized name. Each fact carries locale, jurisdiction, source label/reference, evidence summary, reported/verified status, observation time, creator, fact key and content hash. Alias normalization uses Unicode NFC, whitespace collapse and case folding. The fact key includes team, canonical organization, alias type, normalized alias, locale, jurisdiction and source identity; repeated same fact returns the existing row as replay.

Corporate relations support direct parent, ultimate parent, branch-of, brand-of and affiliate. Hierarchical relation types are checked for:
- self-reference after canonical organization resolution;
- conflicting target for the same source and relation type;
- graph cycle creation by testing whether the proposed target already reaches the source.

The profile combines canonical organization, aliases and relations under team scope. Facts are append-only evidence, not authoritative overwrites.

### Target mapping

Collections: `organizations`, `organization_identifiers`, `organization_claims`, `organization_source_bindings`, `organization_identity_resolutions`, `organization_identity_conflicts`, `organization_identity_reviews`, `organization_canonical_mappings`, `organization_alias_facts`, `organization_relation_facts`.

Use normalized unique keys and content hashes; enforce alias/relation idempotency with unique constraints. Relation graph validation must run in the same transaction as insertion and canonical mapping updates. Distinguish `reported` from `verified`; never infer verified status merely because a source URL exists.

## 5. Team prospect coverage and suppression

The coverage memory is not a simple duplicate list. It verifies the full provenance chain before accepting coverage:
- identity resolution belongs to the same team and owner and is `new_entity` or `exact_match`;
- organization exists and is active;
- source binding matches organization, raw record, team and owner;
- raw provider artifact and source hit exist and belong to the same owner/team;
- source hit has a unique search run and valid shard context.

Coverage evidence includes official domain, strong identifier, verified contact, registration status, purchase/product/project/import signal. Evidence is normalized, deduplicated and fingerprinted; material identity claims and identifiers are HMAC-derived with a minimum 32-byte secret. Replayed operation keys must have the same request hash; a different payload under the same key is rejected.

Classification:
- active do-not-contact or permanent exclusion → excluded/suppressed;
- expired temporary exclusion → due review, not auto-reactivated;
- new material evidence → new intelligence;
- review date reached → due review;
- no material change → duplicate.

Queue transition preserves converted records and suppresses already-converted CRM entities. New intelligence and due review can be enqueued; excluded items are suppressed. MySQL mode explicitly refuses the in-memory coverage implementation and requires the dedicated transaction repository.

Disposition actions include mark reviewed, permanent exclusion, resume, link CRM, do-not-contact, and time-bounded exclusion. Candidate sync reflects tenant prospect status back to candidate; converted prospect links lead/customer/deal IDs, excluded prospect becomes excluded, and restored candidate returns to preview. Candidate and coverage records must remain consistent.

### Suppression scope

The qualification workflow accepts suppression at:
- contact channel;
- all channels for a contact;
- one channel for the organization;
- all channels for the organization.

Actions are imposed or revoked, with channel/contact references, channel type, reason code/note, effective time and optional expiry. A do-not-contact flag is valid only for an imposed organization-wide suppression. Imposing suppression marks the candidate excluded and outreach state suppressed. Organization-wide do-not-contact also writes a tenant prospect `do_not_contact` disposition.

**Important boundary:** the source has both qualification suppression facts and tenant prospect coverage disposition. They are related but not identical. Revoking one suppression fact must not automatically erase an independent DNC/other active suppression, prior unsubscribe, bounce, legal restriction or user-level block. Effective send eligibility must evaluate all applicable active records at dispatch time.

## 6. Reply classification and outreach implications

Prospect reply classification includes:
- `clear_demand`
- `interested_nurture`
- `referral`
- `no_current_demand`
- `rejected`
- `unsubscribed`
- `bounced`
- `auto_unknown`

Reply touchpoints are recorded with channel, inbound direction, contact value, content, occurredAt and request ID. `clear_demand` can create procurement signal and deal recommendation. The reply classification is not merely a UI label: unsubscribe and bounce must feed suppression/eligibility; negative responses must stop current sequences; referral should create a reviewable new contact/company lead rather than reusing the original contact.

Pass 8 additionally found inbound mail watcher reply classification and bounce stage updates, plus outbound send handlers that are not all approval-gated. The NocoBase target needs one centralized suppression service shared by email, WhatsApp, phone/call tasks, sequences, campaigns and all workers. Do not implement channel-specific ad hoc checks that can drift.

## 7. Lead and customer lifecycle boundaries

### Lead

- Lead status includes new, following, converted and invalid. Deletion is soft-delete with previous status, reason, actor and 30-day purgeAt; restore reinstates previous status.
- A converted lead cannot be permanently deleted because source traceability must remain.
- Lead activity and social-touch handlers record CRM activity, update follow-up and status. Some source handlers fire-and-forget persistence; target must await durable commit.
- Website lead intake is server-to-server, signature/HMAC + replay guarded, rate limited and requires a configured owner. It accepts lead creation only and returns a minimal receipt.
- Manual lead creation checks duplicate company/country in team scope. Website and other source intake use the shared lead creation helper and source event contract.
- Lead source events are separately retained and can be inspected with the lead.

### Customer

- Customer lifecycle `open` and `won` is distinct from lead status and deal stage.
- Customer intake is AI/CLI extraction only. The route explicitly does not auto-save: user reviews extracted fields and confirms customer creation.
- Lead deletion does not delete a converted customer/deal; source lineage remains.
- Customer ownership/public-pool transfer has a separate transactional contract (Pass 2). It must not be conflated with lead assignment or prospect ownership.

### Target state machine

Model explicit commands, not generic PATCH:
- candidate → identity-resolved candidate;
- tenant prospect → active / review_due / temporarily_excluded / permanently_excluded / do_not_contact / converted;
- lead → new / following / converted / invalid (soft deleted/restored separately);
- customer → open / won (independent lifecycle);
- deal → sales pipeline stage and won/lost lifecycle.

A transition service must validate preconditions, record an immutable event and update dependent records transactionally. Cross-entity handoff should use outbox/reconciliation where a single DB transaction cannot include downstream work.

## 8. NocoBase suppression and approval architecture

Create a central `contact_suppressions` collection with:
- scope: contact_channel/contact_all/organization_channel/organization_all/team/global;
- canonical organization, tenant prospect, contact and normalized channel identity;
- channel type and channel value hash (avoid exposing raw email/phone in broad query indexes);
- reason category: unsubscribe, bounce, explicit rejection, legal restriction, manual DNC, invalid address, provider complaint;
- imposed/revoked status, effectiveAt, expiresAt, source event, actor, evidence and audit hash;
- idempotency key, team/owner scope and version.

Add `suppression_evaluations`/audit events for each send decision, recording matched rules and policy version. Evaluation order:
1. global/team/legal DNC and organization-wide suppression;
2. exact channel suppression and contact-wide suppression;
3. unsubscribe/complaint/bounce provider events and current hard-bounce status;
4. CRM/candidate exclusions and tenant prospect disposition;
5. current contactability approval and evidence freshness;
6. campaign/sequence eligibility and message approval;
7. frozen outbound approval and dispatch permission.

A revoke command removes only the targeted active suppression by a separate auditable decision; it never deletes the historical fact. A manual override requires elevated permission, reason, expiry and explicit review; hard legal or provider complaint restrictions cannot be overridden by an ordinary sales user.

All send paths call the same server-side eligibility function immediately before dispatch, under an outbox transaction/claim boundary. A worker cannot trust a previously cached eligibility result. All external messages remain manually approved under the user's required policy.

## 9. Transaction, concurrency and integrity risks

1. Organization conflict review fallback mutates arrays then persists with compensating rollback; MySQL target must use row locks/unique constraints and a transaction.
2. Alias/relation fallback uses read-before-insert and persist rollback; concurrent requests can race without DB uniqueness.
3. Group relation cycle check is only safe if graph validation and insertion share a serializable/locked transaction for the relevant team graph.
4. Suppression command writes qualification event and may separately update tenant prospect disposition. Without one transaction/outbox, partial success can leave candidate, qualification and coverage inconsistent.
5. Candidate coverage sync and conversion have multiple derived fields; target should update canonical record and append event in one transaction, then project candidate cache.
6. Lead activity/social touch currently acknowledges before durable persistence in some paths. Replace with awaited transaction.
7. Lead source duplicate matching by company/country is not a universal canonical identity. Prefer canonical organization ID and verified identity; keep name/country as a review signal only.
8. Existing source uses different scopes: team-level organization identity, owner-level prospect candidate, team/owner tenant prospect and owner/team CRM record. NocoBase permission filters must explicitly represent each scope; do not broaden owner-private contact data when organization identity is team-shared.

## 10. Acceptance tests

1. Same provider source hit replay returns same candidate/coverage event; changed request under same key conflicts.
2. Raw provider hit cannot enter coverage without a valid identity resolution, active source binding, raw artifact, run and shard.
3. Organization identity conflict review requires reviewer permission and If-Match; stale ETag fails.
4. A reviewed conflict cannot be reviewed again or silently rewritten.
5. Canonical mapping rejects cycles, cross-team IDs and remapping a source already mapped elsewhere.
6. `keep_separate` remains durable after future fuzzy-match runs.
7. Alias facts are idempotent, evidence-preserving and team-scoped.
8. Parent/branch/brand relation cycles and conflicting parent targets are rejected under concurrent writes.
9. Qualification facts with expired evidence cannot be treated as current.
10. Any material candidate identity/qualification change invalidates affected downstream stage checkpoints and contactability approvals.
11. Suppression at each of the four source scopes blocks only the correct channel/contact/organization combinations.
12. Organization-wide DNC blocks every channel and every candidate for that team prospect.
13. Expired temporary exclusion enters review; it does not automatically become contactable.
14. Revoking one suppression does not clear other active suppression reasons.
15. Unsubscribe and bounce events update the central suppression service and stop all relevant sequences/channels.
16. A reply classified rejected/no-current-demand stops active outreach; clear demand creates procurement signal only once.
17. Dispatch re-evaluates suppression after message approval and immediately before SMTP/provider call.
18. A suppression arriving after message approval but before dispatch blocks the send.
19. Lead soft-delete/restore preserves status and source history; converted lead cannot be permanently deleted.
20. Website lead endpoint rejects invalid signature, replay, missing owner and duplicate source event.
21. Customer intake extraction never creates a customer until the user confirms.
22. Lead/customer/deal ownership scopes remain distinct; cross-team identity data never leaks private contacts.
23. Failure between suppression fact and tenant disposition leaves no partial state or is repaired by an observable outbox.
24. Concurrent alias/relation/merge writes preserve uniqueness and graph acyclicity.

## 11. Open migration work

- Complete source endpoint-level audit for all remaining modules and map each endpoint to NocoBase service/permission/test.
- Inspect every outbound channel and provider callback to map unsubscribe, bounce, complaint and negative-reply sources into the central suppression model.
- Trace customer conversion route and deal/order handoff end-to-end; Pass 1/2/9 provide parts but not a complete cross-module transaction map.
- Audit CRM duplicate identity helpers and database constraints against organization canonicalization.
- Implement collections, repositories, commands, pages and workers only after the official NocoBase 3 app/plugin skeleton is generated in a runnable checkout.
- No NocoBase generation, build or tests were run during this pass. GitHub file commits/readbacks are not build/test evidence.

## 12. Source references

- `backend/src/routes/prospect-list.ts`
- `backend/src/prospect-qualification-workflow.ts`
- `backend/src/prospect-qualification.ts`
- `backend/src/routes/organizations.ts`
- `backend/src/organization-identity-conflict-review.ts`
- `backend/src/organization-relations.ts`
- `backend/src/prospect-coverage-memory.ts`
- `backend/src/prospect-candidate-actions.ts`
- `backend/src/routes/leads.ts`
- `backend/src/routes/customers.ts`
- `backend/src/prospect-lead-conversion.ts`
- `backend/src/server-core.ts`
