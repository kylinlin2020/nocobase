# GoodJob Implemented vs Deferred Scope — Initial Classification

Source references: GoodJob root `README.md`, backend route registration, frontend module inventory and selected source files at `master`. This classification is deliberately conservative. A roadmap statement in README does not prove a feature is absent from later code; a source file existing does not prove that the user-facing workflow is complete.

## Status vocabulary

- **Implemented in source** — concrete backend/frontend implementation evidence exists; detailed behavior audit may still be pending.
- **Partial / configuration-dependent** — core code exists but real provider credentials, platform setup, or operational prerequisites are required.
- **Deferred / roadmap in source docs** — source documentation explicitly defers the capability or reserves it for later.
- **Audit pending** — evidence is mixed or not yet traced end-to-end.
- **Not migrated** — no NocoBase 3 implementation exists yet.

## Initial classification

| Capability | Source evidence | Initial classification | Migration treatment |
| --- | --- | --- | --- |
| Customer CRM, lead intake, customer pools, deals and order workflow | 29 route modules, corresponding frontend modules, domain services and tests | Implemented in source | Full parity migration |
| Customer intake OCR/AI field extraction | Customer intake endpoints, Runner integration, parser and regression tests | Implemented in source with manual confirmation | Preserve draft-only and human-save gate |
| Prospecting campaigns, strategies, runs and provider ledgers | Dedicated routes, worker, runtime schema, state contracts and tests | Implemented in source; operational topology constrained | Full parity; redesign worker boundary for NocoBase |
| AI agents, jobs, skills, memory and governance | Agent routes, runner, model/runtime services and tests | Implemented in source; provider/runner-dependent | Reuse NocoBase Agents where contracts match; migrate GoodJob policies |
| Mail center and development email | Mail routes, sender mailbox, inbound watcher, tracking and UI modules | Implemented in source; provider configuration-dependent | Full parity; audit actual sync depth and consent/suppression |
| Sales outreach sequences and batch approval | Outreach routes, sequence models and tests | Implemented in source | Preserve approvals and send-state semantics |
| WeCom integration | Official API routes, connector driver, command gateway and tests | Implemented in source; enterprise configuration-dependent | Full parity and real-tenant test |
| WhatsApp Web/Baileys/Meta channels | Legacy CRM routes plus separate Communication service and tests | Implemented in source; distinct license and provider constraints | Separate service/license review |
| Microsoft 365/Google Workspace/ERPNext/EasyPost/Drive | Integration Worker drivers, OAuth, MCP, API and tests | Implemented or staged by connector; configuration-dependent | Audit each connector stage and required scopes before enabling |
| Google Gmail real-time push | README states Pub/Sub configuration is separate and directory remains planned without credentials | Partial / configuration-dependent | Preserve polling fallback; enable push only after real project validation |
| Exchange-rate data | `/api/exchange-rates/today` and exchange module | Implemented in source | Full parity |
| Customer dedupe | Duplicate detection logic and identity conflict services exist, but legacy duplicate route is not registered in `server.ts` | Audit pending | Trace active UI/API path; do not assume every duplicate helper is exposed |
| Follow-up scripts / sales playbooks | Agent sales training, sales distillation, skill resources and playbook models | Implemented in source | Full parity, with review/publish controls |
| HS code quick lookup | Root README lists it under future tool reservations; no active route/module evidence identified in first pass | Deferred / roadmap in source docs | Record as not implemented in source unless further code evidence is found |
| AI automatic customer scoring | README says it is not MVP core; source has rule-based customer health and prospect/ICP scorecards | Partial / deferred as AI core feature | Preserve existing rule/ICP scoring; do not claim autonomous AI customer scoring parity without further evidence |
| AI automatic follow-up summary | README lists automatic AI follow-up summary as temporarily deferred; Agent runtime exists for other workflows | Deferred / audit pending | Keep distinct from existing AI Agent functions; verify whether later code has implemented this exact workflow |
| Drag-and-drop fully custom workflows | README says full drag-and-drop process customization is deferred; current pipeline has guarded stages and admin settings | Deferred / partial | Preserve current stage configuration and state machine; do not invent a visual workflow designer |
| Full email deep synchronization | README describes deep mailbox synchronization as phase two; source now has mailbox, inbound watcher and mail-center sync endpoints | Audit pending / partial | Trace actual provider sync, folder coverage, cursor recovery and attachment behavior before marking complete |
| Predictive sales forecasting model | README says reports should be layered and predictive modeling is later | Deferred / roadmap | Migrate existing reports and forecasts; keep predictive model as separate scope |
| Multi-process horizontal scaling for prospect workers | README explicitly states the production Store remains single-backend-instance constrained for some global candidate/provider/worker paths | Known operational constraint | Do not enable multi-instance workers until shared atomic coordination and fencing tests pass |

## Migration completeness rule

The NocoBase project will have two distinct scope lists:

1. **Source parity scope:** every feature actually implemented in GoodJob, including implemented capabilities that were not part of the original MVP.
2. **Roadmap backlog:** features explicitly deferred or not implemented in GoodJob source.

A roadmap item is not silently promoted to “migrated” because a similarly named NocoBase plugin exists. A partially implemented provider is not reported as production-ready until real credentials, webhook/OAuth setup, scopes, rate limits and end-to-end behavior are validated.

## Remaining classification work

- [ ] Audit every frontend route/page and navigation entry against active backend routes.
- [ ] Verify duplicate detection active paths and whether `duplicates.ts` is intentionally unregistered.
- [ ] Verify exact mail synchronization depth, attachment sync and reply threading.
- [ ] Verify whether customer AI scoring and automatic follow-up summary have later implementation paths.
- [ ] Verify every Integration Worker driver stage against provider manifests and tests.
- [ ] Mark every feature as implemented, partial, deferred or not in source with a source-path/test reference.
