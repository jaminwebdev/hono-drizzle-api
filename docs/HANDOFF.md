# Agent handoff and remaining work

Phases through 23 are complete. Phase 24 is next when requested. This is the single starting point and active roadmap. Update its status and phase evidence as work progresses; do not create parallel handoffs or duplicate todo lists in session documents.

## Start here

1. Read [AGENTS.md](../AGENTS.md) for coding and writing instructions, then [PROJECT_MAP.md](../PROJECT_MAP.md) for the code map and permanent project rules.
2. Read the requested phase below and its design references. Acceptance criteria use S1–S8 from the [original design](../sessions/001_fresh_start/SESSION.md#s1-runtime-and-code-boundaries) and R1–R12 from PROJECT_MAP. Read the relevant design sections, not every historical completion record.
3. Read the current feature code and the relevant [API](api.md) or [setup](setup.md) sections. Those guides own endpoint behavior and setup instructions.
4. Check `git status --short` before editing. Preserve the user's changes, staging choices, and commits.

The single [session record](../sessions/001_fresh_start/SESSION.md) retains completed todos, verification evidence, design rationale, and the cleanup specification. It is a reference, not another active roadmap. README remains a quick start.

## Workflow

A request to continue with an existing phase authorizes implementing it directly. Do not create another proposed design or ask for another design approval. Make routine choices, keep changes simple and limited to the requested phase, then stop for review. The user makes every Git commit and controls the development API. Do not start or stop that API.

Keep each phase within nine changed files, including tests, docs, and examples. File lists below are scope estimates; include this handoff and PROJECT_MAP updates in the actual count. Split a phase if it reaches ten files or combines separate behaviors. Do not introduce future schema fields or endpoints before their phase.

Follow the existing feature-file structure, route-level validation, and central error handling in AGENTS.md. Derive field validators from Drizzle and add only the missing API rules. Keep ownership checks, exact money strings, version checks, and atomic history writes intact. Do not restore the removed password-work concurrency cap or the redundant account PATCH preselect/transaction. Transfers remain deferred.

The user checks requests manually in Requestly; do not add Playwright or browser automation. Use its cookie jar for sessions. Record IDs and ETags may be variables. If an ETag capture script sets `transactionEtag`, use `If-Match: {{transactionEtag}}` without extra quotes. The script was explained to the user but not installed in the repository collection.

After each phase, report the changed files and behavior, trace one request through the code, explain any new schema/query rule, list actual checks, and suggest a commit. Update this handoff, PROJECT_MAP, relevant guides, and Requestly examples. Keep the historical session record as a reference rather than another status tracker.

## Current checkpoint and checks

Authentication, expired-session cleanup, owned accounts, and transaction create/detail/correct/delete/history are implemented. Lists, balances, summaries, seeds, tags, categories, and final deployment/CI checks remain below. The production image and stack remain unverified.

Phase 23 passed Bun 1.3.14 type checking, lint, build, 114 unit tests, and 286 integration tests. Those are the last implementation results, not a fresh run for this documentation change. The isolated test container was stopped with its volume preserved; inspect the current environment before relying on that state.

Use Bun 1.3.14 on the host. Run local checks with `bun --no-env-file run check`. Database integration tests use only the guarded test database, with `APP_ENV=test`, host `127.0.0.1`, port `5435`, and database `finance_tracker_test`:

```sh
bun run db:test:up
# Only when the requested phase changes the schema:
bun run db:test:push
bun run test:integration
bun run db:test:down
```

Preserve the named volume; never add `-v`, truncate shared tables, or reset a database. Delete only test-created fixtures. Schema changes use guarded Drizzle pushes and preservation checks, without migration files or startup pushes. Do not print credentials or private environment files. A development database push is separate from test verification; inspect its state rather than assuming it needs a push. See [setup](setup.md) for full commands and storage identities.

## Phase 24 context

Use [S3](../sessions/001_fresh_start/SESSION.md#s3-data-model-and-money-rules), [S4](../sessions/001_fresh_start/SESSION.md#s4-mutations-history-and-concurrent-requests), and [S5](../sessions/001_fresh_start/SESSION.md#s5-api-contract-search-and-bounded-reads) for the money, ownership, and filter contract. `occurredAt` is a real `YYYY-MM-DD` calendar-date string, not a timestamp. Creation/update timestamps stay separate. Cursor order is descending occurrence date and UUID; fetch `limit + 1` to decide whether another page exists. Date bounds are inclusive `from` and exclusive `to`, with `from < to`.

Keep amount filters exact and description searches literal, with SQL pattern characters escaped. Scope every query to the session owner; a foreign account filter returns 404 and a cursor never grants access to another user's records. Lists are not frozen snapshots under concurrent edits. No tags or categories belong in this phase; balances and summaries follow in phases 25 and 26.

## Suggested continuation prompt

```text
$backend-expert Resume this learning project.
Start with docs/HANDOFF.md, AGENTS.md, and PROJECT_MAP.md.
Implement phase 24 only from its existing todos, using current validation and errors.
Leave commits to me. Do not start or stop my development API.
Use only the isolated test database for integration tests and preserve its volume.
```

## Remaining phases

### Phase 24. Browse and filter owned transactions

Expected files, 5: `src/features/transactions.ts`, `tests/unit/transactions.test.ts`, `tests/integration/transactions.test.ts`, `docs/api.md`, `requests/finance.json`.

- [ ] Add bounded occurrence-time/ID cursor lists and description, account, date, and signed-amount filters.
- [ ] Apply current-user scope to every query, validating foreign account filters and cursor shape without trusting cursor ownership.
- [ ] Test tied dates, bounds, literal matching, filter intersections, and a cursor copied from another user; document current search URLs.

Acceptance: S3, S5, S7–S8; PROJECT_MAP R3, R5–R8, R10–R11. No tag/category filters. A foreign account filter returns 404 and a foreign cursor cannot expose records. Lists are not frozen snapshots under concurrent edits.

Suggested commit: `feat: browse and filter owned transactions`

PAUSE — user must approve before continuing to next batch.

### Phase 25. Calculate exact owned account balances

Expected files, 4: `src/features/accounts.ts`, `tests/integration/accounts.test.ts`, `docs/api.md`, `requests/finance.json`.

- [ ] Add the balance endpoint using owned-account opening balance and exact current-transaction sums.
- [ ] Return currency and defined empty totals without storing a mutable balance.
- [ ] Test fractions, debt, corrections/deletion, and foreign accounts or movements being excluded; extend the account walkthrough.

Acceptance: S3–S5, S8; PROJECT_MAP R3, R5–R8, R10–R11. 0.10 plus 0.20 is exactly 0.30 as decimal strings. Ownership is checked before aggregation, including empty accounts. History is not counted twice.

Suggested commit: `feat: calculate exact owned account balances`

PAUSE — user must approve before continuing to next batch.

### Phase 26. Summarize the implemented transaction filters

Expected files, 4: `src/features/transactions.ts`, `tests/integration/transactions.test.ts`, `docs/api.md`, `requests/finance.json`.

- [ ] Add the fixed summary route before /:id using only current transaction filters.
- [ ] Return income, positive expense magnitude, and signed net totals separately per currency and user.
- [ ] Test route ordering, filters, empty results, cross-user exclusion, and pagination independence; record representative query plans.

Acceptance: S3, S5, S7–S8; PROJECT_MAP R3, R5–R8, R10–R11. Opening balances are not movement totals and different currencies never mix. No generic reporting layer or unmeasured capacity claim.

Suggested commit: `feat: summarize owned transaction movements`

PAUSE — user must approve before continuing to next batch.

### Phase 27. Seed accounts and transactions for an explicit user

Expected files, 4: `scripts/seed.ts`, `package.json`, `tests/integration/seed.test.ts`, `docs/setup.md`.

- [ ] Add the local-only guarded seed command requiring an existing SEED_USER_ID; never create/reset login credentials.
- [ ] Insert stable owned account/transaction/history fixtures atomically while preserving existing user edits and failing safely on conflicts.
- [ ] Test mode/owner refusal, repeat runs, preserved edits, and another user's data; document expected balances and IDs.

Acceptance: S2–S4, S7–S8; PROJECT_MAP R4–R12. Only current auth and three finance tables are used. No sessions, passwords, tag/category placeholders, truncation, or production seeding.

Suggested commit: `feat: seed finance examples for an explicit local user`

PAUSE — user must approve before continuing to next batch.

### Phase 28. Define tags and create an owned tag

Expected files, 7: `src/db/schema.ts`, `src/features/tags.ts`, `src/app.ts`, `tests/integration/tags.test.ts`, `docs/setup.md`, `docs/api.md`, `requests/finance.json`.

- [ ] Add only owned tags with per-user normalized name uniqueness and push without changing existing records.
- [ ] Derive allowed tag input fields and add strict route-level validators for authenticated create and owner-scoped detail routes, keeping the required Origin check on creation.
- [ ] Test normalization, same name across users, duplicate names within one user, foreign detail IDs, and rejected owner fields; document the catalog.

Acceptance: S3, S5, S8; PROJECT_MAP R3, R5–R11. Four finance tables plus two auth tables. No tag links or account/transaction tag arrays yet. Schema and the first small tag request are one bounded feature step.

Suggested commit: `feat: define and create owned tags`

PAUSE — user must approve before continuing to next batch.

### Phase 29. List rename and delete unlinked tags

Expected files, 4: `src/features/tags.ts`, `tests/integration/tags.test.ts`, `docs/api.md`, `requests/finance.json`.

- [ ] Add bounded owned tag lists, rename, and current unlinked-tag deletion using existing validation/middleware patterns.
- [ ] Test query limits, duplicate rename, empty patches, cross-user writes, and deletion.
- [ ] Extend the Requestly walkthrough with these catalog requests, keeping future link semantics out of current code.

Acceptance: S3–S5, S8; PROJECT_MAP R3, R5–R8, R10–R12. This small metadata catalog uses already reviewed patterns and one feature file. If it becomes large, split deletion into the next gate before implementing links.

Suggested commit: `feat: manage the owned tag catalog`

PAUSE — user must approve before continuing to next batch.

### Phase 30. Attach owned tags to owned accounts

Expected files, 8: `src/db/schema.ts`, `src/features/accounts.ts`, `src/features/tags.ts`, `tests/integration/account-tags.test.ts`, `scripts/seed.ts`, `docs/api.md`, `docs/setup.md`, `requests/finance.json`.

- [ ] Add account_tags with same-owner foreign keys and a reverse lookup index; add the required composite reference key to tags, then push.
- [ ] Add account tag reads and atomic replacement under the owned-account lock; restrict deletion of linked tags.
- [ ] Test missing/foreign/duplicate tags, clearing, rollback, and scoped deletion conflicts; add owned seed links and current diagrams.

Acceptance: S3–S5, S7–S8; PROJECT_MAP R3, R5–R12. Five finance tables plus two auth tables. Accounts without tags still work. Transaction code has no tag dependency yet. Avoid per-account query loops.

Suggested commit: `feat: label owned accounts with owned tags`

PAUSE — user must approve before continuing to next batch.

### Phase 31. Attach owned tags to owned transactions

Expected files, 8: `src/db/schema.ts`, `src/features/transactions.ts`, `src/features/tags.ts`, `tests/integration/transaction-tags.test.ts`, `scripts/seed.ts`, `docs/api.md`, `docs/setup.md`, `requests/finance.json`.

- [ ] Add transaction_tags with same-owner references and a reverse index; add the required composite reference key to transactions, then push without rewriting old history.
- [ ] Add tag reads and version-checked tag replacement in the existing transaction/snapshot write; restrict linked-tag deletion.
- [ ] Test foreign tags, stale edits, rollback, clearing, old snapshots, and deletion history; extend owned seeds and examples.

Acceptance: S3–S5, S7–S8; PROJECT_MAP R3, R5–R12. Six finance tables plus two auth tables. Money and tag edits share one transaction version. Missing old snapshot fields remain readable without a history backfill.

Suggested commit: `feat: label owned transactions with versioned tags`

PAUSE — user must approve before continuing to next batch.

### Phase 32. Search owned records and summaries by tags

Expected files, 5: `src/features/accounts.ts`, `src/features/transactions.ts`, `tests/integration/tag-search.test.ts`, `docs/api.md`, `requests/finance.json`.

- [ ] Add direct tag-name and all-requested-tag conditions to the existing owned account/transaction searches.
- [ ] Apply the same transaction filters to summaries using duplicate-free EXISTS-style conditions.
- [ ] Test intersections, foreign tags, multiple matches, tag renames, and unchanged exact sums; document repeated tagId URLs.

Acceptance: S3, S5, S7–S8; PROJECT_MAP R3, R5–R8, R10–R11. Foreign reference filters return 404; they do not reveal whether the tag exists. Account tags and transaction tags remain separate meanings. Finish tags before starting categories.

Suggested commit: `feat: filter owned records and totals by tags`

PAUSE — user must approve before continuing to next batch.

### Phase 33. Define categories and create an owned category

Expected files, 7: `src/db/schema.ts`, `src/features/categories.ts`, `src/app.ts`, `tests/integration/categories.test.ts`, `docs/api.md`, `docs/setup.md`, `requests/finance.json`.

- [ ] Add only owned categories with stable income/expense kinds and per-user kind/name uniqueness, then push.
- [ ] Derive allowed category input fields and add strict create/detail route validators with existing session/origin/ownership checks.
- [ ] Test normalized duplicates, names reused by other users or kinds, missing/foreign IDs, and protected fields; document the current catalog.

Acceptance: S3, S5, S8; PROJECT_MAP R3, R5–R11. Seven finance tables plus two auth tables now exist. Transactions still have no category_id. No global category records or foreign-owner defaults.

Suggested commit: `feat: define and create owned categories`

PAUSE — user must approve before continuing to next batch.

### Phase 34. List rename and delete unused categories

Expected files, 5: `src/features/categories.ts`, `tests/integration/categories.test.ts`, `scripts/seed.ts`, `docs/api.md`, `requests/finance.json`.

- [ ] Add bounded owned category lists, renaming, and current unreferenced deletion.
- [ ] Reject kind/owner changes and test empty patches, duplicates, cross-user writes, and list bounds.
- [ ] Add owned catalog seed fixtures and Requestly examples before transaction assignment is implemented.

Acceptance: S3–S5, S7–S8; PROJECT_MAP R3, R5–R12. Categories work independently. Their immutable kind preserves the sign rule that the next phase will enforce. Split catalog deletion if the implementation exceeds a small metadata change.

Suggested commit: `feat: manage the owned category catalog`

PAUSE — user must approve before continuing to next batch.

### Phase 35. Assign owned categories to transactions

Expected files, 8: `src/db/schema.ts`, `src/features/transactions.ts`, `src/features/categories.ts`, `tests/integration/transaction-categories.test.ts`, `scripts/seed.ts`, `docs/api.md`, `docs/setup.md`, `requests/finance.json`.

- [ ] Add nullable category_id with its same-owner foreign key and user/category index, adding the required category reference key now; push while preserving uncategorized rows.
- [ ] Add optional assignment/clearing and sign checks to transaction create/patch; restrict deletion of categories in use.
- [ ] Extend snapshots without rewriting earlier history and test foreign categories, sign-changing amount-only patches, deletion races, and rollback.
- [ ] Extend owned seed assignments and current examples/diagrams.

Acceptance: S3–S5, S7–S8; PROJECT_MAP R3, R5–R12. No category search or summary change is bundled here. Existing sessions, accounts, tags, transactions, and old snapshots remain usable after the additive push.

Suggested commit: `feat: categorize owned transactions safely`

PAUSE — user must approve before continuing to next batch.

### Phase 36. Filter transactions and summaries by category

Expected files, 4: `src/features/transactions.ts`, `tests/integration/transaction-categories.test.ts`, `docs/api.md`, `requests/finance.json`.

- [ ] Add owner-validated category filters to existing transaction lists and summaries.
- [ ] Test category intersections with dates, amounts, and tags, including foreign references and duplicate-free sums.
- [ ] Run the accumulated authenticated walkthrough and reconcile the completed model with S3.

Acceptance: S3, S5, S7–S8; PROJECT_MAP R3, R5–R8, R10–R12. All finance features are now present in the requested order. This query extension changes no schema and preserves the existing cursor/summary rules.

Suggested commit: `feat: filter owned transactions and totals by category`

PAUSE — user must approve before continuing to next batch.

### Phase 37. Verify the guides and Requestly collection built along the way

Expected files, 5: `README.md`, `docs/setup.md`, `docs/api.md`, `requests/auth.json`, `requests/finance.json`.

- [ ] Replay registration/login and the complete owned-finance walkthrough, correcting stale examples and commands.
- [ ] Verify the existing Requestly exports contain no live credentials or cookies and demonstrate the cookie reuse and explicit Origin flow.
- [ ] Check diagram/link accuracy, current schema/push instructions, and two-user test instructions without adding future auth features.

Acceptance: S1–S8; PROJECT_MAP R7–R12. Docs and collection requests were added during their owning phases; this is a consistency pass. If more than nine files need changes, split the review. Do not postpone first explanations until this phase.

Suggested commit: `docs: verify the authenticated finance API walkthrough`

PAUSE — user must approve before continuing to next batch.

### Phase 38. Build the production API image

Expected files, 4: `Dockerfile`, `.dockerignore`, `package.json`, `docs/operations.md`.

- [ ] Reconcile the retained image with the real Bun 1.3.14 build, nonroot runtime, production dependencies, and startup arguments.
- [ ] Keep environment files, Requestly secrets, and test fixtures out of image layers. HTTPS termination for public hosting remains a separate deployment decision.
- [ ] Build the image and document its supplied settings and port behavior without starting a production stack.

Acceptance: S1–S2, S6, S8; PROJECT_MAP R1–R4, R7–R8, R11. This phase changes packaging only. No schema push, seed, public deployment, or certificate-authority modification occurs during the build.

Suggested commit: `chore: build the production Bun API image`

PAUSE — user must approve before continuing to next batch.

### Phase 39. Smoke-test the isolated production stack and recovery steps

Expected files, 3: `compose.production.yaml`, `package.json`, `docs/operations.md`.

- [ ] Reconcile the fresh production identity, explicit database addresses, HTTP health check, and loopback publication. This image check requires no local certificates.
- [ ] Add explicit host production push/start commands; start the database, push, then run image health and database connectivity checks. Production auth over HTTPS belongs to the separate deployment review; do not relax production cookies for this HTTP image check.
- [ ] Validate backup/restore to a separate scratch database and document schema-push recovery and the remaining public-service prerequisites.

Acceptance: S2, S6–S8; PROJECT_MAP R2–R4, R7–R12. No shared local/test volume, embedded secrets, automatic startup push, or global TLS-verification bypass. This is a local deployment check, not publication.

Suggested commit: `chore: verify production Compose and database recovery`

PAUSE — user must approve before continuing to next batch.

### Phase 40. Automate host checks and database tests

Expected files, 3: `.github/workflows/ci.yaml`, `package.json`, `docs/setup.md`.

- [ ] Add CI with pinned Bun, frozen dependencies, type checking, lint, build, and unit tests.
- [ ] Push schema and run host integration tests with per-job PostgreSQL identities, the local HTTP test origin, and guarded cleanup.
- [ ] Verify two-user isolation checks run and no workflow uses real environment files or prunes unrelated volumes.

Acceptance: S1–S2, S7–S8; PROJECT_MAP R1–R2, R4, R6–R12. Only PostgreSQL runs in Docker for development/integration tests. The existing Bun test runner drives the tests. Keep image automation for the next commit.

Suggested commit: `ci: verify host Bun checks and isolated database tests`

PAUSE — user must approve before continuing to next batch.

### Phase 41. Automate the image check and reconcile project truth

Expected files, 3: `.github/workflows/ci.yaml`, `PROJECT_MAP.md`, `docs/setup.md`.

- [ ] Add the existing production image build/health smoke flow to CI after the host checks, with isolated resources and loopback HTTP health checks.
- [ ] Run the complete checks and report unresolved failures without marking incomplete phases done.
- [ ] Reconcile the ledger and setup tool notes with implemented auth, ownership, push-only schema changes, and the actual completion state.

Acceptance: S1–S8; PROJECT_MAP R1–R12. No public deployment, future auth-provider work, or extra feature tables. All cleanup is scoped to this run. The user still makes the commits.

Suggested commit: `ci: verify the image and record the completed architecture`

PAUSE — user must approve before continuing to next batch.

