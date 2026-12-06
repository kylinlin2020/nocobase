# IAM, Organization, Permission and Data Isolation Audit — Pass 13

Source revision: `huangguojia/GoodJob@23b744551c52625e1dbc9e71b782f94de8c199eb`  
Target: NocoBase 3 application on `feat/v3-goodjob-crm-migration`  
Scope: tenant identity, memberships, organization hierarchy, roles, permission catalog, data scopes, temporary grants, authorization revisions, audit, platform operations and approval identity.

This is an evidence-based source audit and target architecture. It does not claim that NocoBase authorization policies, collections, routes or UI have been implemented, nor that builds/tests were run.

## 1. Source files inspected

- `backend/src/iam/iam-foundation.ts` — permission catalog, legacy role mapping and IAM DDL.
- `backend/src/iam/iam-capabilities.ts` — effective capability snapshot and legacy compatibility behavior.
- `backend/src/iam/iam-management-service.ts` — tenant selection, management authorization, delegation bounds, membership/role/grant mutations, authorization revisions and audit transaction.
- `backend/src/auth.ts` — authentication refresh, membership validation, capability loading, permission/scope helpers.
- `backend/src/routes/iam.ts` — IAM, platform operations, support access, approvals and legacy account routes.
- `backend/src/iam/approval-service.ts` — membership resolution and approval task identity.
- `frontend/src/modules/models.ts` and `frontend/src/modules/access-control.ts` — role/scope view contracts and UI guidance.

## 2. Identity and tenancy are not a single teamId field

### Observed model

GoodJob has a tenant/company authorization foundation:

- `tenants`: company lifecycle (trial/active/suspended/closed), plan, seat limit, locale/timezone and global `authz_revision`.
- `tenant_memberships`: user-to-tenant membership, active/invited/suspended/left status, employee/title, primary org unit and per-membership authorization version.
- `organization_units`: tenant-scoped company/department/team/unassigned hierarchy, parent/path/depth, status and version.
- `organization_memberships`: primary and secondary member-to-org-unit relations, leader flag and validity interval.
- `users.team_id` is the legacy tenant pointer; `users.role` remains a legacy compatibility field and is not the full effective permission model.
- A user may have platform operator identity separately from tenant membership. Platform permissions are in their own role/assignment/catalog tables; they must not be treated as tenant administrator permissions.

Memberships and organization relations are tenant-bound by composite foreign keys. A disabled/left membership or suspended/closed tenant must not be treated as an active tenant principal.

### Migration decision

Represent tenant/company, user, tenant membership, organization unit, organization membership and platform operator as separate concepts. Do not infer tenant membership from a submitted `teamId`, role label or client-side filter. The authenticated principal determines tenant and membership context.

## 3. Permission catalog and scope semantics

### Permission catalog

GoodJob defines permissions as stable codes with module, label, risk level and supported scopes. The catalog covers dashboard, lead, customer, supplier, packaging, deal, reporting, daily report, reminder, messages, documents, commission, prospecting, communication, Agent, integration, training, product, shipment, order, approvals, members, organization, roles, permission assignment, audit and system settings.

Risk levels are `normal`, `sensitive`, `high` and `critical`. Permission definitions restrict which scope modes are legal for each permission. High-risk actions include deletion/export, role and member management, integration actions, approvals, document approval, commission management and system/database maintenance.

### Scope modes

The source catalog defines:

- `self`: records owned by the current member.
- `org_unit`: current organization unit.
- `org_subtree`: current organization and descendants.
- `tenant`: all authorized data in the current company.
- `public_pool`: explicitly shared company pool.
- `assigned_set`: present in the binding schema/check constraint; its runtime resolver and complete semantics require further route-level tracing before parity is claimed.

The scope coverage helper is not a simple numeric rank. Tenant covers narrower scopes; org_subtree covers self/org_unit/org_subtree; org_unit covers self/org_unit; public_pool is only covered by public_pool (not by tenant in the helper's explicit public-pool branch). Do not implement scope inheritance as a naive enum sort.

Frontend guidance also distinguishes business data from personal todos/memos. It describes salesperson self data, manager team data, admin team data plus account administration, and super-admin/global scope. Personal todo/memo ownership remains self-scoped even where business data scope is wider.

### Migration decision

Preserve permission codes and supported scope sets as a versioned catalog. A NocoBase role grants capabilities; it does not by itself determine row visibility. A separate server-side data-scope policy must calculate allowed records for each permission and resource.

## 4. Legacy roles and compatibility mode

### Observed behavior

Legacy roles are `sales`, `manager`, `admin`, `super_admin`. The foundation maps sales/manager/admin to default permission scopes. Protected baseline role templates cannot have baseline permissions removed or narrowed; admins can clone a protected role and customize the copy.

When an actor has an IAM permission snapshot, `hasIamPermission` and `hasIamScope` use that snapshot. Without one, the code falls back to `legacyPermissionScope` for sales/manager/admin. A super-admin without a platform identity does not automatically receive tenant permissions through that fallback. Legacy compatibility snapshots and IAM snapshots have distinct source/revision identifiers.

This dual-mode behavior is a migration bridge, not a desirable permanent state. A naive migration that gives every legacy admin an unrestricted NocoBase administrator role would widen access and conflate platform and tenant administration.

### Migration requirements

1. Import legacy roles as protected baseline role templates, then migrate explicit IAM roles/bindings where available.
2. Keep a compatibility resolver only during a measured migration window; record which users still rely on it.
3. Do not auto-upgrade a legacy super_admin to a platform operator without verified platform-operator identity and platform role assignment.
4. Validate the resulting effective permission snapshot for each member before switching that member to IAM-only enforcement.
5. After parity and rollback windows expire, disable legacy fallback deliberately and audit the cutover.

## 5. Roles, assignments and temporary grants

### Observed tables and invariants

- `permissions`: global permission catalog and legal scope modes.
- `roles`: tenant-specific roles, protected flag, draft/active/disabled status and version.
- `role_permission_bindings`: tenant/role/permission/scope plus optional scope config and field/condition policy references.
- `member_role_assignments`: tenant membership to role, optional organization anchor, validity dates, status and grant/revoke metadata. A member can have multiple roles.
- `member_permission_grants`: direct temporary permission grant with scope, mandatory expiry, reason/ticket and grant/revoke actors.
- `authorization_revisions`: global tenant revision and per-membership revision.
- `authorization_audit_events`: actor, tenant, target, action, before/after summaries, impact, reason, ticket, request ID, hashed session/IP, result and timestamp.

Role binding changes are checked against the actor's own effective permissions. A user cannot delegate permissions/scopes they do not hold. Protected role baselines are enforced. Temporary grants are limited to a future expiry within 90 days. Role disable is blocked while active assignments exist. Member role replacement requires at least one active role and validates all roles belong to the same tenant.

### Transaction behavior

IAM mutations use a MySQL transaction. Mutations, affected member/tenant authorization revision bumps, and audit event insert commit together. Membership changes increment membership auth version; tenant-level changes increment tenant authz revision. Deadlock retries are bounded (up to two retries in the inspected service).

### Migration requirements

- Preserve role assignment as many-to-many; do not reduce to one role column.
- Preserve effective scope per permission, including optional scope configuration and organization anchor.
- Model temporary grants with expiry/revocation and reason; expired grants must stop authorizing without requiring a manual cleanup job.
- Maintain tenant and member authorization revisions. Cache invalidation must be deterministic and immediate enough that revoked access does not persist in stale sessions.
- Audit every grant/revoke, role edit/disable, member status/org change and high-risk operation. Store immutable before/after summaries and reason/ticket.
- Protect baseline roles from accidental removal; allow safe cloned custom roles.
- Treat field/condition policy references as a separate capability requiring audit; their full runtime enforcement is not fully established in this pass.

## 6. Authentication and effective capability resolution

### Observed behavior

- `requireAuth` validates the session token and reloads account state; comments and code indicate account status, expiry and `authVersion` changes invalidate existing sessions.
- It validates IAM session/membership when the store exposes the validator, then loads the current IAM capability snapshot.
- IAM snapshot resolution checks active tenant membership and tenant lifecycle. If membership is inactive or tenant unavailable, it returns an empty permission set.
- Effective permissions are the union of active role bindings and active, unexpired member grants.
- Snapshot revision combines tenant authorization revision and membership authorization version. Platform identity uses a distinct platform permission snapshot.
- The `/api/iam/capabilities` route sets `Cache-Control: no-store`.
- The source has both IAM-aware permission helpers and legacy compatibility fallback. Every migrated endpoint must use the same centralized authorization policy rather than independently trusting role strings.

### Migration requirements

1. NocoBase authentication identifies user; an app-owned tenant context resolver validates active membership and active tenant for each request.
2. Compute effective permissions from active roles + valid temporary grants; never accept permissions, scope, tenant, owner or membership IDs from the client as authority.
3. Enforce revocation through revision/version checks and cache invalidation. Sensitive mutations and exports should revalidate current authorization immediately before execution.
4. Keep platform operator authentication/authorization isolated from tenant CRM roles.
5. Set no-store for capability/admin/audit responses; do not leak permission snapshots in public caches.
6. Session invalidation on password reset, member suspension/leave, tenant suspension and role/grant revocation must be explicit and tested.

## 7. Organization hierarchy and scope evaluation

The organization model supports a tenant root, departments/teams and unassigned organization unit, hierarchical path/depth, primary/secondary membership relations, leaders and effective date intervals. Approval resolution uses organization membership and leader flags to identify requester managers; role-in-tenant and permission-holder approver strategies use active tenant assignments.

Target scope evaluation must be based on the current membership and valid organization relations at query time (or a safely versioned snapshot). A member's primary/secondary unit changes must invalidate scope caches. Descendant traversal must be tenant-bound and cycle-safe. A manager's access should not silently extend to sibling units or the entire tenant.

Data scopes are resource-specific: customer/lead/deal/order/shipment/document/prospect and communication records may have different owner/team/relationship rules. Personal todos, private integration credentials, private files and private mailbox records must not become team-wide simply because the member has an org_subtree or tenant grant for CRM reads.

## 8. Platform operations and support access are separate security domain

The IAM foundation has separate `platform_operators`, `platform_roles`, `platform_role_permissions`, `platform_operator_role_assignments`, platform audit, tenant lifecycle events, support access requests and support sessions.

Support access is an explicit, time-bounded process: request specifies tenant, ticket, reason, limited permission codes and 1–60 minute duration; a separate approval is required before a support session. Session is revocable/expiring and access is counted/audited. Platform actions are permission checked against platform role assignments.

Migration must not expose support sessions as ordinary tenant role grants. Any cross-tenant support access must be explicit, ticketed, approved, time-limited, restricted to the requested permission set and audited; ordinary CRM admins must never obtain cross-tenant data access.

## 9. IAM management API surface

The inspected `backend/src/routes/iam.ts` exposes:

- `GET /api/iam/capabilities`
- `GET /api/v1/members`, member/organization/role/permission/audit management routes under `/api/v1` (full route list is in the route file and should be retained in the final API inventory)
- platform routes under `/api/platform/v1` for tenants, bootstrap admin, tenant suspend/restore, operators, support requests/sessions and audit/health
- approval workflow/instance/task routes under `/api/v1/approval-*`
- legacy `/api/accounts` create/generate/password/expiry/disable/delete routes remain alongside the IAM foundation.

The route layer passes actor identity to services; service layer performs tenant selection and permission checks. IAM mutation context includes request correlation ID, IP, reason and ticket. Do not copy legacy account endpoints as a parallel permission system once the IAM member lifecycle is authoritative.

## 10. Member deletion and business-reference protection

The IAM management service explicitly counts business references before physically deleting a member because several source columns (e.g. file owner and order event operator) are ordinary strings without foreign-key protection. Deletion is blocked when the member has pending approval tasks, is a platform operator, is the current actor, is the last company admin, or still owns protected prospect work. Confirmation requires the member's exact name. When business references remain, the service must preserve the identity/history rather than leave dangling attribution.

Target policy: suspend/leave and revoke access first; reassign owned work through explicit audited transfer commands; retain historical actor identity. Physical deletion is only for an account with no protected references and after a dependency review. Never cascade-delete CRM, trade, file, integration or audit records merely because a user account is removed.

## 11. NocoBase 3 target architecture

Use NocoBase authentication and authorization as the framework integration point, but implement GoodJob's richer semantics in app-owned services/policies. Do not assume built-in role ACL alone expresses dynamic organization-tree scopes, public-pool access, temporary direct grants, delegation bounds, platform support sessions and revision-based revocation.

### Collections (provisional)

| Collection | Purpose |
| --- | --- |
| `iam_tenants` | Tenant/company lifecycle and authorization revision |
| `iam_memberships` | User membership, status, primary org, membership auth version |
| `iam_org_units` | Tenant organization tree/path/depth/version |
| `iam_org_memberships` | Primary/secondary org relations, leader and validity interval |
| `iam_permissions` | Versioned permission catalog and legal scope modes |
| `iam_roles` | Tenant roles, protected template, status and version |
| `iam_role_permission_bindings` | Role permissions with scope and optional policy config |
| `iam_member_role_assignments` | Multi-role membership assignments, anchor and validity |
| `iam_member_permission_grants` | Expiring direct grants and revocation |
| `iam_authorization_revisions` | Tenant/member revocation versions |
| `iam_authorization_audit_events` | Immutable authorization audit |
| `iam_platform_operators` / `iam_platform_roles` | Isolated platform identities and permissions |
| `iam_support_access_requests` / `iam_support_sessions` | Ticketed, approved and time-bounded support |
| `iam_scope_policy_versions` | Versioned resource-specific scope rules and rollout status |

### Services / policy entry points

- `TenantContextService.resolveActiveMembership`
- `IamCapabilityService.snapshot` / `.assertPermission`
- `DataScopePolicy.resolve(resource, permission, actor)`
- `OrganizationScopeService.getDescendantUnits`
- `RoleAssignmentService.assign/revoke/replace`
- `TemporaryGrantService.create/revoke/expire`
- `AuthorizationRevisionService.bump/invalidate`
- `AuthorizationAuditService.append`
- `MemberLifecycleService.suspend/leave/transferWork/reviewDelete`
- `PlatformSupportAccessService.request/approve/start/revoke`

All data queries and mutations must apply scope server-side before pagination, counts, exports, aggregates, background jobs and file access. A UI filter or NocoBase collection ACL alone is not sufficient.

## 12. Migration strategy

1. Inventory each existing GoodJob user, tenant/team, role, organization relation, active role binding and temporary grant. Preserve source IDs.
2. Create tenant and membership mappings first; resolve duplicate users/emails without merging identities automatically.
3. Import organization units parent-first; validate no cross-tenant parent references, cycles, invalid paths or depth overflow.
4. Import permission catalog and legal scope modes; verify every binding references a known permission and allowed scope.
5. Import protected legacy role templates, then custom roles and role bindings.
6. Import member role assignments and unexpired direct grants. Expired grants remain historical audit data but are not effective.
7. Generate per-member effective permission snapshots in shadow mode and compare against GoodJob's current capability snapshot.
8. Run dual authorization decision logging (allow/deny + matched scope) without dual writes. Resolve all mismatches before enforcement cutover.
9. Enable NocoBase app policy enforcement by resource/module in stages; keep rollback switch and immutable audit.
10. Remove legacy compatibility only after all users are mapped and parity checks pass.

Never import raw passwords, JWT signing secrets, active session tokens, MFA secrets or provider credentials into authorization collections. Users should reauthenticate or use the approved credential migration flow.

## 13. Acceptance tests required

### Tenant and membership
- Tenant A cannot read, list, count, export, update or infer Tenant B records by ID.
- Suspended/closed tenant and suspended/left membership receive no tenant capabilities.
- Client-supplied tenantId/teamId/ownerId cannot widen access.
- Platform operator identity does not imply tenant admin and vice versa.

### Permission and scope
- Self, org_unit, org_subtree, tenant and public_pool boundaries for each CRM resource.
- Public-pool grant does not expose privately owned records; tenant scope does not accidentally include platform resources.
- Scope inheritance follows source `scopeCovers` rules, not a numeric rank.
- Multiple role grants union correctly; removing one role does not remove permissions still granted by another.
- Temporary grants expire at the exact boundary and revocation takes effect immediately.
- Unsupported scope for a permission is rejected.
- Field/condition policies fail closed until their runtime semantics are implemented.

### Organization
- Primary/secondary memberships and effective dates.
- Reparent/move/disable organization node invalidates scope revision and cannot create cycles.
- Manager sees only allowed subtree; not siblings or unrelated teams.
- Personal todos, mailbox credentials, private files and integration secrets remain self/private scoped.

### Revocation and audit
- Password reset, member suspension, role/grant change and tenant suspension invalidate old authorization snapshots.
- Audit before/after, actor, target, reason/ticket, request ID and revision commit atomically.
- Failed mutation leaves no partial role/grant/revision changes.
- Concurrent role updates and member removal cannot leave stale capability grants.
- Member deletion blocked with pending approval tasks, active owned work or protected business references; reassignment retains original actor history.

### Platform support
- Support request is approved before session start, bounded by requested permissions and expiry, can be terminated, and all resource reads are audited.
- Tenant admin cannot access platform endpoints or another tenant through support paths.

## 14. Open risks and verification limits

- The `assigned_set` scope is accepted by schema but its complete runtime semantics were not established in this pass; treat it as unsupported in target enforcement until separately traced.
- Field/condition policy IDs exist in role bindings, but this pass did not prove every referenced policy is enforced by every read/write/export path.
- The route file has many IAM endpoints; the API inventory must be completed from the full route declarations rather than this summary list.
- Existing business routes may still combine legacy `ownerId/teamId` checks with IAM helper checks. A route-by-route audit is required to prove there are no authorization bypasses or over-broad list/count/export paths.
- This pass did not execute source tests, NocoBase builds, database migrations or penetration tests.

## 15. Implementation status

- IAM foundation, capability snapshot, management service, auth helpers, route entry points and approval membership logic inspected at the pinned source revision.
- This pass is audit/design only. No NocoBase runtime IAM implementation is claimed.
- Current GitHub connector can commit files but cannot run pnpm, official NocoBase generators or end-to-end tests. A runnable local checkout remains necessary for executable implementation and verification.
