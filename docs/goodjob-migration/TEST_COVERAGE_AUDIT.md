# GoodJob Test Coverage Inventory

Source revision: `huangguojia/GoodJob@master`. The source tree contains 239 test-code files identified by test-oriented filenames, plus two test/tooling artifacts. This is a file inventory only; no GoodJob test suite has been executed in this migration environment.

## Test distribution

| Source area | Test-code files | Main coverage areas |
| --- | ---: | --- |
| `backend` | 175 | CRM, IAM, approvals, AI/agents, prospecting, market providers, email, documents, files, orders, integrations |
| `frontend` | 10 | CRM flows, collaboration, customer pool/WhatsApp, WeCom integration, identity bootstrap and UI utilities |
| `integration-worker` | 14 | Connector contracts, OAuth, MCP, execution, webhooks, leases and provider drivers |
| `whatsapp-plugin` | 38 | Baileys/Meta, session lifecycle, message delivery, ownership/security, CRM context, training and production runtime |
| `goodjob-runner` | 1 | Runner contract/runtime behavior |
| `integration-sdk` | 1 | Connector manifest compliance |
| **Total** | **239** | **Test-code files, not test cases** |

Additional test-related paths include a backend HMAC test script and a UI test-scan HTML artifact; they are not counted as source test-code files above.

## High-value backend test groups observed

- CRM and identity: customer activity editing, contact visibility, customer intake parsing, customer intelligence, lead assignment/deletion, organization relations and strong identity/conflict review.
- Access and governance: authorization, access-control overview, custom role authorization, IAM foundation/engine/capabilities, MFA, approval service.
- AI/Agent: API contracts/policies, runtime architecture, workflow, triggers, skills, memory, turn decisions, model governance and benchmark.
- Prospecting: candidate pipeline, dedupe, contact enrichment, identity bootstrap, qualification, conversion, campaigns, runs, execution kernel, worker, scheduler, queue coordinator, provider request ledger, live events and outcome feedback.
- Trade intelligence: market opportunity facts/list, market analysis runs, trade observations and public provider adapters.
- Email/outreach: sender mailbox, inbound watcher, mail center, development email draft/sender/reply statistics, delivery security, tracking, sequences, journey and send summary.
- Trade documents/files/orders: OCR, import workflow, recognition templates, defaults, Excel workflow, quote history, order service, file storage/derivation/sharing/bundles.
- Integration/security: OAuth, webhooks, provider runtime, API token service, approval service, network/security boundaries and connector runtime.

## Test migration requirements

1. Preserve the business invariant, not necessarily the old test implementation or framework.
2. For every migrated behavior, create a NocoBase 3 unit/service test or integration test at the lowest level that exercises the real boundary.
3. For permission-sensitive behavior, include positive and negative cases across owner/team/tenant scopes and field-level restrictions.
4. For state machines, test legal and illegal transitions, stale versions/ETags, idempotent retries, cancellation and recovery.
5. For external side effects, test approval binding, duplicate webhook delivery, timeouts, ambiguous outcomes and reconciliation.
6. For data migration, test resumability, duplicate batches, malformed rows, relationships, source ID traceability and reconciliation counts.
7. Keep provider tests deterministic with fake servers/fixtures; never require production credentials in CI.
8. Preserve separate WhatsApp/Communication test and release boundaries where licensing/runtime separation requires them.

## Validation status

- [x] Enumerated source test-code paths and grouped them by runtime.
- [ ] Link each test file to the feature inventory and source module.
- [ ] Identify tests that currently fail, are skipped, flaky or require external services.
- [ ] Build the NocoBase 3 test plan and parity coverage map.
- [ ] Run scoped NocoBase plugin/app checks in a working checkout.
- [ ] Run integration and end-to-end tests against the generated application.

**Important:** GitHub source inspection does not execute tests. No test is reported as passing until it has actually run and its result is recorded.
