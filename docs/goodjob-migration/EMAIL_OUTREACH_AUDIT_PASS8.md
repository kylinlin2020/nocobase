# Email, Mail Center and Customer Outreach Audit — Pass 8

Source repository: `huangguojia/GoodJob`  
Pinned source snapshot: `23b744551c52625e1dbc9e71b782f94de8c199eb`

Primary source files:
- `backend/src/routes/mail.ts` — blob `f9dbbf16dd38f199700ff97d9010cf47dac06677`, 2,114 lines.
- `backend/src/routes/outreach.ts` — blob `62fa882630ebaa9256ed50a835b54437d587cf5f`, 925 lines.
- `backend/src/mail-center.ts` — blob `a4c970e67c35ac503913e1ce9359d08cc47ba279`, 2,169 lines.
- `backend/src/outreach-journey.ts` — blob `bc5f978a25ed71d8fc367a49066f0d70a141d82a`, 1,352 lines.
- `backend/src/outreach-email-sequencer.ts` — pinned source module.
- `backend/src/prospect-outreach-batch.ts` and `backend/src/prospect-outreach-plan.ts` — batch/plan runners.
- `backend/src/email-delivery-security-test.ts` — blob `07dd79b46b41f2d91d772d494ae0560534124d09`.
- `agent-skills/development-email/SKILL.md` — blob `9b7b4df2c1876aaf3b99a4dc072664968d46d413`.

This document records source behavior and a NocoBase 3 migration design. It is not a code port, and no source or target tests were executed during this pass.

## 1. Capability map and HTTP surface

### Mail and sender accounts
- `GET/POST /api/sender-mailboxes`
- `PUT /api/sender-mailboxes/:id`
- `PATCH /api/sender-mailboxes/:id/signature`
- `DELETE /api/sender-mailboxes/:id`
- `POST /api/sender-mailboxes/:id/test`
- `POST /api/profile/test-email`, `POST /api/profile/inbound-mail/test`
- `GET /api/profile/email-domain-authentication`
- `POST /api/profile/inbound-mail/sync`
- `GET/PUT /api/email-tracking/config`
- `GET /api/outbound-emails`, `GET /api/outbound-emails/:messageId`
- `GET /api/development-email/reply-stats`
- `GET /api/email/track/open/:token`, `GET /api/email/track/click/:token`

### Mail center
- `GET /api/mail-center/accounts`
- `PATCH /api/mail-center/accounts/:id/sync`, `POST /api/mail-center/accounts/:id/sync`, `POST /api/mail-center/accounts/:id/check`
- `POST /api/mail-center/test-connection`
- `GET /api/mail-center/folders`, `GET /api/mail-center/messages`, `GET /api/mail-center/messages/:id`
- `POST /api/mail-center/messages/:id/read`, `POST /api/mail-center/messages/:id/unread`
- `POST /api/mail-center/send`, `POST /api/mail-center/personalize`, `POST /api/mail-center/assist`
- `GET /api/mail-center/customers`, `GET /api/mail-center/customer/:entityType/:entityId`
- `GET /api/mail-center/journey/message/:id`, `GET /api/mail-center/journey/:entityType/:entityId`

### Development email and outreach
- `POST /api/development-email/draft`, `POST /api/development-email/send`
- `POST /api/profile/send-development-email`
- `GET /api/outreach-journey/overview`, `GET /api/outreach-journey/draft`, `GET /api/outreach-journey`, `POST /api/outreach-journey/send`
- `GET/POST /api/outreach-plans`, `POST /api/outreach-plans/preview`, `GET /api/outreach-plans/:id`, `POST /api/outreach-plans/:id/control`, `DELETE /api/outreach-plans/:id`
- `GET/POST /api/prospect-outreach-batches`, `POST /api/prospect-outreach-batches/:id/approve`, `POST /api/prospect-outreach-batches/:id/items/:itemId`, batch pause/resume/cancel, summary and delete routes.
- `GET/PUT /api/auto-flow/state`, `POST /api/auto-flow/complete-send`, plus auto-flow run routes.

## 2. Mailbox configuration, credentials and ownership

The source intentionally reuses one sender mailbox repository for both the sender pool and the mail center; it avoids duplicate SMTP/IMAP account configuration.

Observed behavior:
- Each user may register at most 10 sender mailboxes.
- SMTP host/port/security and IMAP host/port/user are configured per mailbox; SMTP-to-IMAP host derivation supports common providers but returns empty rather than guessing unsupported hosts.
- SMTP credentials are encrypted through `credential-security.ts`; ciphertext is contextualized by user/team and credential kind. The security test verifies ciphertext does not contain the original secret and can be decrypted with the matching context. Legacy plaintext values are still accepted by the decrypt compatibility path and therefore need a controlled re-encryption migration.
- Mailbox list/get/update/delete are scoped by owner and team. Daily send limit is per mailbox; default is 50 in the development-email route when mailbox dailyLimit is unset.
- A test-email endpoint can send a real external test message to a caller-supplied recipient (or the mailbox itself). It is a side effect and must be approval-gated in the target according to the outbound-action policy.

Migration:
1. Use NocoBase app-local `mail_accounts` with owner/team scope, enabled/sync settings, SMTP/IMAP endpoint metadata, provider type and credential references. Keep credential values in a secret store/encrypted credential service, never ordinary collection fields or API responses.
2. Model credentials with key version, AEAD algorithm, nonce/tag, ciphertext, owner/team/kind AAD, rotation and reauthorization status. Reauthorize rather than copying unrecoverable provider tokens.
3. Keep sender identities and inbound sync accounts linked to one account record, with explicit capabilities (send, receive, sync).
4. Avoid exposing SMTP passwords, app passwords, OAuth refresh tokens or IMAP secrets through list/detail APIs, logs, exports or agent tools.
5. Make mailbox ownership, team sharing and delegation explicit; the source mostly scopes mailboxes to the individual owner even where teamId is also stored.

## 3. Inbound mail center and sync behavior

The source mail center stores a local searchable copy of mail in `mail_center_messages`, not a live remote mailbox view.

Important semantics:
- IMAP sync is read-only with respect to the provider: it fetches messages and indexes them locally; it does not send, delete or reply.
- It synchronizes normalized inbox, sent, trash and junk folders; drafts are deliberately excluded.
- Actual provider folder path and normalized folder kind are both stored, because Gmail/Outlook/Chinese provider folder names vary.
- Message identity uses mailbox + folder + UID, with UIDVALIDITY stored to handle IMAP mailbox generations.
- Message-ID, In-Reply-To, References/thread key, sender/recipients, subject, date, snippet, body text, attachment flag and size are indexed. Body limit is 20,000 chars; a single source message has a 2 MiB parse limit. Oversized mail is truncated rather than silently discarded.
- Cursor safety: stored maximum UID clamps last UID so a large message cannot advance the cursor beyond a message that was not persisted.
- Exact email address matching links a message to a customer/lead. Domain matching is allowed only when unique within the team and records `match_source=domain`; own mailbox addresses/domains are excluded to avoid associating internal mail with a customer.
- Inbound sync can trigger reply classification and CRM touchpoint creation via the inbound watcher. Duplicate Message-ID processing is idempotent and emits an internal notification with an idempotency key.
- Sent folder copies supplement the authoritative outbound ledger; journey aggregation deduplicates by Message-ID.

NocoBase design:
- `mail_messages` is a private, owner/team-scoped collection; enforce access on every query and file/body retrieval, not just UI filters.
- Unique index: mailboxId + folder identity + UID + UIDVALIDITY (or a provider-specific immutable message key).
- Store raw provider IDs separately from normalized Message-ID/thread references.
- Use background sync jobs with per-mailbox lease/lock, UIDVALIDITY reset handling, retry cursor and checkpoint. Never commit cursor advancement past persisted records.
- Treat inbound HTML as untrusted: sanitize before display; block remote tracking pixels or load only through a controlled proxy; attachment downloads require ACL and malware scanning.
- Preserve body truncation metadata, original byte count, attachment metadata and sync error diagnostics.
- Avoid sending inbound message body to an AI provider implicitly. Any AI summarize/personalize operation must be explicit, disclose data transfer, minimize content and retain a user-visible record.

## 4. Outbound delivery and send ledger

### Mail center manual send
`POST /api/mail-center/send`:
- Validates mailbox ownership/enabled state, recipient, subject and non-empty content/HTML/attachments.
- Supports To/CC/BCC, text and sanitized HTML, up to 10 attachments, thread headers, inline data-URI images converted to CID attachments.
- Decoded attachments + inline images are capped at 12 MiB. The server has a separate request body budget for the larger HTML/base64 path.
- Dispatches SMTP first, then attempts to associate the recipient to an accessible customer/lead by exact email, customer first. It writes an outbound log with source `mail-center`.
- No explicit per-send human approval step is visible in this route. A successful SMTP call followed by a later persistence failure can leave an externally sent message without a complete CRM ledger; use an outbox/reconciliation design in target.

### Development email send
`POST /api/development-email/send`:
- Requires an accessible lead/customer/prospect, valid recipient, subject/body, complete company profile and configured sender.
- Optional senderEmail must match the user's enabled sender mailbox; per-mailbox dailyLimit is checked.
- Calls outreach eligibility checks for recipient/target (including suppression/refusal/bounce and other eligibility rules).
- Uses requestId through shared outbound dispatch; writes outbound log, touchpoint, lead/customer activity and optional next-follow date.
- Replays are returned without duplicate dispatch; conflicting payload with same requestId is rejected; uncertain SMTP boundary is not blindly retried.
- It does not present a dedicated second-person approval in this route. The normal UI may require the operator to click Send, but that is not a durable approval record nor a frozen approval decision.

### Profile send and journey send
- `/api/profile/send-development-email` uses the same dispatch/idempotency ledger but targets an unlinked/unknown entity and records a CRM email touchpoint.
- `/api/outreach-journey/send` checks the derived stage canSend gate and ownership, then dispatches directly; it writes touchpoint/activity and persists. Some persistence calls are caught and ignored after external dispatch, so delivery and CRM state can diverge.
- The journey route's candidate branch delegates to prospect batch email helper and persists best-effort.
- A successful provider call is not proof of recipient delivery. Keep provider accepted/sent, delivered, bounced, deferred, complained and unknown as distinct states.

### Required NocoBase outbound architecture
Use a durable outbox:
1. Create immutable `outbound_messages` record with frozen recipient list, sender account, subject, text/HTML, attachment file IDs + hashes, source entity, content hash, requestedBy and requestId.
2. Require an explicit human approval record for every external send or send batch, including test messages, sequence sends and automated retries that would create a new recipient-facing message. Approval must bind to the exact content hash, recipients, sender identity and attachment hashes.
3. Commit approval + outbox transition transactionally; dispatcher claims with lease/fencing token and idempotency key.
4. Persist provider response/message ID and each attempt. A timeout after SMTP submission becomes `uncertain`; reconcile using provider Sent folder/message ID before retry.
5. Record events in append-only `outbound_delivery_events`; retries must not create duplicate logical sends.
6. Enforce team/user daily and domain limits, recipient suppression, bounce/complaint limits, send windows, concurrency and provider rate limits.
7. Keep the user's required manual approval gate even when a plan is scheduled or the AI has generated the message. No unattended external mail sending.

## 5. Outreach stage model, personalization and journey

The canonical stage is derived from the outreach touchpoint history, not stored as a mutable CRM field. Stages:
- `not_contacted`
- `first_touch_sent`
- `following_up`
- `replied_interested`
- `replied_negative`
- `bounced`
- `converted`

The development-email skill requires:
1. Verify sender identity/company profile (company, products, website, sender and signature).
2. Perform/read background research before writing; facts and opportunity signals are evidence, not text to copy.
3. Derive the current outreach stage.
4. Infer recipient role (decision-maker, purchasing, technical, commercial, generic mailbox or unknown) and adapt the email.
5. Generate a draft using AI/CLI or a deterministic stage-aware fallback.
6. Check quality: English-only, no unresolved placeholders, no generic empty opening, stage-appropriate length, meaningful question, no unsupported factual claims.
7. Let the operator edit and confirm before sending.

Stage rules:
- Not contacted: ask permission to share relevant specs; no premature quote dump.
- First touch sent: add genuinely new information, don't repeat or pressure.
- Following up: one close-the-loop reminder; then archive.
- Interested reply: answer questions and clarify specifications/target price.
- Negative/refusal: do not send.
- Bounced: do not retry same address; replace/verify address.
- Converted: leave cold sequence and use normal CRM follow-up.

Cold outreach batch mode additionally blocks interested replies and converted customers/leads; those move to the normal one-to-one follow-up workflow. Replied-negative and bounced are hard blocks in every mode.

Journey is a read-only aggregate across outbound logs, prospect touchpoints, mail-center messages, CRM activities and related sources. It merges by Message-ID to avoid counting both SMTP ledger and Sent-folder copy as separate sends. It includes stage, events, replies, bounce, research and engagement statistics. Preserve read-model behavior; do not create a second mutable stage field that drifts from the underlying event ledger.

## 6. Batch and automated plan semantics

### Prospect outreach batches
- Create requires `prospect.execute`; each target is owner/team validated and checked for usable email and outreach eligibility.
- Per-target sequence is stage-aware and research-aware; it stores steps, stage source, research ID/score, letter status/engine/basis and notes.
- Default policy: daily limit 20, step interval 72h, send window 09:00–11:00, stop on reply true, autoResearch true.
- Batch approval is an explicit route `POST /api/prospect-outreach-batches/:id/approve`. It must be preserved as a durable authorization step, not treated as a mere UI checkbox.
- Items can be removed/restored/edited/stage-overridden. Edits must be frozen into the approval payload; changing any recipient/subject/body/sender after approval should invalidate approval or require re-approval.
- Batch can pause/resume/cancel. Runner skips pending letter-generation items, stops on replies, and automatically pauses the batch when daily bounce rate exceeds 5%.
- Background enrichment has a maximum pending wait of two hours; after that, existing fallback content may become sendable. This timeout is a source behavior but target policy should require human review of any fallback before approval.
- The batch and plan modules contain owner/team checks in creation, restore and approval paths; preserve all three, not just initial target selection.

### Automated outreach plans
- `POST /api/outreach-plans` requires `prospect.execute`, but creates a plan with status `running` and `nextRunAt=now`; the create route does not expose a separate approval step.
- Rule targeting filters candidate country/keyword and maximum target count; manual mode accepts up to 500 selected candidates/leads/customers.
- Default policy: daily limit 20, step interval 72h, 09:00–18:00 window, stopOnReply true, rotateMailboxEvery 0, autoResearch true.
- Plans can pause/resume/stop and are owner/team scoped.
- Plan runner shares stage-aware composition and sequence logic with batch runner.
- Because plan creation immediately starts the runner and no separate approve route is visible, this path is incompatible with the required manual outbound approval policy unless target changes it to `draft → review/freeze → approved → scheduled`. Do not port source's immediate-running behavior as-is.
- The source `auto-flow/complete-send` endpoint accepts client-supplied sent items for archiving and can remap request IDs into a batch ledger. It is an archival/reporting contract, not proof that the server performed or verified the original SMTP dispatch. The target must validate existing outbound log IDs and never trust a client assertion of delivery.

## 7. Tracking, reply classification and risk controls

Observed capabilities:
- Open/click tracking endpoints use opaque tokens and record engagement; tracking configuration requires HTTPS in production.
- Reply statistics aggregate owner-scoped sent logs over a bounded period.
- Inbound watcher classifies replies (e.g. interested/clear demand, referral, no current demand, unknown), links via Message-ID/In-Reply-To/References and prevents duplicate processing.
- Domain-level send throttling is covered by the email delivery security test.
- Idempotency test verifies same requestId dispatches once, changed payload under same key returns 409, and uncertain SMTP outcome cannot be blindly resent.
- Outbound logs are owner-scoped in list/detail endpoints; foreign owner's log is not exposed.
- Mail center uses owner/team scoped message repository and exact address matching with unique-domain fallback.

Migration requirements:
- Store raw provider events and classification separately; classification is revisable, source evidence is immutable.
- User unsubscribe/negative reply must create durable suppression record by normalized address + team/global scope and suppress all sending channels as configured.
- A bounce is not equivalent to a user unsubscribe; store hard/soft bounce, provider code and timestamp, and suppress retry based on policy.
- Add complaint and provider feedback loop events, which are not evidenced as complete in the inspected source.
- Open tracking is privacy-sensitive and often blocked by clients; treat as approximate signal, not proof of human reading. Click tracking must be transparent and avoid unsafe redirect targets.
- Define retention, export and deletion policy for full email bodies and attachments.

## 8. NocoBase 3 collections and services

### Collections
- `mail_accounts`: owner/team, sender identity, SMTP/IMAP config metadata, enabled/sync settings, provider capabilities.
- `mail_credentials` or external secret references: encrypted secret metadata, key version, rotation/reauthorization status; never return ciphertext or plaintext to client.
- `mail_messages`: inbound/sent folder copies, provider UID/UIDVALIDITY, Message-ID/thread refs, sender/recipients, body/snippet, attachments, read state, entity association and source metadata.
- `mail_sync_runs`: mailbox, folder, UID range, checkpoint, lease, status, scanned/saved counts, error and timestamps.
- `outbound_messages`: frozen payload, content hash, sender, recipients, source entity, requestId and approval state.
- `outbound_approvals`: approver, decision, payload hash, exact frozen recipient/sender/attachment snapshot, note and timestamp.
- `outbound_attempts` and `outbound_delivery_events`: provider response, attempt state, event type, raw/sanitized provider payload, timestamps and reconciliation status.
- `outbound_suppressions`: address, scope, reason (unsubscribe/refusal/hard bounce/complaint/manual), evidence, actor and effective time.
- `outreach_touchpoints`: append-only sends/replies/bounces/manual historic events and correlation IDs.
- `outreach_batches`, `outreach_batch_items`, `outreach_batch_steps`: target snapshot, step schedule, status, research/letter metadata, frozen payload hash and approval.
- `outreach_plans`, `outreach_plan_items`: targeting rule snapshot, schedule, policy, state, lease and per-target progress.
- `outreach_journey_read_model` optional projection: rebuildable timeline/statistics; source events remain authoritative.
- `email_tracking_events`: open/click token, event timestamp, user-agent/IP minimization and privacy metadata.
- `background_research_records`: evidence facts, sources, opportunities, risks, verdict, score, provider/model and timestamps.

### Services/commands
- `connectMailAccount`, `testMailAccountConnection`, `updateMailSyncPolicy`.
- `syncMailboxFolder`, `reconcileMailboxCursor`, `classifyAndAssociateInboundMessage`.
- `createOutboundDraft`, `validateOutboundDraft`, `freezeOutboundPayload`, `approveOutboundPayload`, `dispatchApprovedOutbound`, `reconcileUncertainDelivery`.
- `createDevelopmentEmailDraft`, `checkDevelopmentEmailQuality`, `deriveOutreachStage`.
- `createOutreachBatchDraft`, `editOutreachBatchItem`, `approveOutreachBatch`, `pauseOutreachBatch`, `resumeOutreachBatch`, `runApprovedOutreachBatchStep`.
- `createOutreachPlanDraft`, `previewOutreachTargets`, `approveOutreachPlan`, `scheduleApprovedOutreachPlan`, `pauseOutreachPlan`.
- `recordReplyEvent`, `recordBounceEvent`, `recordSuppression`, `buildOutreachJourneyReadModel`.

## 9. Acceptance tests for target

1. Cross-user/team mailbox list/detail/update/delete and credential non-disclosure.
2. Credential encryption AAD binds owner/team/kind; rotation and legacy plaintext migration.
3. SMTP/IMAP connection test does not persist unapproved config or send unless explicitly approved.
4. IMAP UIDVALIDITY reset, duplicate UID, large-message truncation, cursor clamp and interrupted sync recovery.
5. Folder normalization for Gmail, Outlook and Chinese providers; drafts excluded.
6. Message body/attachment ACL, HTML sanitization, malware scan and retention.
7. Exact-address association and unique-domain fallback; ambiguous domain and own-company addresses remain unlinked.
8. Duplicate inbound Message-ID does not duplicate reply/touchpoint/notification.
9. SMTP accepted vs uncertain vs delivered/bounced/deferred states are distinct; uncertain is reconciled before retry.
10. Same requestId + same payload dispatches once; same key + changed recipient/body/attachments returns conflict.
11. Human approval binds recipient list, sender, subject, body and attachment hashes; any change invalidates approval.
12. No automated plan/batch/AI/agent can dispatch without a valid approval record.
13. Negative reply/unsubscribe suppression blocks all subsequent sends; bounce prevents same-address retries.
14. Stage derivation tests for all seven stages and batch cold-only blocks interested/converted/negative/bounced.
15. Sequence timing, timezone, daylight-saving changes, send window and daily/domain/provider limits.
16. Batch item edits/restores/stage override after approval require re-approval.
17. Runner lease/fencing prevents two workers from sending the same step; cancellation/pause is checked immediately before SMTP dispatch.
18. Provider event and Sent-folder duplicate are merged by Message-ID without losing provenance.
19. Journey filters and statistics cannot leak another owner's records.
20. Open/click tracking privacy and invalid/unsafe redirect target handling.
21. Client-supplied auto-flow archive entries cannot fabricate sent status or overwrite verified delivery ledger.
22. External send failure after SMTP success but before CRM persistence is reconciled without duplicate send.

## 10. Migration decisions and source deviations

| Source behavior | Target disposition |
| --- | --- |
| Shared sender mailbox config | One canonical mail account aggregate with send/receive capabilities |
| IMAP local index | NocoBase private collection + background sync/checkpoint |
| Stage derived from touchpoints | Keep derived/read-model stage, not editable status |
| AI/CLI/fallback email draft | Port generation contract and quality checks; never send from draft generator |
| Batch approval endpoint | Preserve as durable payload-bound approval |
| Outreach plan auto-start on create | Change to draft/preview/freeze/approve/schedule |
| Direct one-to-one send routes | Require explicit approval action and immutable frozen payload |
| SMTP uncertain outcome | Reconcile before retry; never blind resend |
| Send records vs real delivery | Distinct logical send, provider acceptance and delivery event states |
| Legacy plaintext credential compatibility | Re-encrypt or reauthorize; remove plaintext path after migration window |
| Client-side auto-flow archive | Treat as untrusted import evidence; reconcile against server outbound ledger |

## 11. Execution boundary

The audit inspected the pinned source route and service files and relevant tests. It did not run the tests, port application code, generate NocoBase plugins or execute a build. Source test files show assertions for credential encryption, idempotent SMTP dispatch, uncertain-outcome protection, owner isolation, inbound reply classification and stage-sequence rules; this is not a statement that the tests passed in this session.
