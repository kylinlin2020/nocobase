# GoodJob Data Migration Plan

Status: **Migration design draft.** No source database or file store has been exported or imported. This plan defines the safe sequence and validation gates.

## 1. Source systems and scope

The source GoodJob backend is a TypeScript/Express application with a MySQL persistence path. Its schema is split across:
- Static baseline SQL: `backend/schema.mysql.sql` (132 distinct table names).
- Runtime schema/migration logic: `backend/src/mysql-store.ts` (130 distinct named table-creation targets in the inspected file).
- Dedicated repositories and services that create or evolve additional schemas.
- File storage and document assets outside ordinary CRM row fields.
- Separate Integration Worker and WhatsApp Communication persistence.

The first two SQL sources contain 182 distinct table names in their union, but this is not yet a final count of every source table. Before migration execution, inventory all dedicated repository DDL and inspect the actual production database's `information_schema`.

## 2. Migration invariants

1. Never run a destructive migration against the source database.
2. Use a consistent source snapshot and record the source database version, GoodJob commit SHA, schema version, export time and timezone.
3. Preserve source primary keys as immutable external identifiers in a migration mapping table; use NocoBase-generated primary keys for new records.
4. Every import batch is idempotent and resumable. Re-running a batch must not create duplicates or overwrite newer destination changes.
5. Preserve source timestamps and original timezone semantics; normalize to UTC only with a recorded conversion rule.
6. Preserve currency codes and decimal precision; never infer a currency or exchange rate.
7. Preserve source provenance, approval evidence, audit history, soft-delete state and file hashes.
8. Do not migrate demo credentials, plaintext secrets, active OAuth tokens or WhatsApp session material.
9. Do not activate external providers or outbound workflows as a side effect of data import.
10. Quarantine ambiguous or invalid relationships; never silently attach a record to the wrong customer, organization or owner.

## 3. Migration staging model

Create application-owned migration support collections:

- `gj_migration_batches`: source system, source revision, source schema fingerprint, batch type, status, counters, timestamps, actor and validation report reference.
- `gj_migration_id_map`: source entity type, source ID, destination entity type/ID, batch ID, source checksum and import status. Enforce uniqueness on source system + entity type + source ID.
- `gj_migration_row_errors`: source entity, source ID, error code, field, redacted details, resolution status and reviewer.
- `gj_migration_reconciliation`: source/destination counts, sums, relationship counts, hash mismatches, duplicate clusters and validation result.
- `gj_migration_file_map`: source file ID/path/hash/size/MIME, destination NocoBase file ID, copy status and integrity result.

Keep these collections permission-restricted to migration administrators and remove or archive sensitive raw staging payloads after the retention window.

## 4. Recommended import order

| Order | Data group | Source examples | Destination group | Validation |
| ---: | --- | --- | --- | --- |
| 1 | Reference/configuration | company profile, products, provider catalog, document defaults | Platform + Trade + Integrations | Unique keys, valid enums, config secrets excluded |
| 2 | Users and teams | users, team IDs, roles/memberships | NocoBase Users/Authorization | User identity, role mapping, team scopes; force password reset |
| 3 | Organization identity | organizations, identifiers, aliases, source bindings, relations, conflicts | Core identity | Strong identifier uniqueness, source provenance, conflict references |
| 4 | CRM records | customers, leads, source events, activities, ownership history | Core CRM | Owner/team references, duplicate clusters, deleted/archived state |
| 5 | Sales | deals, line items, events, quote history, todos, reminders, plans | Sales | Customer links, amounts/currencies, stage history, due dates |
| 6 | Orders and fulfillment | orders, items, events, files, shipments, tracking | Trade | Deal/customer links, order numbers, quantities, status sequence |
| 7 | Trade documents | documents, revisions, imports, recognition templates, audit/send records | Trade | Revision integrity, customer/deal/order links, file references |
| 8 | Files and knowledge | file metadata, versions, assets, skill resources, vocabulary | Files + Learning | SHA-256, size/MIME, access policy, source URL, version |
| 9 | Training and commission | exams/questions/assignments/attempts, commission rules/records/calculations | Learning + Sales | Score reproducibility, rule validity, locked periods |
| 10 | Prospecting and market intelligence | campaigns, versions, strategies, runs, leases, ledgers, evidence, observations | Prospecting | Referential integrity, idempotency keys, run state, provider cost evidence |
| 11 | Agent and collaboration history | jobs, runs, steps, events, memories, daily reports, messages | AI + Collaboration | Payload redaction, owner/team scopes, checkpoint hashes |
| 12 | Integration configuration | provider metadata, connection metadata, webhook configs | Integrations | Reconnect OAuth/API credentials; never import live secrets |
| 13 | Communication history | WhatsApp/WeCom metadata and message history | Communication adapters | Privacy, consent, ownership, service boundary and license review |

Importing prospecting execution state is a special decision: historical runs and evidence may be migrated read-only, while active leases/worker claims should be invalidated and recreated as stopped/recoverable states. Never resume a source worker lease inside the new application.

## 5. Transformation rules

- **Users:** map source users to NocoBase users by verified email/identity; disable demo accounts; do not copy demo passwords; require invitation/password reset; invalidate sessions.
- **Teams/roles:** map source team identifiers to explicit NocoBase organization/team scopes. Do not translate GoodJob `admin` into global superuser without reviewing privileges.
- **Customers:** preserve the primary contact fields as they exist in the source contract; create additional contacts only if source data proves they exist. Map organization identity separately.
- **Leads:** preserve source channel/campaign/external ID and original inquiry text; keep conversion links and deleted state.
- **Deals:** import line items, amount, currency, stage and event history. Recalculate derived totals and compare with source totals; do not silently replace source values.
- **Orders:** preserve both CRM system order number and company order number. Keep customer name snapshot. Preserve item amounts and status history.
- **Documents:** preserve revision number, document number, template snapshot, approval state, audit/send records and source file hash.
- **Prospecting:** preserve provider/version/request/response hashes and source evidence references; redact encrypted request/response envelopes unless the new credential boundary can safely decrypt and re-encrypt them.
- **Approvals:** preserve completed historical decisions as immutable history. Do not re-open old pending approvals automatically; route them to explicit migration review.
- **Integrations:** migrate provider definitions and non-secret configuration. Force OAuth/API token reconnection. Revalidate scopes and approved hosts.
- **Communication:** do not migrate WhatsApp session/auth-state secrets. Message history requires a separate privacy, retention and service-boundary decision.

## 6. Reconciliation and acceptance

Each entity group must pass:

- Source row count vs imported + quarantined + intentionally excluded counts.
- Distinct source ID mapping count and no duplicate mapping.
- Required-field/nullability and enum validation.
- Relationship integrity for every foreign/business reference.
- Financial totals by currency and period.
- Event-history counts and state transition consistency.
- File count, size and SHA-256 integrity.
- Permission-scope checks with representative owner/team/tenant users.
- Repeat-import test proving idempotency.
- Failure/restart test proving batch resumability.
- No source secrets, demo passwords, OAuth refresh tokens or WhatsApp session state in destination UI/API/logs.

A group is accepted only when reconciliation has zero unexplained differences. Known exclusions must be explicitly listed and approved.

## 7. Cutover strategy

1. Complete an initial full snapshot migration into a staging NocoBase environment.
2. Reconcile all groups and resolve quarantined identity/data conflicts.
3. Run a second delta import using updated timestamps or a source change log; confirm the source supports reliable change capture before depending on it.
4. Freeze source writes during final cutover or use a proven delta/capture mechanism.
5. Verify NocoBase login, record scopes, critical workflows, documents, reports and external provider reconnection.
6. Keep the source system read-only and retain rollback access until business acceptance.
7. Do not delete or overwrite source data as part of cutover.

## 8. Open prerequisites

- Production database snapshot and actual `information_schema` inventory.
- Complete runtime DDL inventory across all repositories and worker services.
- Source file-store root, object storage configuration and retention policy.
- User/role/team mapping and approved destination admin provisioning.
- Target NocoBase database dialect and capacity decision.
- Retention/privacy decision for email, WhatsApp, WeCom and prospect evidence.
- External provider credential reauthorization plan.
