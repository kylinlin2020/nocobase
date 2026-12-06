# Prospect sourcing, qualification and worker audit — Pass 9

Source revision: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb` (fixed source snapshot used by the migration audits). This pass traces provider ingestion, candidate identity/deduplication, CRM matching, qualification/contactability approval, prospect-to-lead conversion and the independent prospect worker/queue. It is a source audit, not a claim that these capabilities have been implemented in NocoBase.

## 1. Source files inspected

| Source file | Blob SHA | Lines |
| --- | --- | ---: |
| `backend/src/prospect-worker.ts` | `69e450570b21045b57dbc0a6697accfa09327182` | inspected full file |
| `backend/src/prospect-worker-service.ts` | `55e1054a57b4368ebf93c826b4084aa7aa2803cf` | 396 |
| `backend/src/prospect-bullmq-backend.ts` | `bccce3b064ad28d7ea75f4d1f32cf325c3f06358` | 193 |
| `backend/src/prospect-provider-dispatcher.ts` | `53d41824bad5844ca78379e95a836483fc49c71c` | 368 |
| `backend/src/prospect-lead-conversion.ts` | `640826d887978e615bd0be2205f84102f30abbcd` | 712 |
| `backend/src/prospect-search-planner.ts` | `ca2d73934edd9da5de08f9c4899e63cbd065aaf7` | 413 |
| `backend/src/prospect-scorecard.ts` | `7a3b34307944fcdaf1ce817cd3ffa5936784eb91` | 385 |
| `backend/src/prospect-candidate-pipeline.ts` | `336e704f048adf349289128a0b33f7952152d1da` | 1,087 |
| `backend/src/prospect-source-raw.ts` | source file inspected | — |
| `backend/src/prospect-contact-enrichment.ts` | `a460eb01416b6bb2ded3a68933a7a6c45b5e185c` | inspected full file |
| `backend/src/routes/prospecting.ts` | `a4695986cc66ca6f05f07bd24ea12dacc75a62e0` | 1,379 |
| `backend/src/routes/lead-finder.ts` | `e56d66e639347da16b3489a0e11a46b67e3a2f44` | 1,991 |
| `backend/src/prospect-outreach-eligibility.ts` | source file inspected | — |

## 2. Provider search and query planning

- Provider search is not a single free-form prompt. `prospect-search-planner.ts` creates structured search rounds/query cells and fingerprints both the plan and provider-resolved queries. Validation recomputes fingerprints and rejects mismatches; provider query resolution is versioned.
- Provider execution is dispatched through `ProspectProviderDispatcher`, which resolves active provider connections in the same team/owner scope, records provider request ledgers/logs and carries an idempotency key/request fingerprint into the provider call.
- The provider dispatcher distinguishes provider failures and retryability, returning retry-after information where supplied. Provider catalog and connection state are not interchangeable: an active catalog entry alone does not prove an owner has a usable credential/connection.
- Raw provider responses are handled through a dedicated raw-source artifact contract. Worker derives retention/license policy from each provider catalog entry (`provider_terms:<tier>`, `provider_terms:<mode>`, bounded retention days up to 3,650); target must preserve per-provider terms and retention rather than treating all scraped content as unrestricted CRM data.
- Search strategy feedback includes duplicate-rate signals; a duplicate rate above 90% is called out as a reason to rotate market, language and business signals. This is guidance for the next search plan, not proof of market demand or company qualification.

### Target mapping

Create provider catalog, team/owner-scoped provider connections, immutable search plan versions, query cells, provider request ledgers, raw response artifacts and normalized evidence records. Store provider policy snapshot (license tier, retention mode/days, policy version) alongside every raw artifact. Keep secrets in NocoBase credential/secret storage, never in candidate records or browser payloads.

## 3. Candidate ingestion, identity and deduplication

### Deterministic identity and merge

- Candidate IDs are deterministic hashes over version, teamId, ownerId, provider code, provider record ID and payload hash.
- Candidate identity is scoped to the same team and owner. The pipeline treats overlapping source-evidence keys as the same candidate; otherwise it matches normalized official website domain plus normalized country. Where organization identity is resolved, same organization ID within the same team/owner is another merge key.
- Source evidence is merged rather than discarded. Confidence retains the maximum value. Website/contact/contactInfo are only replaced when existing values are missing/placeholder; trusted new evidence is tracked as a material change.
- If a candidate has manual state (status change, verification, CRM linkage, prior development email, exclusion, shortlist, etc.), ingestion preserves that state and merges evidence rather than overwriting the business user's decision.
- Candidate pipeline applies tenant coverage state: excluded/do-not-contact coverage suppresses the candidate; converted coverage links CRM IDs and marks it synced.
- A source record with an existing candidate but no material change is treated as historical duplicate/no-change and is not needlessly returned as a fresh candidate for the current run.

### Existing CRM match

- Lead-finder results are filtered against customers and leads in the current team before persistence. Match helpers are based on official domain, public email and company-name-plus-country signals (the prompt explicitly says the CRM, not the AI search agent, owns deduplication).
- After the CRM match, candidate persistence merges source evidence and tracks newly created/newly evidenced versus unchanged candidates. Only fresh candidates are sent back to the current run in the normal case; late resynchronization after cache loss can return the persisted list to avoid a false empty result.
- Search output must not be pre-filtered by the AI agent based on guessed database matches. The CRM is the authoritative deduplication point.

### Target risks / design

1. Implement normalized domain, country, email and organization identity indexes with explicit normalization versions. Do not use fuzzy company-name matching as an automatic destructive merge.
2. Enforce uniqueness transactionally per tenant/team according to the chosen canonical identity; a read-then-insert check is race-prone.
3. Separate a source hit, a prospect candidate, a resolved legal organization, a person/contact, and a CRM lead. They have different identity lifecycles.
4. Preserve immutable evidence and merge history. Never overwrite user-verified values with lower-authority provider output.
5. Scope deduplication across the team's customers/leads and prospect records, but preserve row-level access rules and an auditable merge decision. Do not expose other owners' private contact details merely because the match is team-wide.
6. Add review queues for ambiguous company/domain collisions, subsidiaries, country conflicts and shared generic email addresses.

## 4. Contact enrichment and evidence quality

- Contact text parsing extracts email and phone channels, normalizes email case and phone digits, and deduplicates contact evidence by a stable channel identity. When no channel exists, it falls back to kind/name/title/source identity.
- Contact merge prefers stronger verification rank (verified > source_confirmed > syntax_valid > unverified), then confidence and named-person status. It combines channels, confidence, reason codes and corroborating sources.
- AI-assisted search records are not accepted as authoritative contact evidence unless source evidence marks contactInfo as official or corroborated.
- Provider-returned contact data is assigned source provenance and confidence. A high confidence value can produce a `verified` status in the helper, but the separate qualification/contactability decision remains a human approval gate; syntax/provider confidence must not be confused with legal consent or permission to contact.
- Enrichment attempts fan out across source record, configured contact providers, optional web search, official website probe and optional local Runner. Each source has its own queued/running/completed/failed/skipped outcome and error/suggestion. The attempt has a bounded deadline (1–10 minutes, default 3 minutes); pending sources time out and become retryable failures.
- Website probing/contact enrichment is rate-limited per worker cycle and deduplicated by domain within a selected batch. Candidate persistence can replace in-memory objects, so the worker re-resolves the current candidate before applying the next task.
- Contact recommendation ranks evidence verification, confidence, person-vs-company contact, channel preference and corroboration count. The best channel helper prefers email, then WhatsApp, then phone.

### Target mapping

Use separate `prospect_contacts`, `prospect_contact_channels`, `prospect_evidence`, `contact_enrichment_attempts`, `contact_enrichment_source_runs` and `contactability_decisions`. Store observedAt, source URL, provider ID, evidence authority, verification status, confidence, corroborating sources and correction/reviewer history. Keep candidate extraction separate from a decision to contact.

## 5. ICP scorecard and human approval

- Scorecard evaluates enterprise identity confidence, ICP match and contact readiness as separate dimensions, with reason codes/evidence references.
- Excluded/do-not-contact/converted coverage and explicit compliance suppression block qualification.
- A qualified ICP assessment is not enough by itself: the scorecard requires an approved ICP assessment; rejected/not-qualified assessment blocks. Enterprise identity checks include passed enterprise identity and multi-source consistency evidence.
- Contact readiness distinguishes verified channels, domain-valid-but-not-human-approved channels and missing/blocked channels. A verified channel may still be marked partial with `HUMAN_CONTACTABILITY_APPROVAL_REQUIRED`.
- Review readiness requires verified enterprise identity, verified ICP with score >=70, and contact readiness either verified or exactly the one human-contactability-approval-required partial state. The subsequent human decision must create an `approved_contactable` decision bound to candidate, team, owner, campaign/version and channel.
- Conversion re-checks that the selected approval is still the current decision at conversion time; stale assessment/channel state forces a fresh review.

### Important distinction

A score of 70 or a syntactically valid email does not authorize sending. Qualification readiness, contactability approval, outreach eligibility, outbound message approval and SMTP dispatch are separate gates. The target must not collapse them into a single boolean such as `qualified=true`.

## 6. Prospect-to-lead conversion contract

Route: `POST /api/prospects/:id/convert-to-lead`.

- Requires `Idempotency-Key` header; the route rejects missing keys and returns replay metadata/header for duplicate requests.
- Route derives teamId and ownerId from authenticated session, not the request body. Candidate is resolved within the team; conversion service additionally checks owner/team scope.
- Contract identifier: `prospect-to-lead-human-confirmation-v1`.
- Input validates a minimum 8-character idempotency key with restricted characters and a coverage secret of at least 32 bytes. Request hash is HMAC-SHA256 over the normalized conversion payload and context.
- Deterministic IDs for lead, source event and activity derive from HMAC of tenant/owner/idempotency key. Reusing the same key with a different request hash is rejected; another key cannot convert the same candidate a second time.
- Conversion requires an `approved_contactable` decision whose approver is the current owner, and requires that decision to still be the latest current decision for the same campaign/version/channel. The linked contact and channel must still exist under the same team/owner/candidate. The underlying organization must be active.
- Candidate must remain active, not excluded, not suppressed and not already converted. Conversion may create a new lead or link to an existing non-deleted lead owned by the same user/team.
- New lead includes owner/team, outbound source channel, source campaign, external candidate ID and source URL. A lead source event and system activity are recorded. Tenant coverage disposition is changed to `link_crm` with a deterministic request ID.
- Replay verifies source-event payload hash, prior lead/activity and converted prospect linkage before returning the previous result; inconsistent audit chain fails closed.
- Route then reloads candidates, migrates follow-up todos and procurement context, persists linked candidate changes, sends new-lead notification and persists again. These route-level follow-up side effects are outside the conversion helper's core deterministic ID contract and need transactional/outbox treatment in NocoBase.

### Target transaction boundary

Implement conversion as one database transaction: lock candidate and current decision; verify approval freshness, contact/channel/evidence and organization status; insert or link lead; insert source event and activity; write prospect disposition/coverage event; persist idempotency record; link todos/procurement context through outbox; commit. Notification is an outbox event after commit. Unique constraints enforce one conversion per candidate and one operation per idempotency key. Do not rely on deterministic IDs alone as a substitute for database uniqueness/transaction isolation.

## 7. Worker, queue and recovery behavior

- `ProspectWorker` runs a bounded concurrency (default 3, max 8), with a 30-second default lease, heartbeat approximately one-third of lease duration, 120-second default execution deadline and idle polling backoff from the base poll interval up to 15 seconds.
- Worker startup starts the execution kernel, settles provider responses that were durably received but not settled, processes pending candidates and recovers expired leases before starting concurrent loops.
- Each loop settles pending provider responses, recovers expired leases, claims the next task, prepares the provider request, heartbeats while dispatching, settles the persisted response and runs candidate processing. Errors are logged with event/run/shard/lease IDs and a bounded error code, not raw provider secrets.
- Response settlement uses an expected response hash. If settlement throws, worker attempts coordinated recovery and checks whether the exact ledger has already become settled before treating it as failed.
- Worker supports run cancellation through the execution kernel and can wake sleeping loops immediately when new work arrives.
- Worker performs bounded follow-on website discovery and contact enrichment for candidates after provider ingestion. Website discovery is disabled only when explicitly configured false; per-cycle limits are capped. Contact enrichment likewise supports explicit disable and capped per-cycle work.
- Redis/BullMQ is optional unless `PROSPECT_QUEUE_REQUIRED=true`. With no Redis URL, service runs MySQL polling. With Redis configured, BullMQ coordinates queue wakeups; if coordination startup fails and queue is optional, worker continues in MySQL polling mode. If queue is required, startup fails and worker is stopped.
- Redis URL accepts redis/rediss; connection has bounded timeout and offline queue disabled. Queue synchronization and worker polling are separate: Redis is a wake/coordination layer, not the authoritative business record store.
- BullMQ backend uses execution and dead-letter queues; startup waits for readiness with timeout and stop closes worker/queues/connections.

### Execution-kernel guarantees to preserve

The 6,045-line execution kernel contains explicit run/shard/job/lease/request-ledger lifecycle, claim-token HMAC validation, provider request idempotency, durable response settlement, cancellation epochs, expired lease recovery, unknown-outcome handling and audit events. It records `outcome_unknown` when dispatch outcome cannot safely be established. A target worker must reconcile the provider ledger before retrying an uncertain external request; it must never blindly resend on a timeout. Preserve fencing/version predicates and team/owner/run/shard/job binding across every transition.

### Target mapping

Use NocoBase scheduler/worker or an app-owned worker adapter with persistent SQL run/shard/job/lease/ledger/event collections. MySQL/PostgreSQL is authoritative; Redis/BullMQ may be an optional accelerator only. Require unique idempotency constraints, lease fencing, heartbeat/expiry checks, bounded retries, dead-letter inspection, cancellation epochs, response hashes, unknown-outcome reconciliation and owner/team scope on every read/write. Worker must be independently stoppable and restart-safe.

## 8. External contact and sending controls

This pass confirms multiple distinct gates: candidate qualification, contactability approval, outreach eligibility, batch approval, outbound message approval and actual SMTP dispatch. Pass 8 found that some mail-center, development-email and journey send handlers can dispatch directly, while batch sending has an explicit approval operation and automatic plans can begin in a running state. The NocoBase migration must impose a universal outbox approval boundary regardless of source route:
- draft/preview content and recipient;
- freeze recipient, sender, body, attachments and content hash;
- human approval bound to the frozen version;
- dispatch only the approved frozen version;
- record attempts/events and provider response;
- reconcile uncertain outcome before retry;
- stop on reply, unsubscribe, negative response, bounce or suppression.
No worker may turn an unapproved prospect into an outbound message automatically.

## 9. Acceptance tests required in NocoBase

1. Provider record replay with same payload is idempotent; changed payload/evidence merges without duplicating candidate.
2. Same domain/country within same team/owner merges; cross-team or unauthorized owner data never leaks.
3. New trusted evidence is appended; lower-authority evidence never overwrites manual/verified values.
4. Ambiguous identity collision enters review, not destructive auto-merge.
5. Provider policy/retention snapshot is persisted with raw evidence and expiry cleanup respects policy.
6. AI-assisted contact without official/corroborated evidence cannot be promoted as authoritative.
7. Contact merge preserves stronger verification and all corroborating sources.
8. Timeout marks only pending enrichment sources timed out; retry preserves completed source evidence.
9. ICP score below 70, rejected assessment, stale assessment, excluded/do-not-contact coverage or unapproved contactability blocks conversion.
10. Conversion without Idempotency-Key fails; same key/same payload replays; same key/different payload conflicts.
11. A second key cannot convert the same candidate twice.
12. Conversion transaction rollback leaves no orphan lead/source event/activity/disposition.
13. Conversion notification failure is retried from outbox without duplicating the lead.
14. Worker crash after provider response received but before settlement recovers the exact response hash without re-dispatch.
15. Lease expiry/fencing prevents a stale worker from settling after another worker has reclaimed the job.
16. Provider timeout with unknown external outcome is reconciled before retry.
17. Cancellation racing with dispatch records a deterministic cancelled/late outcome and does not create duplicate provider side effects.
18. Redis unavailable with optional queue falls back to SQL polling; required queue fails closed.
19. Queue dead-letter, retry-after and backoff are observable and do not leak credentials.
20. Any attempted outbound email before explicit human approval is blocked at the server-side outbox boundary.

## 10. Migration decisions and unresolved work

- Prospecting is a distinct business domain, not just a lead-finder page. Keep campaign/strategy/run/search/evidence/organization/prospect/contactability/conversion/worker concepts explicit.
- Do not port the legacy AI prompt as the authority for identity, qualification or deduplication; server-side deterministic rules and review records are authoritative.
- Do not migrate the legacy in-memory store as the final persistence model. Use transactional repositories and constraints.
- Do not treat provider result confidence as verification, ICP fit as consent, or a conversion as permission to send.
- Full endpoint-by-endpoint validation and authorization review for all 29 route modules remains open. This pass focuses on prospect sourcing/qualification and worker lifecycle; it does not certify every prospecting endpoint or all provider adapters.
- No NocoBase code was generated, compiled or tested in this pass. The connected GitHub workflow can commit and read back repository files but cannot run the NocoBase generator, pnpm install, build or test commands. These remain required on a runnable checkout.

## 11. Source references

- `backend/src/prospect-search-planner.ts`
- `backend/src/prospect-provider-dispatcher.ts`
- `backend/src/prospect-source-raw.ts`
- `backend/src/prospect-candidate-pipeline.ts`
- `backend/src/prospect-contact-enrichment.ts`
- `backend/src/prospect-scorecard.ts`
- `backend/src/prospect-lead-conversion.ts`
- `backend/src/prospect-worker.ts`
- `backend/src/prospect-worker-service.ts`
- `backend/src/prospect-bullmq-backend.ts`
- `backend/src/prospect-execution-kernel.ts`
- `backend/src/routes/prospecting.ts`
- `backend/src/routes/lead-finder.ts`
