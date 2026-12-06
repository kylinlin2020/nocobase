# GoodJob Domain Model Inventory

Source: `backend/src/types.ts` at `huangguojia/GoodJob@master`. The file contains **228 exported interfaces and 126 exported type declarations**. These are application domain contracts, not a one-to-one count of database tables or NocoBase collections. The migration must preserve the meaningful domain distinctions and state types.

## Domain groups observed

### Identity and CRM

Representative models:
- `User`, `SessionUser`, `CompanyProfile`, `Customer`, `CustomerOwnershipEvent`, `CustomerActivity`, `CustomerAcquisitionSourceEvent`, `CustomerIntelligenceSuggestion`.
- `Lead`, `LeadSourceEvent`, `LeadActivity`.
- `Organization`, `OrganizationIdentityClaim`, `OrganizationAcceptedIdentifier`, `OrganizationIdentityResolution`, `OrganizationSourceBinding`, `OrganizationIdentityConflict`, `OrganizationIdentityConflictReview`, `OrganizationCanonicalMapping`, `OrganizationAliasFact`, `OrganizationRelationFact`, `OrganizationIdentityEvent`.

Key state contracts include customer grade/lifecycle, lead status/source/activity types, organization identity claim/identifier/resolution/relation kinds and source authority.

### Prospect intelligence and acquisition

Representative models:
- Campaigns, immutable campaign versions/events, strategies/events/schedules, search runs, super-search missions/rounds/events and run shards/events.
- Execution kernel state, checkpoints, leases, attempts, throttle buckets, source positions, pages and execution events.
- Provider request ledger, dispatch, attempt binding, request event and accounting evidence.
- Raw source batches/records/hits, candidate processing, tenant prospect coverage, evidence, qualification revisions/checkpoints, ICP policy/assessment snapshots, contact enrichment, contact channels, verification snapshots, suppression events and contactability decisions.
- Market trade observations and market opportunity evidence, metrics, batches, snapshots and calculation events.

Important state types include campaign/strategy/schedule/run/shard/super-search statuses, lease and attempt states, provider request/dispatch/settlement states, qualification stages, ICP dimensions and contactability/suppression decisions.

### Sales and customer operations

Representative models:
- `Deal`, `DealItem`, `DealEvent`, `DealRecommendation`, `AcquisitionOutcomeFeedback`, `ProspectStrategySuggestion`.
- `Todo`, `PlanTask`, `PlanTemplate`, `Reminder`.
- `Order`, `OrderItem`, `OrderEvent`, `OrderFile`, `Shipment`, `ShipmentItem`, `TrackingEvent`.
- `Product`, `QuoteHistoryItem`, `QuoteHistoryRecord`.

Important state types include deal event type, order status/event type, shipment status and reminder skip reason.

### Trade documents and files

Representative models:
- `TradeDocument`, `TradeDocumentItem`, `TradeDocumentPackage`, `TradeDocumentTemplateData`, `TradeDocumentAudit`, `TradeDocumentSendRecord`, `TradeDocumentImportDraft`, `TradeDocumentImportAnalysis`, `TradeDocumentImportEvidence`, `TradeDocumentRecognitionTemplate`, `TradeDocumentRecognitionTemplateSnapshot`, `TradeDocumentRecognitionFieldRule`, `CustomsDocument`, `DocumentLetterhead`, `DocumentStamp`, `DocumentSignature`, `DocumentDefaultProfile`.
- `ImportExportJob`, `OcrJob`, `LogEntry`.

These models distinguish recognition drafts, evidence, revisions, approvals/audit and send records. They must not be collapsed into a generic attachment record.

### AI agents and knowledge

Representative models:
- `AgentJob`, `AgentJobIdempotencyAlias`, `AgentRunRecord`, `AgentRunStepRecord`, `AgentRunEventRecord`, `AgentMissionCheckpointRecord`.
- `AgentMemoryRecord`, `AgentKnowledgeDocument`, `AgentTriggerRuleRecord`, `AgentTriggerEventRecord`, `AgentModelCallRecord`, `AgentEvaluationRunRecord`.
- `OutreachSequence`, `CustomerMaintenanceWatch`, `SalesDistillation`, `SalesTrainingRun`, `SalesPlaybookActivation`.
- `KnowledgeAsset`, `SkillResource`, `Exam`, `ExamQuestion`, `ExamQuestionLink`, `ExamAssignment`, `ExamSnapshot`, `ExamAttempt`.

Important state types include agent risk, step/run status, memory scope/status, knowledge trust/status, trigger mode/status, outreach sequence status and training maturity/status.

### Communication, integration and collaboration

Representative models:
- `SenderMailbox`, `OutboundEmailLog`, `WhatsAppMessage`, `WhatsAppBinding`, `WecomMessage`, `WecomCommandEndpoint`, `WecomMemberBinding`, `WecomCommandReceipt`.
- `InternalMessage`, `DailyReport`, `DailyReportComment`, `ProblemItem`, `Memo`, `Competitor`, `Peer`, `CaseStudy`.

Integration-specific domain contracts are also defined in the `backend/src/integrations/` and `integration-sdk/` areas and need a separate type/API audit.

### Commission and finance-adjacent sales records

Representative models:
- `CommissionProduct`, `CommissionRule`, `MonthlySalesRecord`, `SalesRecordAudit`, `CommissionCalculation`, `CommissionItem`, `CommissionExport`.

Important state types include commission rule, record and calculation statuses.

## Modeling implications for NocoBase 3

1. Preserve domain entities and state machines; do not map every interface to a collection. Some interfaces are snapshots, commands, projections, provider payloads or event records.
2. Keep canonical CRM entities separate from prospect evidence and candidate records.
3. Model line items and event histories as related collections where they have independent lifecycle or query needs.
4. Use explicit snapshot collections for immutable campaign versions, policy snapshots, approval snapshots and generated documents.
5. Use append-only event/evidence collections for audit, provider requests, state transitions and reconciliation.
6. Keep encrypted payloads, credentials and sensitive agent job content out of ordinary list/detail UI schemas.
7. Use NocoBase built-in user/role/permission concepts where equivalent; only preserve GoodJob-specific domain contracts that are not provided by the platform.
8. Avoid translating every legacy enum into an unbounded text field; use validated state unions and guarded transitions in domain services.

## Next audit tasks

- [x] Count and classify exported domain contracts.
- [ ] Trace every persisted interface to its source repository/table and API endpoints.
- [ ] Identify interfaces that are transient command/input/output contracts versus persisted entities.
- [ ] Define NocoBase collection and relation mapping for each persisted entity.
- [ ] Define enum/state transition validation and migration mapping.
- [ ] Create parity tests for all critical state machines.
