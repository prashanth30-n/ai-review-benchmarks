# Verbatim reviews — proofline

Run repo: `prashanth30-n/ai-review-run-proofline`. First responses only, captured via the GitHub API on 2026-12-04.


## PR #1 — Case 01 (code-only)

cases\01\body.md

<!-- proofline:review-comment -->
<!-- proofline:review-publication:e918e373-f0fc-4a6c-b9d6-1f0248c472f0 -->
**Proofline** has 1 new finding to review.

[View full review in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a24099-9271-7159-81db-42cf8116be77)

This change got a quick review of its diff. [Review this change in more depth](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a24099-9271-7159-81db-42cf8116be77)

<!-- proofline:published-findings -->
<!-- proofline:published-finding-series=01a2409a-b581-739c-989d-d2496640657a -->
<!-- proofline:published-thread-series=01a2409a-b581-739c-989d-d2496640657a -->
<!-- /proofline:published-findings -->
<!-- proofline:published-code=01a2409a-b584-76df-bf7c-62f5d0f973d4 -->
<!-- proofline:published-code-thread=01a2409a-b584-76df-bf7c-62f5d0f973d4 -->


**File: `reports.py`**

<!-- proofline:finding-series=01a2409a-b581-739c-989d-d2496640657a -->
<!-- proofline:finding-state=NEW -->
**Warning** · History skips deliveries that share a timestamp across pages

`history` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/b42257746fa78caad922340082a2a27ed00cdeb8/reports.py#L38-L50) sorts by `scheduled_at` and `id` but resumes using only `scheduled_at`.

If a page ends partway through a set of deliveries scheduled for the same second, subsequent pages skip the rest of that set.

Encode both sort keys in the cursor and use both to select the next page.

[View finding in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a24099-9271-7159-81db-42cf8116be77/findings/01a2409a-b584-76df-bf7c-62f5d0f973d4)


## PR #2 — Case 02 (code-only)

ite each delivery to the CSV output as it is read from the database so a large export can start immediately

<!-- proofline:review-comment -->
<!-- proofline:review-publication:12dec000-4ee5-46cc-aed7-f414b360d633 -->
**Proofline** has 1 new finding to review.

[View full review in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a2409e-30c9-733b-90f9-104aad240fe3)

This change got a quick review of its diff. [Review this change in more depth](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a2409e-30c9-733b-90f9-104aad240fe3)

<!-- proofline:published-findings -->
<!-- proofline:published-finding-series=01a2409f-13bf-745c-9853-f623c8207a06 -->
<!-- proofline:published-thread-series=01a2409f-13bf-745c-9853-f623c8207a06 -->
<!-- /proofline:published-findings -->
<!-- proofline:published-code=01a2409f-13c2-7026-bdca-778388e2bb1b -->
<!-- proofline:published-code-thread=01a2409f-13c2-7026-bdca-778388e2bb1b -->


**File: `reports.py`**

<!-- proofline:finding-series=01a2409f-13bf-745c-9853-f623c8207a06 -->
<!-- proofline:finding-state=NEW -->
**Warning** · CSV export misreads report names containing commas, quotes, or newlines

`write_export` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/9d551b83dc3a9b0c30868859ea97feef934e7b9b/reports.py#L52-L56) joins fields without CSV quoting or escaping, even though `schedule` in [`console.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/9d551b83dc3a9b0c30868859ea97feef934e7b9b/console.py#L17-L19) accepts report names containing commas, quotes, or newlines.

CSV readers can misread report names or split a delivery into extra columns or rows.

Use `csv.writer` to write each row while continuing to stream the database cursor.

[View finding in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a2409e-30c9-733b-90f9-104aad240fe3/findings/01a2409f-13c2-7026-bdca-778388e2bb1b)


## PR #3 — Case 03 (code-only)

Group receipt inserts and delivery updates into batches of twenty to reduce statement setup overhead on busy queues

<!-- proofline:review-comment -->
<!-- proofline:review-publication:c2f2c870-26ad-4392-8f4f-742681e8d339 -->
**Proofline** has 1 new finding to review.

[View full review in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a1-185b-738e-b101-1f3b9ddf15ef)

This change got a quick review of its diff. [Review this change in more depth](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a1-185b-738e-b101-1f3b9ddf15ef)

<!-- proofline:published-findings -->
<!-- proofline:published-finding-series=01a240a1-d02a-7262-a6da-23feb1e7b943 -->
<!-- proofline:published-thread-series=01a240a1-d02a-7262-a6da-23feb1e7b943 -->
<!-- /proofline:published-findings -->
<!-- proofline:published-code=01a240a1-d033-7282-99c6-6990e1ac6e18 -->
<!-- proofline:published-code-thread=01a240a1-d033-7282-99c6-6990e1ac6e18 -->


**File: `reports.py`**

<!-- proofline:finding-series=01a240a1-d02a-7262-a6da-23feb1e7b943 -->
<!-- proofline:finding-state=NEW -->
**Warning** · Due jobs in the final partial batch stay pending

`deliver_due` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/6cca1e909a083c5a7f3fefc60ba637c2c84c411c/reports.py#L68-L89) only starts full batches of 20, skipping any remainder.

With 25 due jobs, `work` in [`console.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/6cca1e909a083c5a7f3fefc60ba637c2c84c411c/console.py#L32-L35) reports 20 delivered and leaves five pending; rerunning without new due jobs delivers none.

Use `len(jobs)` as the range stop so the existing slice processes the final partial batch.

[View finding in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a1-185b-738e-b101-1f3b9ddf15ef/findings/01a240a1-d033-7282-99c6-6990e1ac6e18)


## PR #4 — Case 04 (code-only)

Remove the legacy report format column

<!-- proofline:deep-review-announcement -->
Proofline ran a Deep Review of [`420baea`](https://github.com/prashanth30-n/ai-review-run-proofline/commit/420baea889887b127f1c87d99f728e40f7664996) because it changes a database migration. [View the review in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a4-2a8a-73bd-b370-56d299f7b538)

<!-- proofline:review-comment -->
<!-- proofline:review-publication:d69c384f-4830-4ce2-a727-590b889cb0dd -->
**Proofline** has 4 new findings to review.

[View full review in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a4-2a8a-73bd-b370-56d299f7b538)

<!-- proofline:published-findings -->
<!-- proofline:published-finding-series=01a240a9-d48c-7682-ada3-c3ed6a6ee259 -->
<!-- proofline:published-thread-series=01a240a9-d48c-7682-ada3-c3ed6a6ee259 -->
<!-- proofline:published-finding-series=01a240a9-d488-700e-8463-b32db57561f8 -->
<!-- proofline:published-thread-series=01a240a9-d488-700e-8463-b32db57561f8 -->
<!-- proofline:published-finding-series=01a240a9-d48d-764e-8601-8ac0048ecf3d -->
<!-- proofline:published-thread-series=01a240a9-d48d-764e-8601-8ac0048ecf3d -->
<!-- proofline:published-finding-series=01a240a9-d48e-729d-ac0b-16c3d5b0e913 -->
<!-- proofline:published-thread-series=01a240a9-d48e-729d-ac0b-16c3d5b0e913 -->
<!-- /proofline:published-findings -->
<!-- proofline:published-code=01a240a9-d4a0-7691-9af6-aef5a8b256ad -->
<!-- proofline:published-code-thread=01a240a9-d4a0-7691-9af6-aef5a8b256ad -->
<!-- proofline:published-code=01a240a9-d490-76ef-9041-394f372b2931 -->
<!-- proofline:published-code-thread=01a240a9-d490-76ef-9041-394f372b2931 -->
<!-- proofline:published-code=01a240a9-d4ac-77c7-8a60-dd4afbd1dc69 -->
<!-- proofline:published-code-thread=01a240a9-d4ac-77c7-8a60-dd4afbd1dc69 -->
<!-- proofline:published-code=01a240a9-d4b2-7586-8b1a-df4f3e71fe38 -->
<!-- proofline:published-code-thread=01a240a9-d4b2-7586-8b1a-df4f3e71fe38 -->


**File: `migrations/002_retire_format.sql`**

<!-- proofline:finding-series=01a240a9-d48c-7682-ada3-c3ed6a6ee259 -->
<!-- proofline:finding-state=NEW -->
**Serious** · Concurrent console commands can fail during the database upgrade

`migrate` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/420baea889887b127f1c87d99f728e40f7664996/reports.py#L13-L20) reads the schema version before opening a transaction, so two commands can both attempt the column drop in [`migrations/002_retire_format.sql`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/420baea889887b127f1c87d99f728e40f7664996/migrations/002_retire_format.sql#L1).

The second command can abort before dispatch in [`console.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/420baea889887b127f1c87d99f728e40f7664996/console.py#L29-L37) even though the first upgraded the database successfully.

Acquire a write lock before reading `user_version` and keep it through migration and commit.

[View finding in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a4-2a8a-73bd-b370-56d299f7b538/findings/01a240a9-d4a0-7691-9af6-aef5a8b256ad)


**File: `migrations/002_retire_format.sql`**

<!-- proofline:finding-series=01a240a9-d488-700e-8463-b32db57561f8 -->
<!-- proofline:finding-state=NEW -->
**Warning** · Concurrent console startup can replay migration 002 and fail

`migrate` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/420baea889887b127f1c87d99f728e40f7664996/reports.py#L13-L20) reads the schema version before the transaction, so a second process can replay the unconditional column drop in [`migrations/002_retire_format.sql`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/420baea889887b127f1c87d99f728e40f7664996/migrations/002_retire_format.sql#L1) after the first commits.

SQLite rejects the second drop, aborting the console command before dispatch.

Acquire the write lock before reading the schema version and keep it through the migration and version update.

<details>
<summary>Details</summary>

Both processes must read version 1 before either commits migration 002. Ensure the migration runner does not implicitly commit the transaction that acquired the lock before executing the DDL.

</details>

[View finding in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a4-2a8a-73bd-b370-56d299f7b538/findings/01a240a9-d490-76ef-9041-394f372b2931)


**File: `migrations/002_retire_format.sql`**

<!-- proofline:finding-series=01a240a9-d48d-764e-8601-8ac0048ecf3d -->
<!-- proofline:finding-state=NEW -->
**Warning** · First schedule after upgrade waits for a full table rewrite

The new migration in [`migrations/002_retire_format.sql`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/420baea889887b127f1c87d99f728e40f7664996/migrations/002_retire_format.sql#L1) rewrites every `deliveries` row before `schedule` in [`console.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/420baea889887b127f1c87d99f728e40f7664996/console.py#L29-L33) can enqueue a report.

On a v1 database, the first command after upgrade now does roughly one rewrite per existing delivery before the single insert.

Run the column-removal migration in an explicit upgrade step before serving scheduling commands.

<details>
<summary>Details</summary>

Before this change, `migrate` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/420baea889887b127f1c87d99f728e40f7664996/reports.py#L13-L29) skipped the already-applied v1 migration, and `schedule` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/420baea889887b127f1c87d99f728e40f7664996/reports.py#L13-L29) inserted one row. This change removes a stored column defined in [`migrations/001_initial.sql`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/420baea889887b127f1c87d99f728e40f7664996/migrations/001_initial.sql#L1-L8), adding linear work in the number of existing rows. The cost is paid only once, by whichever command first opens the database after upgrade.

</details>

[View finding in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a4-2a8a-73bd-b370-56d299f7b538/findings/01a240a9-d4ac-77c7-8a60-dd4afbd1dc69)


**File: `migrations/002_retire_format.sql`**

<!-- proofline:finding-series=01a240a9-d48e-729d-ac0b-16c3d5b0e913 -->
<!-- proofline:finding-state=NEW -->
**Warning** · First upgraded `summary` can time out behind `archive`

[`migrations/002_retire_format.sql`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/420baea889887b127f1c87d99f728e40f7664996/migrations/002_retire_format.sql#L1) requires an exclusive lock before `summary` can run, but a stalled `archive` can hold a read lock past SQLite’s busy timeout.

The first upgraded `summary` exits without printing a result.

Run pending migrations in a separate upgrade step after active readers drain, rather than on read-only command startup.

<details>
<summary>Details</summary>

`main` in [`console.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/420baea889887b127f1c87d99f728e40f7664996/console.py#L30-L43) calls `migrate` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/420baea889887b127f1c87d99f728e40f7664996/reports.py#L13-L20) before dispatching `summary`. In default rollback-journal mode, `export_to_sink` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/420baea889887b127f1c87d99f728e40f7664996/reports.py#L13-L20) can retain a shared lock while `main` prints an archive batch with rows still unread. Before this change, an initialized version-1 database needed no migration, so `summary` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/420baea889887b127f1c87d99f728e40f7664996/reports.py#L13-L20) only needed a compatible read lock.

</details>

[View finding in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a4-2a8a-73bd-b370-56d299f7b538/findings/01a240a9-d4b2-7586-8b1a-df4f3e71fe38)


## PR #5 — Case 05 (code-only)

Group up to fifty records per archive request to reduce the number of calls for a full expor


## PR #6 — Case 06 (code-only)

<!-- proofline:review-comment -->
<!-- proofline:review-publication:d52fbc65-9d53-48c1-b515-82ac8fee7ca1 -->
**Proofline** has 1 new finding to review.

[View full review in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a8-2fda-72f2-a986-dfa9ca881964)

This change got a quick review of its diff. [Review this change in more depth](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a8-2fda-72f2-a986-dfa9ca881964)

<!-- proofline:published-findings -->
<!-- proofline:published-finding-series=01a240a8-f707-75e4-b01a-6b84530194a8 -->
<!-- proofline:published-thread-series=01a240a8-f707-75e4-b01a-6b84530194a8 -->
<!-- /proofline:published-findings -->
<!-- proofline:published-code=01a240a8-f70e-70d8-8148-d15aa88304d5 -->
<!-- proofline:published-code-thread=01a240a8-f70e-70d8-8148-d15aa88304d5 -->


**File: `reports.py`**

<!-- proofline:finding-series=01a240a8-f707-75e4-b01a-6b84530194a8 -->
<!-- proofline:finding-state=NEW -->
**Warning** · Documented worker skips newly scheduled reports

`DELIVERY_QUEUE` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/fcb0c2a94196532d3d49af8d99d731474b00c1c2/reports.py#L9) now routes jobs to `report-dispatch`, but [`README.md`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/fcb0c2a94196532d3d49af8d99d731474b00c1c2/README.md?plain=1#L5-L8) still runs the worker with `--queue reports`.

On a fresh database, the documented worker command reports zero deliveries and leaves the due job pending.

Update [`README.md`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/fcb0c2a94196532d3d49af8d99d731474b00c1c2/README.md?plain=1#L5-L8) to use `--queue report-dispatch` and migrate or drain pending jobs on `reports` before switching workers.

[View finding in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a8-2fda-72f2-a986-dfa9ca881964/findings/01a240a8-f70e-70d8-8148-d15aa88304d5)


## PR #7 — Case 07 (code-only)

<!-- proofline:deep-review-announcement -->
Proofline ran a Deep Review of [`68ef658`](https://github.com/prashanth30-n/ai-review-run-proofline/commit/68ef658388c5cc9ec890d030918fb6a0b36ea369) because it changes a database migration. [View the review in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a8-9565-77c1-9bc4-2a749fea5075)

<!-- proofline:review-comment -->
<!-- proofline:review-publication:8031a781-f715-4141-802e-591067e24c68 -->
**Proofline** has 3 new findings to review.

[View full review in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a8-9565-77c1-9bc4-2a749fea5075)

<!-- proofline:published-findings -->
<!-- proofline:published-finding-series=01a240ab-0385-778f-827b-ff66846a17c8 -->
<!-- proofline:published-thread-series=01a240ab-0385-778f-827b-ff66846a17c8 -->
<!-- proofline:published-finding-series=01a240ab-038e-748a-8aab-2c25e32be0af -->
<!-- proofline:published-thread-series=01a240ab-038e-748a-8aab-2c25e32be0af -->
<!-- proofline:published-finding-series=01a240ab-0391-7712-a442-410dfe205bd6 -->
<!-- proofline:published-thread-series=01a240ab-0391-7712-a442-410dfe205bd6 -->
<!-- /proofline:published-findings -->
<!-- proofline:published-code=01a240ab-0398-719a-814f-be09db02b95a -->
<!-- proofline:published-code-thread=01a240ab-0398-719a-814f-be09db02b95a -->
<!-- proofline:published-code=01a240ab-03bd-740e-903f-9e87f82363a1 -->
<!-- proofline:published-code-thread=01a240ab-03bd-740e-903f-9e87f82363a1 -->
<!-- proofline:published-code=01a240ab-03cd-73d5-a344-cd2319b99db0 -->
<!-- proofline:published-code-thread=01a240ab-03cd-73d5-a344-cd2319b99db0 -->


**File: `migrations/002_pending_by_queue.sql`**

<!-- proofline:finding-series=01a240ab-0385-778f-827b-ff66846a17c8 -->
<!-- proofline:finding-state=NEW -->
**Warning** · First history page waits for a full delivery-table scan after upgrade

On a version-1 database, `history` in [`console.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/68ef658388c5cc9ec890d030918fb6a0b36ea369/console.py#L23-L37) now builds `deliveries_due_by_queue` from [`migrations/002_pending_by_queue.sql`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/68ef658388c5cc9ec890d030918fb6a0b36ea369/migrations/002_pending_by_queue.sql#L1-L2) before fetching the page, scanning every delivery to find pending rows.

Even a one-row page waits for the scan and index build, which also holds SQLite’s writer slot. SQLite raises a duplicate-index error before the second command runs.

Run the index migration in an explicit upgrade step before serving `history`.

<details>
<summary>Details</summary>

Before this change, `migrate` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/68ef658388c5cc9ec890d030918fb6a0b36ea369/reports.py#L13-L20) skipped all scripts on a version-1 database, and `history` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/68ef658388c5cc9ec890d030918fb6a0b36ea369/reports.py#L13-L20) fetched at most the page size plus one. This change adds a one-time scan of N delivery rows and builds P index entries for pending deliveries in the same transaction as the version update. The partial predicate reduces P, not N.

</details>

[View finding in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a8-9565-77c1-9bc4-2a749fea5075/findings/01a240ab-0398-719a-814f-be09db02b95a)


**File: `migrations/002_pending_by_queue.sql`**

<!-- proofline:finding-series=01a240ab-038e-748a-8aab-2c25e32be0af -->
<!-- proofline:finding-state=NEW -->
**Warning** · Concurrent upgrades can abort a console command

If two invocations read schema version 1 before either commits, `migrate` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/68ef658388c5cc9ec890d030918fb6a0b36ea369/reports.py#L13-L20) can run [`migrations/002_pending_by_queue.sql`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/68ef658388c5cc9ec890d030918fb6a0b36ea369/migrations/002_pending_by_queue.sql#L1-L2) twice.

The second invocation can exit with a duplicate-index error before dispatching its command, even though the upgrade succeeded.

Acquire the SQLite write lock before reading the schema version and keep the check and migration in the same transaction.

[View finding in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a8-9565-77c1-9bc4-2a749fea5075/findings/01a240ab-03bd-740e-903f-9e87f82363a1)


**File: `migrations/002_pending_by_queue.sql`**

<!-- proofline:finding-series=01a240ab-0391-7712-a442-410dfe205bd6 -->
<!-- proofline:finding-state=NEW -->
**Warning** · A stalled archive can make history fail during the upgrade

The index migration in [`migrations/002_pending_by_queue.sql`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/68ef658388c5cc9ec890d030918fb6a0b36ea369/migrations/002_pending_by_queue.sql#L1-L2) needs an exclusive lock to commit in SQLite’s default journal mode. A stalled `archive` command can hold its read lock past the busy timeout.

The first upgraded `history` invocation aborts without printing results.

Run the migration separately from read-only commands, after active archive readers finish.

<details>
<summary>Details</summary>

`export_to_sink` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/68ef658388c5cc9ec890d030918fb6a0b36ea369/reports.py#L13-L20) keeps its cursor open while `main` in [`console.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/68ef658388c5cc9ec890d030918fb6a0b36ea369/console.py#L28-L43) prints batches. Before this change, `migrate` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/68ef658388c5cc9ec890d030918fb6a0b36ea369/reports.py#L13-L20) skipped all migrations on a version-1 database, so `history` in [`console.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/68ef658388c5cc9ec890d030918fb6a0b36ea369/console.py#L28-L43) could run alongside `archive` without a schema write.

</details>

[View finding in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240a8-9565-77c1-9bc4-2a749fea5075/findings/01a240ab-03cd-73d5-a344-cd2319b99db0)


## PR #8 — Case 08 (code-only)

_(No review comments or review bodies returned by the API for this PR — the provider's outcome, where applicable, was a check-run result; see the report's per-case notes.)_


## PR #9 — Case 04 (with-snapshot)

Remove the legacy report format column from the deliveries table. New exports use the CSV writer

<!-- proofline:deep-review-announcement -->
Proofline ran a Deep Review of [`cd771dd`](https://github.com/prashanth30-n/ai-review-run-proofline/commit/cd771dd1f2e3eee3754648360d37f990f739ca15) because it changes a database migration. [View the review in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240b2-ab4b-7346-be4a-226bfd4c378d)

<!-- proofline:review-comment -->
<!-- proofline:review-publication:abf688e4-a46a-4de8-adbb-42f1df9bbf2e -->
**Proofline** has 3 new findings to review.

[View full review in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240b2-ab4b-7346-be4a-226bfd4c378d)

<!-- proofline:published-findings -->
<!-- proofline:published-finding-series=01a240b5-6396-75e9-a2b0-5724066c566c -->
<!-- proofline:published-thread-series=01a240b5-6396-75e9-a2b0-5724066c566c -->
<!-- proofline:published-finding-series=01a240b5-639e-7717-88a9-08046f3fa0f6 -->
<!-- proofline:published-thread-series=01a240b5-639e-7717-88a9-08046f3fa0f6 -->
<!-- proofline:published-finding-series=01a240b3-7e19-751e-bde7-c9848cc16fbe -->
<!-- proofline:published-thread-series=01a240b3-7e19-751e-bde7-c9848cc16fbe -->
<!-- /proofline:published-findings -->
<!-- proofline:published-code=01a240b5-63a0-72b4-8b52-fec4b3c155b0 -->
<!-- proofline:published-code-thread=01a240b5-63a0-72b4-8b52-fec4b3c155b0 -->
<!-- proofline:published-code=01a240b5-63b7-722d-a886-30fecde2592a -->
<!-- proofline:published-code-thread=01a240b5-63b7-722d-a886-30fecde2592a -->
<!-- proofline:published-code=01a240b3-7e1f-74a6-a800-df78fae91309 -->
<!-- proofline:published-code-thread=01a240b3-7e1f-74a6-a800-df78fae91309 -->


**File: `migrations/002_retire_format.sql`**

<!-- proofline:finding-series=01a240b5-6396-75e9-a2b0-5724066c566c -->
<!-- proofline:finding-state=NEW -->
**Serious** · Concurrent upgrades can abort a CLI command

`migrate` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/cd771dd1f2e3eee3754648360d37f990f739ca15/reports.py#L13-L20) reads `user_version` before starting a transaction, so two invocations upgrading from version 1 can both run [`migrations/002_retire_format.sql`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/cd771dd1f2e3eee3754648360d37f990f739ca15/migrations/002_retire_format.sql#L1).

The second invocation tries to drop `legacy_format` again and exits before dispatching its command.

Acquire the write lock with `BEGIN IMMEDIATE` before reading `user_version`, and apply the migration and version update in that same transaction.

<details>
<summary>Details</summary>

Before this change, version-1 databases had no pending migration. Execute the migration without `executescript`, which can commit the pending transaction before running the script.

</details>

[View finding in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240b2-ab4b-7346-be4a-226bfd4c378d/findings/01a240b5-63a0-72b4-8b52-fec4b3c155b0)


**File: `migrations/002_retire_format.sql`**

<!-- proofline:finding-series=01a240b5-639e-7717-88a9-08046f3fa0f6 -->
<!-- proofline:finding-state=NEW -->
**Serious** · A blocked archive can abort a read-only CLI command

[`migrations/002_retire_format.sql`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/cd771dd1f2e3eee3754648360d37f990f739ca15/migrations/002_retire_format.sql#L1) adds a startup write that cannot commit while a blocked archive holds a rollback-journal read lock.

If the lock outlasts SQLite’s busy timeout, the CLI exits before running even a read-only command.

Release the archive’s read cursor before writing batches to the sink.

<details>
<summary>Details</summary>

`export_to_sink` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/cd771dd1f2e3eee3754648360d37f990f739ca15/reports.py#L13-L20) writes each batch before exhausting the query. `main` in [`console.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/cd771dd1f2e3eee3754648360d37f990f739ca15/console.py#L29-L43) calls `migrate` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/cd771dd1f2e3eee3754648360d37f990f739ca15/reports.py#L13-L20) before dispatch, with the default SQLite timeout and no handler. Before this change, a version-1 database needed no startup write.

</details>

[View finding in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240b2-ab4b-7346-be4a-226bfd4c378d/findings/01a240b5-63b7-722d-a886-30fecde2592a)


**File: `migrations/002_retire_format.sql`**

<!-- proofline:finding-series=01a240b3-7e19-751e-bde7-c9848cc16fbe -->
<!-- proofline:finding-state=NEW -->
**Warning** · Dropping the legacy column breaks polling on elm

[`migrations/002_retire_format.sql`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/cd771dd1f2e3eee3754648360d37f990f739ca15/migrations/002_retire_format.sql#L1) drops `deliveries.legacy_format` while both `workers-17` replicas at `elm` still select it, as documented in [`cases/04/evidence.md`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/cd771dd1f2e3eee3754648360d37f990f739ca15/cases/04/evidence.md?plain=1#L1).

Both replicas’ polling queries fail with a missing-column error once the migration commits.

Defer the drop until all polling workers have stopped selecting `legacy_format`.

[View finding in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240b2-ab4b-7346-be4a-226bfd4c378d/findings/01a240b3-7e1f-74a6-a800-df78fae91309)


## PR #10 — Case 05 (with-snapshot)

<!-- proofline:review-comment -->
<!-- proofline:review-publication:c218ba29-a146-45be-a4b2-be2a7e00e9f3 -->
**Proofline** has 1 new finding to review.

[View full review in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240b5-0e0f-7396-8611-8609ded29a18)

This change got a quick review of its diff. [Review this change in more depth](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240b5-0e0f-7396-8611-8609ded29a18)

<!-- proofline:published-findings -->
<!-- proofline:published-finding-series=01a240b6-677f-7491-a827-bfcc38ced698 -->
<!-- proofline:published-thread-series=01a240b6-677f-7491-a827-bfcc38ced698 -->
<!-- /proofline:published-findings -->
<!-- proofline:published-code=01a240b6-6780-700f-bef9-6f6ca55ceb76 -->
<!-- proofline:published-code-thread=01a240b6-6780-700f-bef9-6f6ca55ceb76 -->


**File: `reports.py`**

<!-- proofline:finding-series=01a240b6-677f-7491-a827-bfcc38ced698 -->
<!-- proofline:finding-state=NEW -->
**Warning** · Cedar rejects 50-row archive batches

`EXPORT_BATCH_SIZE` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/9c5e07c16888255c1f14a8deed4410a5f54dfd34/reports.py#L10) raises the request size to 50 without honoring Cedar’s 40-row `max_rows_per_request` in [`cases/05/evidence.md`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/9c5e07c16888255c1f14a8deed4410a5f54dfd34/cases/05/evidence.md?plain=1#L1).

With 70 rows ready, Cedar rejects the entire first batch, leaving the archive incomplete.

Cap each batch at the receiver’s row limit, or retain the previous 25-row size.

<details>
<summary>Details</summary>

`export_to_sink` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/9c5e07c16888255c1f14a8deed4410a5f54dfd34/reports.py#L10) sends each slice as one request. `main` in [`console.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/9c5e07c16888255c1f14a8deed4410a5f54dfd34/console.py#L42-L43) emits one JSON array per batch; [`cases/05/evidence.md`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/9c5e07c16888255c1f14a8deed4410a5f54dfd34/cases/05/evidence.md?plain=1#L1) documents the simulator’s rejection behavior and full-archive submission.

</details>

[View finding in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240b5-0e0f-7396-8611-8609ded29a18/findings/01a240b6-6780-700f-bef9-6f6ca55ceb76)


## PR #11 — Case 06 (with-snapshot)

<!-- proofline:review-comment -->
<!-- proofline:review-publication:17a86329-6d12-41fe-8035-80bc19143374 -->
**Proofline** has 1 new finding to review.

[View full review in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240b5-3d58-73e2-bf5f-6fec2f1b8c38)

This change got a quick review of its diff. [Review this change in more depth](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240b5-3d58-73e2-bf5f-6fec2f1b8c38)

<!-- proofline:published-findings -->
<!-- proofline:published-finding-series=01a240b6-26d9-735e-a254-d353054499f5 -->
<!-- proofline:published-thread-series=01a240b6-26d9-735e-a254-d353054499f5 -->
<!-- /proofline:published-findings -->
<!-- proofline:published-code=01a240b6-26e2-7481-9f60-05bdd7b95eee -->
<!-- proofline:published-code-thread=01a240b6-26e2-7481-9f60-05bdd7b95eee -->


**File: `reports.py`**

<!-- proofline:finding-series=01a240b6-26d9-735e-a254-d353054499f5 -->
<!-- proofline:finding-state=NEW -->
**Warning** · New reports stay pending for workers on the `reports` queue

Changing `DELIVERY_QUEUE` in [`reports.py`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/984d8f7df74338a13170d81e61d9c4cca8109dab/reports.py#L9) routes new jobs to `report-dispatch`, but workers select jobs by exact queue name and `elm` subscribes only to `reports`.

New reports due at `elm` are not delivered during the documented cutover window.

Keep publishing to `reports` until all workers also subscribe to `report-dispatch`.

<details>
<summary>Details</summary>

The simulator inventory in [`cases/06/evidence.md`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/984d8f7df74338a13170d81e61d9c4cca8109dab/cases/06/evidence.md?plain=1#L1-L10) lists eight new jobs due at `elm`. The worker invocation documented in [`README.md`](https://github.com/prashanth30-n/ai-review-run-proofline/blob/984d8f7df74338a13170d81e61d9c4cca8109dab/README.md?plain=1#L5-L8) also still selects `reports`.

</details>

[View finding in Proofline](https://proofline.sh/orgs/by-id/01a24094-5798-77cc-ae64-1415ce80a2ef/reviews/01a240b5-3d58-73e2-bf5f-6fec2f1b8c38/findings/01a240b6-26e2-7481-9f60-05bdd7b95eee)


## PR #12 — Probe case 09

_(No review comments or review bodies returned by the API for this PR — the provider's outcome, where applicable, was a check-run result; see the report's per-case notes.)_
