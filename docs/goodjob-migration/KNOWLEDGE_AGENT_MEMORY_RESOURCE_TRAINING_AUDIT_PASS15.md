# Knowledge, Agent Memory, Resource Hub and Training Lifecycle — Audit Pass 15

Source revision: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb`.

This pass follows the file/storage audit. It separates knowledge assets, Agent knowledge documents, Agent memories, resource discovery, KB-training candidates, sales playbooks and employee examinations. These are related capabilities, but they are not one interchangeable content table.

## 1. Source files inspected

- `backend/src/routes/kb.ts`
- `backend/src/routes/agent.ts`
- `backend/src/routes/knowledge-exams.ts`
- `backend/src/agent-knowledge.ts`
- `backend/src/agent-memory.ts`
- `backend/src/resource-hub.ts`
- `backend/src/knowledge-governance.ts`
- `backend/src/kb-training/kb-training-service.ts`
- `backend/src/kb-training/kb-training-repository.ts`
- `backend/src/types.ts`
- `backend/src/agent-api-contracts.ts`

This is a focused service/route audit, not a claim that every Agent tool, model-governance, trigger, skill or sales-training endpoint has been fully traced.

## 2. Distinct content families

| Family | Meaning | Primary lifecycle |
| --- | --- | --- |
| Knowledge assets | Team resource records, usually external links or references; may be associated with orders | draft/review/published/archived |
| Agent knowledge documents | Structured operational knowledge used to ground Agent planning | draft/review/published/archived |
| Agent memories | Small scoped facts/preferences learned or proposed during work | proposed/active/archived, optional expiry |
| KB training candidates | Extracted Q&A/snippet/policy/forbidden-answer candidates prepared for a separate reply runtime | pending/approved/rejected/published, then revoke |
| Resource Hub | Discovery/recommendation projection over source records | exposed/revealed/accepted/dismissed/sent events |
| Sales distillations/playbooks | Team sales patterns distilled from business samples | draft/published, then activation/pause |
| Exams and question bank | Employee learning and assessment evidence | draft/published/closed; attempts and snapshots |

Do not collapse these into `gj_files` or one generic knowledge collection. Binary files remain in file storage (Pass 14); text, scope, provenance, approval and assessment data remain domain records.

## 3. Knowledge assets and vocabulary governance

Routes in `knowledge-exams.ts` include:

- `GET/POST /api/knowledge/assets`
- `PATCH /api/knowledge/assets/:id`
- `PATCH /api/knowledge/assets/:id/publish`
- `POST /api/knowledge/assets/:id/access`
- `DELETE /api/knowledge/assets/:id`
- `PATCH /api/knowledge/assets/:id/archive`
- `POST /api/knowledge/assets/batch`
- `GET /api/knowledge/assets/governance`
- `GET/POST/PATCH /api/knowledge/vocabulary`
- `POST /api/knowledge/vocabulary/merge`

Observed behavior:

1. A non-training-manager-created asset enters `review`; a training manager can create a `draft`. The `verified` flag is only accepted from a manager.
2. Category values are checked against the team vocabulary. Tags can be ensured in the vocabulary; usage counters are updated.
3. Duplicate source URL within a team is rejected; duplicate title is a warning. URL normalization distinguishes external URLs, Baidu share URLs and legacy records.
4. Editing a non-manager-owned asset returns it to `review`; manager edits retain its existing status unless explicitly changed by lifecycle route.
5. Publishing requires training-management permission. Other already-published assets with normalized same title + category + team are archived, enforcing one active version line for that key.
6. Access returns the actual external URL/share code only after checking asset visibility and link validity. It increments access count. Legacy/no-link records return conflict instead of a dead link.
7. Asset deletion physically removes the knowledge asset record from the in-memory store; archive is a separate reversible status action. Order references are surfaced in the list projection, but deletion dependency enforcement needs further review.
8. Vocabulary is team-scoped. Merge rejects missing/self-equivalent targets; target should preserve redirects/aliases so old records and search terms remain resolvable.

Target requirements:
- Model source URL, source type, access credentials/share code, version, verified flag, category/tags, provenance, owner/team, status, published/reviewed timestamps and archive reason.
- Keep external URLs out of Resource Hub catalog responses; resolve them only through an authorized reveal/access command.
- Preserve duplicate URL constraints at the service/database boundary, not only a UI check.
- Prefer archive-first deletion and explicit reference preflight for order-linked assets.
- Vocabulary merge must be transactional and retain old-value aliases plus audit history.

## 4. Agent knowledge documents

The source model defines:
- kinds: `system`, `module`, `workflow`, `policy`, `field`, `playbook`, `failure_case`;
- scopes: `system`, `team`, `company`;
- statuses: `draft`, `review`, `published`, `archived`;
- source types: `system_file`, `manual`, `agent_feedback`, `distillation`;
- trust levels: `system`, `reviewed`, `candidate`.

Routes:
- `GET /api/agent/knowledge/overview`
- `GET /api/agent/knowledge/documents`
- `GET /api/agent/knowledge/search`
- `POST /api/agent/knowledge/documents`
- `PATCH /api/agent/knowledge/documents/:id`
- `POST /api/agent/knowledge/documents/:id/:action` where action is submit/publish/archive.

Authorization observed in `agent-knowledge.ts`:
- Managed documents are team-bound.
- A document is visible only when the actor has at least one permission code listed by the document.
- Published documents are visible to matching team members satisfying that permission check.
- Unpublished documents are visible to their owner, or a team manager who can see the owner.
- System-file documents cannot be edited through the managed-document edit path.
- Editing a published document moves it back to review and clears publisher/time; it must be republished.
- Publishing marks trust as reviewed and records publisher/time.
- Retrieval and Agent context compilation use published documents and the same visibility helper; trust level affects ranking/weight.

Target requirements:
- Preserve permission-code gating at retrieval time, not just list-page filtering.
- Include tenant/team, owner, kind, scope, module, roles, permission codes, tool refs, success/failure criteria, source lineage, version/revision/checksum, trust level, publisher and usage metrics.
- Use immutable revisions or revision snapshots. Editing published knowledge must invalidate publication and trigger re-review.
- Keep system-managed files read-only and separate from tenant-authored knowledge.
- Retrieval must filter before ranking and before context assembly; never rank inaccessible documents then rely on the UI to hide them.

## 5. Agent memories

Memory model:
- types: `user_preference`, `company_knowledge`, `customer_memory`, `team_playbook`;
- scopes: `personal`, `team`, `customer`, `company`;
- statuses: `proposed`, `active`, `archived`;
- source types: `crm`, `manual`, `agent`, `playbook`;
- optional expiry, confidence, subject ID and last-used time.

Routes:
- `GET/POST /api/agent/memories`
- `PATCH /api/agent/memories/:id`
- `POST /api/agent/memories/:id/activate`
- `POST /api/agent/memories/:id/archive`
- `DELETE /api/agent/memories/:id`

Visibility and mutation rules:
- Personal memory is owner-only.
- Customer memory requires current visibility of the referenced customer; active customer memory is visible to users who can see that customer, while owner/manager can see non-active records.
- Team/company memories are visible to the team when active; owner/manager can see their non-active records.
- Team/company memory creation and maintenance require `agent.manage`.
- Personal/customer memory can be maintained by its owner or a manager.
- Newly proposed memories start in `proposed`; activation is a separate command.
- Retrieval selects active, unexpired memories, scores lexical overlap and boosts matching customer memory; up to 12 may be returned. Last-used time is updated.
- Delete removes the record rather than archiving it; archive is available as a separate lifecycle action.

Target requirements:
- Separate memory from knowledge documents: memory is contextual, scoped and often time-sensitive; knowledge is curated reusable guidance.
- Require explicit proposal/activation for shared memories. Agent-generated memory must never become team/company truth merely because it was generated.
- Add immutable change/review events, provenance evidence, expiry worker and customer-reference validation.
- Prefer archive/retention over physical deletion; deletion must be audited and support legal/retention policy.
- Recheck customer scope at retrieval and context assembly, not just when memory is created.

## 6. KB training pipeline and external reply-runtime boundary

Routes in `kb.ts` include:
- `POST /api/kb/training/extract`
- `POST /api/kb/training/runs`
- `POST /api/kb/training/runs/:id/cancel`
- `GET /api/kb/training/runs` and `GET /api/kb/training/runs/:id`
- `GET /api/kb/training/candidates`
- `POST /api/kb/training/candidates/review`
- `POST /api/kb/training/candidates/publish`
- `POST /api/kb/training/candidates/:id/revoke`
- `GET /api/kb/training/knowledge-bases`
- `GET /api/kb/training/knowledge-bases/:id/entries`
- `PUT /api/kb/training/knowledge-bases/defaults`
- knowledge-base patch/delete routes.

Observed workflow:
1. Extract accepts PDF/DOCX/text input for extraction/preview; extraction alone does not write canonical reply corpus.
2. A run binds source files/text/knowledge assets to a knowledge base and produces candidate records with source references.
3. Candidate review is a separate human step: confirm or drop, with bounded edits to question/answer/tags.
4. Publish rejects candidates still pending, rejected candidates and candidates without source provenance.
5. Publish writes to the separate plugin runtime and records the external entry ID in CRM; individual failures are returned without aborting the whole batch.
6. Revoke archives the plugin-side entry and returns CRM candidate to approved while retaining the published entry ID for traceability.
7. Knowledge bases are owner-private or team-visible. Unknown visibility values normalize to owner-private. Team-visible bases can be enabled by other team users; the creator manages the base.
8. Enabled knowledge-base list is per user and pushed to the plugin runtime. Changes can immediately affect customer-facing auto-replies.
9. Deleting a knowledge base first archives its published plugin entries, then deletes the base and detaches runs; training runs/candidates/source text are retained.

Important boundary:
- The publishing target is the separately deployed WhatsApp/Communication plugin/runtime. Its GPL-3.0-only licensing/runtime boundary remains separate from the GoodJob Apache-2.0 core (see `COMMUNICATION_AUDIT.md` and `SECURITY_AND_LICENSE.md`).
- Do not merge or repackage that GPL service into the NocoBase Apache-only core without a separate legal and distribution review.
- Publishing knowledge to a customer-facing reply runtime is an external behavioral side effect. The target must require an explicit approval record, frozen content/source hash, target account/base, approver and timestamp; revocation must be a compensating action with durable status reconciliation.

Target requirements:
- Implement extraction as an isolated job with malware scanning, MIME/size limits, parser sandbox, timeout and source checksum.
- Keep candidate provenance (file ID/version, page/section/offset, source title, source note) immutable.
- Candidate fingerprint should suppress duplicate content without erasing provenance or review decisions.
- Publish through an outbox/adapter with idempotency and uncertain-outcome reconciliation; do not mark published until the external runtime confirms and CRM records the entry ID.
- Base enablement must be versioned and synchronized reliably; show drift if the external runtime has not acknowledged the new enabled list.

## 7. Resource Hub

Source routes:
- `GET /api/agent/resources`
- `GET /api/agent/resources/catalog`
- `POST /api/agent/resources/recommend`
- `POST /api/agent/resources/:sourceType/:id/reveal`
- `POST /api/agent/resources/feedback`
- `GET /api/agent/resources/stats`

The Hub is a projection over four source types (file/knowledge, skill, knowledge document and product), not a second content store. The catalog omits real external URLs. The only reveal path returns the actual external URL/share code or inline content after recomputing the current actor-visible resource set.

- File resources are published knowledge assets in the actor's team; platform identities are excluded.
- Skill resources are published and same-team.
- Agent knowledge documents are collected through the existing Agent knowledge visibility helper.
- Product resources use their own product visibility.
- Recommendation scoring uses text/semantic candidates and feedback; exposure/reveal/accept/dismiss/send events influence later ranking.
- `revealHubResource` intentionally collapses not-found and unauthorized to the same not-found response to avoid resource enumeration.
- Reveal increments access counters. For knowledge documents, usage count is updated when the document is store-managed; system-file knowledge may have no store row.
- Resource event storage has MySQL and in-memory implementations; retrieval event history is pruned by retention policy.

Target requirements:
- Treat Hub rows as read models, not authorization grants or canonical content.
- Recompute access to the underlying source on reveal, including tenant, IAM scope, source status, and file ACL.
- Never expose external URLs, share codes or raw file storage keys in catalog/search/recommendation payloads.
- Store events with actor, tenant, source type/id, channel, conversation correlation, timestamp and retention policy.
- Recommendation feedback must not override access rules or resurrect archived/unpublished content.

## 8. Skills and sales playbooks

Skill resource endpoints in `agent.ts` cover list/create/update/status/access/delete. Skill resource management requires `agent.manage`; published resources appear in the Hub only for the same team. Access returns the download URL and increments access metadata. Target should store package checksum, version, source/license, review status and scan result; a published skill is executable content and must not be treated as a harmless document.

Sales training/distillation endpoints include training run creation, sample labeling/inclusion, pause/resume/cancel/retrain/publish, distillation creation/publication and playbook activation/pause. Published distillations are transformed into team Agent knowledge documents with reviewed trust. Preserve the lineage from sample -> training run -> distillation -> knowledge document -> activation. Publishing/activation should be separate approvals, with version pinning and rollback.

## 9. Exams and question bank

Routes include:
- `GET/POST/PATCH/DELETE /api/exam-questions` and import/export.
- `GET/POST /api/exams`, detail, question assignment/import, update, publish, close, results, bulk-delete/delete.
- `POST /api/exams/:id/start`
- `PATCH /api/exam-attempts/:id/answers`
- `POST /api/exam-attempts/:id/submit`
- legacy `POST /api/exams/:id/submit`.

Observed behavior:
- Question-bank and exam management are restricted to training managers (supervisor/admin/super-admin compatibility helper); examinees see only accessible exams and their own attempts.
- Publishing freezes the question set and exam rules into an `ExamSnapshot`, selects valid active same-team assignees and creates per-user assignments.
- Published exam snapshot includes questions, duration, pass score, max attempts and review setting. Existing submitted attempts influence whether the snapshot is replaced on republish.
- Attempts are tied to the authenticated user. Answer save is not submit; final score is computed server-side against the published snapshot.
- Expired in-progress attempts can be auto-submitted. Assignment counters/best score/status are refreshed from submitted attempts.
- Closing an exam may auto-submit in-progress attempts; it is a consequential operation requiring explicit confirmation.
- Results/report endpoints are manager-only; candidates cannot read other employees' answers/results.

Target requirements:
- Use immutable exam publication snapshots and versioned question revisions.
- Enforce attempt ownership, assignment eligibility, start/end window, duration, max attempts and server-side grading transactionally.
- Prevent question edits or exam edits from changing an already-started attempt's grading basis.
- Preserve auto-submit evidence and audit reason.
- Make close/delete/bulk-delete show exact impacted assignments and attempts before confirmation; prefer archive/retention over destructive deletion.
- Separate question bank ACL, exam authoring ACL, candidate visibility and results/report ACL.

## 10. Proposed NocoBase 3 collections and services

| Collection | Purpose |
| --- | --- |
| `gj_knowledge_assets` | External resource metadata, provenance, category/tags, owner/team, status and version |
| `gj_knowledge_vocabulary` | Team-scoped normalized category/tag values and aliases |
| `gj_agent_knowledge_documents` | Structured operational knowledge, permission codes, trust and publication |
| `gj_agent_knowledge_revisions` | Immutable revisions/checksums and review/publish history |
| `gj_agent_memories` | Scoped contextual memories, source, confidence, expiry and lifecycle |
| `gj_agent_memory_events` | Proposed/edited/activated/archived/retrieved/deleted audit |
| `gj_kb_training_runs` | Extraction/training job, engine/model, source snapshot, status and stats |
| `gj_kb_training_candidates` | Candidate answer, fingerprint, provenance, review and external entry mapping |
| `gj_knowledge_bases` | Owner/team visibility and versioned enabled-base membership |
| `gj_knowledge_base_memberships` | User enablement and external-runtime sync state |
| `gj_resource_events` | Exposure/reveal/accept/dismiss/send events |
| `gj_skill_resources` | Skill package metadata, license, checksum and publication |
| `gj_sales_training_runs` | Sample snapshot, labels, metrics, rounds, evaluation and model version |
| `gj_sales_distillations` | Published playbook with source training run and review |
| `gj_playbook_activations` | Team/user activation, version and pause state |
| `gj_exam_questions` | Question bank and immutable question revision |
| `gj_exams` | Exam metadata, owner/team and lifecycle |
| `gj_exam_snapshots` | Immutable published question/rule snapshot |
| `gj_exam_assignments` | Frozen candidate list and assignment status |
| `gj_exam_attempts` | User-owned attempt, answers, scoring and auto-submit evidence |

Services:
- `KnowledgeAssetService`, `KnowledgeVocabularyService`
- `AgentKnowledgeService`, `AgentMemoryService`
- `KnowledgeExtractionService`, `KbTrainingWorkflowService`
- `ResourceHubQueryService`, `ResourceRevealService`
- `SkillPublicationService`, `SalesDistillationService`
- `ExamPublicationService`, `ExamAttemptService`

All retrieval and reveal operations must call Pass 13's tenant/resource scope service and Pass 14's file authorization service where a binary is involved.

## 11. Migration sequence

1. Export knowledge assets and vocabulary with team/owner, source URL/type, category/tags, version, verification and status.
2. Import Agent knowledge documents and system-file documents separately; compute and verify semantic checksums.
3. Import memories with scope, subject references, confidence, provenance and expiry; keep proposed/archived state unchanged.
4. Import KB training runs/candidates and source references; do not automatically publish candidates to the reply runtime.
5. Recreate knowledge bases and per-user enabled lists; treat legacy share links/runtime credentials as requiring reauthorization/reissue.
6. Rebuild Resource Hub as a query projection; migrate event history only with its retention and privacy policy.
7. Import skills as inert, unpublished package records until checksum/license/security review is complete.
8. Import sales training samples and distillations with lineage; require review before publishing or activating playbooks.
9. Import question bank, exam snapshots, assignments and attempts preserving exact historical grading basis.
10. Run tenant/team/permission shadow checks before enabling Agent retrieval and Resource Hub reveal.
11. Enable extraction, publishing, activation and exam scheduling only after outbox, audit and recovery workers are operational.

## 12. Acceptance tests

### Knowledge and Agent context
- Cross-tenant and cross-team documents never appear in list, search, recommendation or Agent prompt context.
- Missing permission code excludes the document from retrieval even if the document is published.
- Unpublished knowledge is visible only to owner/authorized manager and is never included in normal Agent context.
- Editing a published document returns it to review and clears publication metadata.
- System-file knowledge cannot be edited or archived through tenant-managed routes.
- Archived knowledge is excluded from Resource Hub and Agent retrieval.

### Memory
- Personal memory is owner-only.
- Customer memory is rechecked against current customer visibility at every retrieval.
- Team/company memory creation and activation require the appropriate manager permission.
- Proposed memory is never retrieved as active context.
- Expired active memory is excluded; expiry worker records transition/audit.
- Deletion and archive have distinct retention/audit semantics.

### Training and reply runtime
- Extraction alone never publishes.
- Pending/rejected/no-provenance candidates cannot publish.
- Candidate publish is idempotent across retry and stores external entry ID.
- Partial publish failure is reconciled per candidate; no false published status.
- Revocation archives the external entry and is auditable.
- Enabled-base synchronization drift is visible and retryable.
- GPL Communication service remains a separate deployment/license boundary.
- Any customer-facing publication requires explicit approval and frozen content hash.

### Resource Hub and skills
- Catalog/search payloads never include raw external URL, share code or private file key.
- Reveal rechecks source access and hides not-found vs unauthorized.
- Archived/unpublished resource cannot be revealed from stale recommendation IDs.
- Skill download requires current permission and published status; checksum/license are verified before activation.
- Feedback affects ranking only, never authorization.

### Exams
- Examinee cannot read another user's assignment, answers or result.
- Exam start checks assignment and time window.
- Published snapshot, not mutable question bank, is the grading basis.
- Concurrent submissions cannot exceed max attempts or double-grade.
- Auto-submit is deterministic and audited.
- Close/delete previews exact impact and requires explicit confirmation.

## 13. Gaps and verification limits

- Several source domains still mutate the shared in-memory store and call `store.persist()`; target must use durable transactions and append-only events where lifecycle or evidence matters.
- Knowledge asset delete is destructive at the record layer; order references are displayed but the complete delete dependency guard was not proven in this pass.
- Resource Hub event recording has asynchronous/best-effort call sites; target should use a durable outbox for analytics needed for governance.
- KB candidate publish performs external runtime calls and then records CRM state; a crash between those operations can create uncertain external outcome. Target needs reconciliation by idempotency/fingerprint.
- The knowledge-base enabled-list push is an external sync; source returns sync status but durable retry/version reconciliation needs verification.
- The exam snapshot/republish behavior around existing submitted attempts is nuanced; target must make snapshot revision policy explicit and test it.
- Full sales training worker internals, Agent tool execution, skill package execution sandbox and every knowledge retrieval caller remain separate follow-up audits.
- No NocoBase generator, build, test, data migration or external runtime integration was executed in this pass.

## 14. Implementation status

This pass records source behavior and target design only. No NocoBase runtime knowledge, memory, resource, training or exam module is claimed implemented.
