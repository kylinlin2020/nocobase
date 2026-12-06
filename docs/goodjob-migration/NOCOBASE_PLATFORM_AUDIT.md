# NocoBase 3 Platform Capability Audit

Target repository: `kylinlin2020/nocobase`, base ref `v3` at `a5b0f1d797ab9b5559816f2dfc8a661d188a48d2`. This document checks the local Default App Template rather than assuming every framework capability is enabled in a generated application.

## 1. Default App Template baseline

The repository's `packages/templates/app-template-default/package.json` identifies:
- Template package: `@nocobase/app-template-default`
- Template version: `2.0.0-beta.11`
- Node engine: `>=24.0.0`
- Package manager: `pnpm@11.28.5`
- Database drivers declared in the template: MySQL, PostgreSQL, SQLite, MSSQL and Oracle packages.

The template's actual runtime plugin registration is controlled by:
- `packages/templates/app-template-default/server/plugins.ts`
- `packages/templates/app-template-default/client/plugins.ts`

A dependency appearing in `package.json` does not mean it is enabled. A plugin must be imported and registered in the application plugin arrays.

## 2. Default template capabilities confirmed enabled

| Capability | Default template registration | Migration use |
| --- | --- | --- |
| Authentication | Server + Client | Replaces GoodJob parallel login/session foundation |
| Authorization | Server + Client | Roles, permissions and application permission catalog |
| Default access / sharing / restriction rules | Server + Client | Foundation for data scopes and sharing policies |
| Users | Server + Client | User lifecycle and account management |
| API keys | Server + Client | Scoped service credentials where appropriate |
| Files | Server + Client | Binary storage and file primitives |
| Notifications / in-app notifications / providers | Server + Client | User notifications and delivery provider integration |
| Scheduler | Server + Client | Scheduled reminders and recurring jobs |
| Mail | Server + Client | Mailbox and email infrastructure; default UI routes are disabled in the template and must be explicitly configured |
| Agents | Server + Client | Agent panel, conversations and AI model/runner integration |
| Message broker | Server | Background/realtime messaging infrastructure |
| Concurrency | Server | Concurrency primitives |
| Foundation / i18n / database explorer | Server + Client | Platform foundation and administration |

These are strong reuse candidates, but GoodJob-specific data scopes, workflow semantics, customer context and outbound approval gates still require explicit app-level mapping.

## 3. Optional or separately licensed capabilities

### Knowledge

The default template package declares `@nocobase/app-plugin-knowledge` as a development dependency, but the inspected default `server/plugins.ts` and `client/plugins.ts` do not register it. It is therefore not enabled by default. If its contracts satisfy GoodJob's resource hub/knowledge needs, explicitly add and configure it in both server and client registration, then test its permission and search behavior. GoodJob-specific exams, vocabulary, training and review policy remain app-owned.

### Approval

The official NocoBase capability documentation states that multi-stage Approval uses the Pro plugin `@nocobase/app-plugin-approval` and requires authorization plus a compatible version. The inspected open-source source workspace does not contain that plugin package under `packages/plugins`; approval UI components and documentation exist, but those do not imply the Pro server plugin is available.

Migration strategy:
- If the deployment has an authorized compatible Pro license/package, evaluate the Approval plugin for multi-stage approval and map GoodJob workflows to its public contracts.
- Otherwise, implement GoodJob approval semantics as an app-local domain service/collection model using NocoBase authentication, authorization, transactions, notifications and scheduled work. Use NocoBase Workflows only for simple single-person confirmation; do not assume it replaces GoodJob's multi-stage approval engine.

The target must preserve immutable rule versions, task assignment, delegation, return/re-entry, frozen submitted parameters, reviewer decisions, audit evidence, outbox execution and unknown-outcome reconciliation.

## 4. Database and deployment implications

- The default template declares both MySQL and PostgreSQL database drivers. GoodJob's production persistence path is MySQL. MySQL is the lowest-risk first target for preserving source SQL behavior, while PostgreSQL remains a valid option after conversion tests.
- The target dialect is not selected yet. The first migration rehearsal should use a disposable database and compare MySQL-specific JSON, date/time, decimal, index and transaction behavior.
- Template configuration exposes secret key rotation, initial admin provisioning, API limits, audit and realtime broker configuration. Use these rather than inventing a parallel configuration system.
- The template's Node requirement is 24 or later; do not use the older Node 20 requirement found in the GoodJob WhatsApp service documentation as the NocoBase app runtime requirement.

## 5. Generator and plugin workflow

The source repository provides:
- App generator package: `packages/tools/create-app`; documented command `pnpm create @nocobase/app <directory> --template=<template>`.
- Plugin generator package: `packages/tools/create-plugin`; in a NocoBase source checkout, `pnpm plugin:create` preserves the framework's `packages/plugins/` source-workspace layout.
- For plugins local to the generated GoodJob application, use the App-local `@nocobase/create-plugin` generator from the app root; do not place app-owned plugins in the framework's global `packages/plugins/` directory.

The migration app should be created from the local Default template under `packages/apps/goodjob`. Its app-local plugins belong under `packages/apps/goodjob/packages/`. Do not manually imitate generator output.

## 6. Platform acceptance checks

- [x] Read Default App Template package manifest and actual server/client plugin registration.
- [x] Confirm template engine/package-manager requirements and database drivers.
- [x] Confirm Knowledge is a dependency but not enabled by default.
- [x] Confirm Approval multi-stage capability requires the Pro plugin.
- [ ] Confirm exact app-generator behavior against this checked-out template using a runnable workspace.
- [ ] Generate app and verify its plugin manifest and server/client runtime.
- [ ] Validate NocoBase data scopes against GoodJob team/owner/tenant policy.
- [ ] Validate mail, agents, files, notifications and scheduler with real app configuration.
- [ ] Decide Approval Pro vs app-owned approval engine before implementing approval migrations.
