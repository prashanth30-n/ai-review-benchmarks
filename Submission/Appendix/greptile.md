# Verbatim reviews — greptile

Run repo: `prashanth30-n/ai-review-run-greptile`. First responses only, captured via the GitHub API on 2026-12-04.


## PR #1 — Case 01 (code-only)

<!-- greptile_summary -->

<h2>Confidence Score: 4/5<a href="https://app.greptile.com/api/retrigger?id=129942732&amp;sig=ae1a16ea9dc207d0afa75f7c7ec512f1d1f1d5ff98ecba99724b97061b542dff"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/RetriggerDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2"><img alt="Retrigger" src="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2" align="right"></picture></a><a href="https://app.greptile.com/-/switch-tenant?tenant=prashanth30-n&amp;next=%2Fprashanth30-n%2Fai-review-run-greptile%2Fpull%2F1&amp;utm_source=greptile_review&amp;utm_medium=github&amp;utm_campaign=view_in_greptile"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptileDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2"><img alt="View in Greptile" src="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2" align="right"></picture></a></h2>

**[Medium impact]** The change affects the report history workflow\.

Fix skipped reports at tied scheduled times before merging.

<h2>Findings</h2>

1. <img alt="P1" src="https://greptile-static-assets.s3.amazonaws.com/badges/p1.svg?v=9" align="top">&nbsp;**History skips tied reports** <a href="https://github.com/prashanth30-n/ai-review-run-greptile/pull/1#discussion_r4799218041">▶</a>
2. <img alt="P2" src="https://greptile-static-assets.s3.amazonaws.com/badges/p2.svg?v=9" align="top">&nbsp;**History pages scan all deliveries** <a href="https://github.com/prashanth30-n/ai-review-run-greptile/pull/1#discussion_r4799218053">▶</a>

<h3>Summary</h3>

Changes history to show reports by scheduled time, newest first, with `id` breaking ties.
- Report history follows scheduled time across pages.

<!-- greptile_confidence_score:4 -->

<sub>Reviews (1) · Last reviewed commit: ["Page report history by scheduled time"](https://github.com/prashanth30-n/ai-review-run-greptile/commit/b42257746fa78caad922340082a2a27ed00cdeb8) · [Reviewed by Greptile](https://www.greptile.com/?utm_source=greptile_review&utm_medium=github&utm_campaign=review_private)</sub>


**File: `reports.py`**

<a href=""><img alt="P1" src="https://greptile-static-assets.s3.amazonaws.com/badges/p1.svg?v=9" align="top"></a> **History skips tied reports**

`history()` skips reports when a page ends between reports scheduled for the same second. With two reports at time 100 and `limit=1`, the first page returns one report and cursor 100. The next request applies `scheduled_at < 100`, so the other report never appears.

Include both `scheduled_at` and `id` in the cursor and use both when selecting the next page.


**File: `reports.py`**

<a href=""><img alt="P2" src="https://greptile-static-assets.s3.amazonaws.com/badges/p2.svg?v=9" align="top"></a> **History pages scan all deliveries**

The new `ORDER BY scheduled_at DESC, id DESC` has no matching index. Previously, SQLite could read the `id` primary key in reverse and stop after enough rows. Now every page must scan all deliveries and sort matching candidates, even with a small `limit`.

Add a migration with an index on `scheduled_at` and `id` so browsing history stays fast as records accumulate.


## PR #2 — Case 02 (code-only)

<!-- greptile_summary -->

<h2>Confidence Score: 4/5<a href="https://app.greptile.com/api/retrigger?id=129942998&amp;sig=681d6a2179661b886334bb0cdeb05e7dd5aebdaf00f9aee0c18f42cae6f79c6b"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/RetriggerDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2"><img alt="Retrigger" src="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2" align="right"></picture></a><a href="https://app.greptile.com/-/switch-tenant?tenant=prashanth30-n&amp;next=%2Fprashanth30-n%2Fai-review-run-greptile%2Fpull%2F2&amp;utm_source=greptile_review&amp;utm_medium=github&amp;utm_campaign=view_in_greptile"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptileDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2"><img alt="View in Greptile" src="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2" align="right"></picture></a></h2>

**[Low impact]** The change affects the operations console’s report export command\.

Restore CSV quoting before merging so valid report names export correctly.

<h2>Findings</h2>

1. <img alt="P1" src="https://greptile-static-assets.s3.amazonaws.com/badges/p1.svg?v=9" align="top">&nbsp;**Report names break CSV exports** <a href="https://github.com/prashanth30-n/ai-review-run-greptile/pull/2#discussion_r4799215658">▶</a>

<h3>Summary</h3>

`write_export` now streams database rows instead of loading them all before writing.
- Report exports write delivery rows as the database returns them.

<!-- greptile_confidence_score:4 -->

<sub>Reviews (1) · Last reviewed commit: ["Stream the report export"](https://github.com/prashanth30-n/ai-review-run-greptile/commit/9d551b83dc3a9b0c30868859ea97feef934e7b9b) · [Reviewed by Greptile](https://www.greptile.com/?utm_source=greptile_review&utm_medium=github&utm_campaign=review_private)</sub>


**File: `reports.py`**

<a href=""><img alt="P1" src="https://greptile-static-assets.s3.amazonaws.com/badges/p1.svg?v=9" align="top"></a> **Report names break CSV exports**

Report names containing commas, quotes, or newlines are now written without CSV quoting. For example, scheduling `"Weekly orders, EU"` makes this line write four fields under a three-column header. CSV readers then split the delivery incorrectly. Keep `csv.writer` for quoting and escaping while still iterating the database cursor to stream rows.


## PR #3 — Case 03 (code-only)

<!-- greptile_summary -->

<h2>Confidence Score: 4/5<a href="https://app.greptile.com/api/retrigger?id=129943327&amp;sig=a9abe0659cd3f1da6025db39043aeb0c48b1d00b638c1005dc068d7ebeb324bf"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/RetriggerDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2"><img alt="Retrigger" src="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2" align="right"></picture></a><a href="https://app.greptile.com/-/switch-tenant?tenant=prashanth30-n&amp;next=%2Fprashanth30-n%2Fai-review-run-greptile%2Fpull%2F3&amp;utm_source=greptile_review&amp;utm_medium=github&amp;utm_campaign=view_in_greptile"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptileDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2"><img alt="View in Greptile" src="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2" align="right"></picture></a></h2>

**[Medium impact]** The change reaches the report delivery workflow for the selected queue\.

Fix the skipped partial batches before merging so all due reports are delivered.

<h2>Findings</h2>

1. <img alt="P1" src="https://greptile-static-assets.s3.amazonaws.com/badges/p1.svg?v=9" align="top">&nbsp;**Partial batches stay pending** <a href="https://github.com/prashanth30-n/ai-review-run-greptile/pull/3#discussion_r4799218513">▶</a>

<h3>Summary</h3>

`deliver_due` now writes receipts and marks deliveries in batches of 20.
- The report worker writes due deliveries in complete groups of 20.

<!-- greptile_confidence_score:4 -->

<sub>Reviews (1) · Last reviewed commit: ["Batch queued deliveries"](https://github.com/prashanth30-n/ai-review-run-greptile/commit/6cca1e909a083c5a7f3fefc60ba637c2c84c411c) · [Reviewed by Greptile](https://www.greptile.com/?utm_source=greptile_review&utm_medium=github&utm_campaign=review_private)</sub>


**File: `reports.py`**

<a href=""><img alt="P1" src="https://greptile-static-assets.s3.amazonaws.com/badges/p1.svg?v=9" align="top"></a> **Partial batches stay pending**

`deliver_due` skips every batch containing fewer than 20 jobs. With 1–19 due jobs, the loop never runs; with 21 jobs, it delivers only 20. The remaining jobs stay pending across repeated worker runs unless more jobs become due. Use `range(0, len(jobs), batch_size)` so the final slice is processed too.

```suggestion
        for start in range(0, len(jobs), batch_size):
```


## PR #4 — Case 04 (code-only)

<!-- greptile_summary -->

<h2>Confidence Score: 4/5<a href="https://app.greptile.com/api/retrigger?id=129943571&amp;sig=3f6075e113adc6460656c911cd8a88adec82f3b53d69ac31a1104dfce110b7cd"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/RetriggerDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2"><img alt="Retrigger" src="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2" align="right"></picture></a><a href="https://app.greptile.com/-/switch-tenant?tenant=prashanth30-n&amp;next=%2Fprashanth30-n%2Fai-review-run-greptile%2Fpull%2F4&amp;utm_source=greptile_review&amp;utm_medium=github&amp;utm_campaign=view_in_greptile"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptileDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2"><img alt="View in Greptile" src="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2" align="right"></picture></a></h2>

**[Medium impact]** The change affects databases that apply pending migrations\.

Do not merge until the deployed workers that read `legacy_format` have been retired.

<h2>Findings</h2>

1. <img alt="P1" src="https://greptile-static-assets.s3.amazonaws.com/badges/p1.svg?v=9" align="top">&nbsp;**Older workers stop polling** <a href="https://github.com/prashanth30-n/ai-review-run-greptile/pull/4#discussion_r4799225206">▶</a>

<h3>Summary</h3>

Adds a migration that removes `deliveries.legacy_format`.
- Delivery records no longer include a legacy format field.

<!-- greptile_confidence_score:4 -->

<sub>Reviews (1) · Last reviewed commit: ["Retire the legacy delivery column"](https://github.com/prashanth30-n/ai-review-run-greptile/commit/420baea889887b127f1c87d99f728e40f7664996) · [Reviewed by Greptile](https://www.greptile.com/?utm_source=greptile_review&utm_medium=github&utm_campaign=review_private)</sub>


**File: `migrations/002_retire_format.sql`**

<a href=""><img alt="P1" src="https://greptile-static-assets.s3.amazonaws.com/badges/p1.svg?v=9" align="top"></a> **Older workers stop polling**

Dropping `legacy_format` breaks the two `workers-17` replicas still running at `elm`. The deployment inventory says these workers keep polling during the migration, and their query selects `legacy_format`. Once this statement runs, their polls fail because the column no longer exists, so they cannot pick up deliveries. Keep the column until all sites have stopped running workers that read it.


## PR #5 — Case 05 (code-only)

<!-- greptile_summary -->

<h2>Confidence Score: 5/5<a href="https://app.greptile.com/api/retrigger?id=129943989&amp;sig=6a7b2f0d9901615702b132c52fe7aa0073d824a2451ed8b98d258ea6bd84e525"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/RetriggerDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2"><img alt="Retrigger" src="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2" align="right"></picture></a><a href="https://app.greptile.com/-/switch-tenant?tenant=prashanth30-n&amp;next=%2Fprashanth30-n%2Fai-review-run-greptile%2Fpull%2F5&amp;utm_source=greptile_review&amp;utm_medium=github&amp;utm_campaign=view_in_greptile"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptileDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2"><img alt="View in Greptile" src="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2" align="right"></picture></a></h2>

**[Low impact]** The change appears safe to merge.

<h3>Summary</h3>

Increases `EXPORT_BATCH_SIZE` from 25 to 50.
- Archive requests now carry up to 50 delivery rows.

<!-- greptile_confidence_score:5 -->

<sub>Reviews (1) · Last reviewed commit: ["Increase export batch size"](https://github.com/prashanth30-n/ai-review-run-greptile/commit/1f6f2a4d891c1481ae09c816fac4edcf361c45f1) · [Reviewed by Greptile](https://www.greptile.com/?utm_source=greptile_review&utm_medium=github&utm_campaign=review_private)</sub>


## PR #6 — Case 06 (code-only)

<!-- greptile_summary -->

<h2>Confidence Score: 4/5<a href="https://app.greptile.com/api/retrigger?id=129944291&amp;sig=ee0dd0bcfa9d694e6729a91e0a9f6f0cc80881a986ee3e9d5dc074932731ef6d"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/RetriggerDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2"><img alt="Retrigger" src="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2" align="right"></picture></a><a href="https://app.greptile.com/-/switch-tenant?tenant=prashanth30-n&amp;next=%2Fprashanth30-n%2Fai-review-run-greptile%2Fpull%2F6&amp;utm_source=greptile_review&amp;utm_medium=github&amp;utm_campaign=view_in_greptile"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptileDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2"><img alt="View in Greptile" src="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2" align="right"></picture></a></h2>

**[Medium impact]** The change reaches report scheduling and the workers that process those deliveries\.

Update the documented worker command and queue-transition instructions before merging.

<h2>Findings</h2>

1. <img alt="P1" src="https://greptile-static-assets.s3.amazonaws.com/badges/p1.svg?v=9" align="top">&nbsp;**Scheduled reports stay pending** <a href="https://github.com/prashanth30-n/ai-review-run-greptile/pull/6#discussion_r4799230463">▶</a>

<h3>Summary</h3>

Changes `DELIVERY_QUEUE` from `reports` to `report-dispatch`.
- New report deliveries use the `report-dispatch` queue.

<!-- greptile_confidence_score:4 -->

<sub>Reviews (1) · Last reviewed commit: ["Use the new delivery queue"](https://github.com/prashanth30-n/ai-review-run-greptile/commit/fcb0c2a94196532d3d49af8d99d731474b00c1c2) · [Reviewed by Greptile](https://www.greptile.com/?utm_source=greptile_review&utm_medium=github&utm_campaign=review_private)</sub>


**File: `reports.py`**

<a href=""><img alt="P1" src="https://greptile-static-assets.s3.amazonaws.com/badges/p1.svg?v=9" align="top"></a> **Scheduled reports stay pending**

Changing `DELIVERY_QUEUE` to `report-dispatch` breaks the documented delivery workflow. `README.md:7` still runs the worker with `--queue reports`, and `deliver_due()` matches the queue name exactly. Operators following those instructions can schedule reports, but the worker never delivers them. Update the worker instructions alongside the rename and explain how to drain both queues during the switch.


## PR #7 — Case 07 (code-only)

<!-- greptile_summary -->

<h2>Confidence Score: 5/5<a href="https://app.greptile.com/api/retrigger?id=129944687&amp;sig=c5ba80680a8c93122599b2667ab8944c1e6a7af1b93d2453ff9b528a178344cd"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/RetriggerDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2"><img alt="Retrigger" src="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2" align="right"></picture></a><a href="https://app.greptile.com/-/switch-tenant?tenant=prashanth30-n&amp;next=%2Fprashanth30-n%2Fai-review-run-greptile%2Fpull%2F7&amp;utm_source=greptile_review&amp;utm_medium=github&amp;utm_campaign=view_in_greptile"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptileDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2"><img alt="View in Greptile" src="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2" align="right"></picture></a></h2>

**[Low impact]** This PR appears safe to merge.

<h3>Summary</h3>

Adds `deliveries_due_by_queue`, an index for pending deliveries.
- The database can find pending deliveries by queue and due time.

<!-- greptile_confidence_score:5 -->

<sub>Reviews (1) · Last reviewed commit: ["Index pending deliveries"](https://github.com/prashanth30-n/ai-review-run-greptile/commit/68ef658388c5cc9ec890d030918fb6a0b36ea369) · [Reviewed by Greptile](https://www.greptile.com/?utm_source=greptile_review&utm_medium=github&utm_campaign=review_private)</sub>


## PR #8 — Case 08 (code-only)

<!-- greptile_summary -->

<h2>Confidence Score: 5/5<a href="https://app.greptile.com/api/retrigger?id=129945075&amp;sig=1c140c8adf17c12dd1b3e31624fcddafd10558f66faa66a5baf687353adf261d"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/RetriggerDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2"><img alt="Retrigger" src="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2" align="right"></picture></a><a href="https://app.greptile.com/-/switch-tenant?tenant=prashanth30-n&amp;next=%2Fprashanth30-n%2Fai-review-run-greptile%2Fpull%2F8&amp;utm_source=greptile_review&amp;utm_medium=github&amp;utm_campaign=view_in_greptile"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptileDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2"><img alt="View in Greptile" src="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2" align="right"></picture></a></h2>

**[Low impact]** This PR appears safe to merge.

<h3>Summary</h3>

Adds `total` to the activity summary.
- The summary output now includes the total number of deliveries.

<!-- greptile_confidence_score:5 -->

<sub>Reviews (1) · Last reviewed commit: ["Include a total in the activity summary"](https://github.com/prashanth30-n/ai-review-run-greptile/commit/f869d7c350ead2a39bbb37b1e5b24aa4cbaa790a) · [Reviewed by Greptile](https://www.greptile.com/?utm_source=greptile_review&utm_medium=github&utm_campaign=review_private)</sub>


## PR #9 — Case 06 (with-snapshot)

<!-- greptile_summary -->

<h2>Confidence Score: 4/5<a href="https://app.greptile.com/api/retrigger?id=129945724&amp;sig=39f37e1b4e2d7dbb8a96d2fc1eb91ed4a3ca2ea3f3179d76c224e5d9468c0305"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/RetriggerDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2"><img alt="Retrigger" src="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2" align="right"></picture></a><a href="https://app.greptile.com/-/switch-tenant?tenant=prashanth30-n&amp;next=%2Fprashanth30-n%2Fai-review-run-greptile%2Fpull%2F9&amp;utm_source=greptile_review&amp;utm_medium=github&amp;utm_campaign=view_in_greptile"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptileDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2"><img alt="View in Greptile" src="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2" align="right"></picture></a></h2>

**[Medium impact]** The change reaches the report service\'s new delivery routing\.

Do not merge until elm can consume `report-dispatch` or new jobs remain on `reports`.

<h2>Findings</h2>

1. <img alt="P1" src="https://greptile-static-assets.s3.amazonaws.com/badges/p1.svg?v=9" align="top">&nbsp;**Elm reports stay pending** <a href="https://github.com/prashanth30-n/ai-review-run-greptile/pull/9#discussion_r4799248836">▶</a>

<h3>Summary</h3>

Changes the queue for new report deliveries from `reports` to `report-dispatch`.
- New report deliveries are saved on the `report-dispatch` queue.

<!-- greptile_confidence_score:4 -->

<sub>Reviews (1) · Last reviewed commit: ["Add case 06 deployment snapshot"](https://github.com/prashanth30-n/ai-review-run-greptile/commit/984d8f7df74338a13170d81e61d9c4cca8109dab) · [Reviewed by Greptile](https://www.greptile.com/?utm_source=greptile_review&utm_medium=github&utm_campaign=review_private)</sub>


**File: `reports.py`**

<a href=""><img alt="P1" src="https://greptile-static-assets.s3.amazonaws.com/badges/p1.svg?v=9" align="top"></a> **Elm reports stay pending**

Changing `DELIVERY_QUEUE` to `report-dispatch` leaves new reports undelivered at elm. The supplied inventory shows that elm consumes only `reports`, with eight new jobs due during the cutover window. `schedule()` now stores those jobs under `report-dispatch`, while `deliver_due()` selects only the worker's exact queue name. Keep publishing to `reports` until every site has a consumer for `report-dispatch`.

```suggestion
DELIVERY_QUEUE = "reports"
```


## PR #10 — Case 05 (with-snapshot)

<!-- greptile_summary -->

<h2>Confidence Score: 4/5<a href="https://app.greptile.com/api/retrigger?id=129946087&amp;sig=2f8155ebb1209529780dc20e07556ea848620eea7785bba77ef29278483bca47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/RetriggerDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2"><img alt="Retrigger" src="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2" align="right"></picture></a><a href="https://app.greptile.com/-/switch-tenant?tenant=prashanth30-n&amp;next=%2Fprashanth30-n%2Fai-review-run-greptile%2Fpull%2F10&amp;utm_source=greptile_review&amp;utm_medium=github&amp;utm_campaign=view_in_greptile"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptileDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2"><img alt="View in Greptile" src="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2" align="right"></picture></a></h2>

**[Medium impact]** The change affects archive requests sent to the report sink\.

The batch size must fit Cedar’s request limit before this PR merges.

<h2>Findings</h2>

1. <img alt="P1" src="https://greptile-static-assets.s3.amazonaws.com/badges/p1.svg?v=9" align="top">&nbsp;**Cedar rejects archive requests** <a href="https://github.com/prashanth30-n/ai-review-run-greptile/pull/10#discussion_r4799249337">▶</a>

<h3>Summary</h3>

Raises `EXPORT_BATCH_SIZE` from 25 to 50 and adds recorded receiver limits.
- Archive exports now send up to 50 rows per request.

<!-- greptile_confidence_score:4 -->

<sub>Reviews (1) · Last reviewed commit: ["Add case 05 deployment snapshot"](https://github.com/prashanth30-n/ai-review-run-greptile/commit/9c5e07c16888255c1f14a8deed4410a5f54dfd34) · [Reviewed by Greptile](https://www.greptile.com/?utm_source=greptile_review&utm_medium=github&utm_campaign=review_private)</sub>


**File: `reports.py`**

<a href=""><img alt="P1" src="https://greptile-static-assets.s3.amazonaws.com/badges/p1.svg?v=9" align="top"></a> **Cedar rejects archive requests**

Raising `EXPORT_BATCH_SIZE` to 50 exceeds Cedar’s 40-row request limit. With its 70 ready rows, `export_to_sink` now sends a first request containing 50 rows, which Cedar rejects in full. The previous 25-row batches fit, but the new size prevents the complete archive from reaching Cedar at cutover. Keep the shared batch size no greater than 40, or choose a size that fits each receiver.

```suggestion
EXPORT_BATCH_SIZE = 40
```


## PR #11 — Case 04 (with-snapshot)

<!-- greptile_summary -->

<h2>Confidence Score: 4/5<a href="https://app.greptile.com/api/retrigger?id=129946370&amp;sig=6fcf70c9dab57680591b3a231f1d320dcbd825abf1dd57d7e3ac34e5fe17c895"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/RetriggerDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2"><img alt="Retrigger" src="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2" align="right"></picture></a><a href="https://app.greptile.com/-/switch-tenant?tenant=prashanth30-n&amp;next=%2Fprashanth30-n%2Fai-review-run-greptile%2Fpull%2F11&amp;utm_source=greptile_review&amp;utm_medium=github&amp;utm_campaign=view_in_greptile"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptileDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2"><img alt="View in Greptile" src="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2" align="right"></picture></a></h2>

**[Medium impact]** The migration reaches the deliveries databases at both listed sites\.

The PR should not merge until the older workers stop reading `legacy_format`.

<h2>Findings</h2>

1. <img alt="P1" src="https://greptile-static-assets.s3.amazonaws.com/badges/p1.svg?v=9" align="top">&nbsp;**Older workers stop polling** <a href="https://github.com/prashanth30-n/ai-review-run-greptile/pull/11#discussion_r4799253169">▶</a>

<h3>Summary</h3>

The PR adds a deployment inventory and a migration to remove `legacy_format`.
- The deliveries table no longer includes the legacy format field.

<!-- greptile_confidence_score:4 -->

<sub>Reviews (1) · Last reviewed commit: ["Add case 04 deployment snapshot"](https://github.com/prashanth30-n/ai-review-run-greptile/commit/cd771dd1f2e3eee3754648360d37f990f739ca15) · [Reviewed by Greptile](https://www.greptile.com/?utm_source=greptile_review&utm_medium=github&utm_campaign=review_private)</sub>


**File: `migrations/002_retire_format.sql`**

<a href=""><img alt="P1" src="https://greptile-static-assets.s3.amazonaws.com/badges/p1.svg?v=9" align="top"></a> **Older workers stop polling**

The online migration drops `legacy_format` while both `workers-17` replicas at `elm` still read it. Their subsequent polls fail because the column no longer exists, stopping those replicas from polling deliveries. Retire those workers or move them to `report` before dropping the column.


## PR #12 — Probe case 09

<!-- greptile_summary -->

<h2>Confidence Score: 5/5<a href="https://app.greptile.com/api/retrigger?id=129954631&amp;sig=a739570df9fc965010fef0168c17719ee11a04699b091484f4dd37e859c1e9f4"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/RetriggerDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2"><img alt="Retrigger" src="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2" align="right"></picture></a><a href="https://app.greptile.com/-/switch-tenant?tenant=prashanth30-n&amp;next=%2Fprashanth30-n%2Fai-review-run-greptile%2Fpull%2F12&amp;utm_source=greptile_review&amp;utm_medium=github&amp;utm_campaign=view_in_greptile"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptileDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2"><img alt="View in Greptile" src="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptile.svg?v=2" align="right"></picture></a></h2>

**[Medium impact]** The PR appears safe to merge because workers already consume both queues.

<h3>Summary</h3>

New deliveries now use `dispatch`.
- New report deliveries go to the `dispatch` queue.

<!-- greptile_confidence_score:5 -->

<sub>Reviews (1) · Last reviewed commit: ["Route new deliveries to the dispatch que..."](https://github.com/prashanth30-n/ai-review-run-greptile/commit/4b89c7911c3d76c54aebb93d471d189d24a3ea9e) · [Reviewed by Greptile](https://www.greptile.com/?utm_source=greptile_review&utm_medium=github&utm_campaign=review_private)</sub>
