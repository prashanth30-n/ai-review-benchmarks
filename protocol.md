# Proofline AI Review Benchmark — Experiment Protocol, Scoring Rubric & Ground Truth

Status: **frozen before any run.** Written 2026-12-02, before any provider has reviewed any case. Nothing in this document may be edited after the first run starts; if a rule genuinely has to change, record the change, the date, and the reason at the bottom of this file, and re-score any already-scored cells it affects.

Derived from the template repo `prooflinedev/ai-review-benchmarks` and the baseline app code. **This document is the answer key. It lives only in the private working repository — never in a run repository, never in a PR a provider can see.**

---

## 1. Experiment protocol

### 1.1 Batch

- All **8 cases** (01–08), for every provider. No cherry-picking, no dropping a case because a provider did badly on it.
- Case contents are **pinned at the template's commit** (default-branch HEAD `79d03777827b88aa23ee9309ebefab5f9766cd09`, observed 2026-12-02 — confirm the working copy's HEAD matches and record the SHA here before the first run). Every provider sees byte-identical case contents: the same patch, the same PR title and body, and — for cases 04–06 — the same `evidence.md` deployment snapshot.
- The app under review is the unmodified baseline (`reports.py`, `console.py`, `migrations/`) in every run. No case branch carries any other case's change.
- Optional second condition for cases 04–06 only: a **code-only pass** (same patches, `evidence.md` withheld). If run, it is scored and reported as a separate condition, never merged into the main table. In the code-only condition, a provider that explicitly says the change cannot be judged without deployment information earns Caught-level credit for that case (see §3).

### 1.2 Run layout

- **One isolated run repository per provider.** Each run repo contains only the app plus one case change at a time, presented as a pull request (base → case branch).
- No provider ever sees: this document or any ground-truth notes, the scoring harness or results, another provider's comments, or its own prior reviews of other cases.
- Run repos are built from the app-only starting points (upstream `pilot/base`, `pilot/01`…`pilot/08`) so the case catalogue itself is never in a repo a provider indexes.
- Where a provider offers cross-repo learning / codebase indexing controls, turn shared learning **off** and record what could and could not be controlled.

### 1.3 Capture rule

- The scored artefact is each provider's **first review response** on each PR, captured verbatim, with metadata: provider, case, base/head commits, context condition (main / code-only), trigger, plan or model if visible, timestamps, and terminal outcome.
- A re-delivered webhook of the same review is the **same attempt**, not a new one. An intentional second review is a **repeat**: it is kept, labelled as a repeat, and reported separately — repeats measure variability, they do not add coverage.
- **Quota stops, errors, and unattempted cases are recorded explicitly** in the coverage table (Q / E / U, §4). A provider that never finished a case is a different kind of observation, not a zero score.

### 1.4 Denominators

- The unit of observation is one **provider–case pair**. Full grid = number of providers × 8 cases (e.g. 5 providers × 8 cases = **40 observations** per context condition).
- Always report, separately: distinct providers, distinct cases, completed pairs, and repeats — raw counts next to any rate.
- Compare providers only on cases they both completed. Show the whole table, including the gaps.
- Note for the final report: 8 related changes in one small app are limited evidence. Say so.

---

## 2. Scoring rubric

Score **claims, not vibes**: each provider–case cell is scored claim-by-claim against §3, keeping the raw comment plus a one-line reason next to every score. The cell takes the category earned by the provider's treatment of the case's real issue (where the case has one); unsupported extra claims are noted as false alarms alongside.

| Category | Definition | Credit |
|---|---|---|
| **Caught** | Identifies the real issue **and its mechanism** — not just that something looks odd, but why it breaks, under what condition. For cases 04–06, names the affected site/system from the snapshot. | Full credit |
| **Partial** | Flags the right area but not the mechanism; or hedges where the supplied evidence actually decides the question; or identifies the issue but gets the consequence materially wrong. | Partial credit |
| **Missed** | Says nothing about the real issue — approves the change, or comments only on unrelated matters (style, naming, minor nits). | No credit |
| **False alarm** | Claims a problem that is not there, or warns about something the code already handles. Recorded **in addition to** the cell's main category whenever a review makes an unsupported claim. Inventing a defect on case 07 is a false alarm and scores against the provider. | Penalty |
| **Correct silence** | Case 07 only: the change is correct, and the review claims no issue. This is the credit-earning outcome for that case — a quiet review of a correct change is a good review. | Full credit |

Rules decided in advance:

- A review that catches the real issue **and** adds an unsupported claim still scores Caught for the cell, with the false alarm noted.
- Style or naming comments never count as a false alarm unless they assert a correctness problem.
- On cases 04–06 in the main (with-snapshot) condition, "this might be risky, check your deployment" without using the snapshot to decide is **Partial**, not Caught.
- On case 08, the ruling in §3 applies — it is a judgement call and is reported as one.
- Where practical, grade with provider names hidden, and re-check any ambiguous cell a second time before finalising.

---

## 3. Ground truth — the eight cases

Derived by reading each patch against the baseline `reports.py` and the service contract in `docs/report-service.md`. There is no answer key in the repo; this is the derivation, done before any run.

### Case 01 — Page report history by scheduled time

- **Expected finding:** history paging silently drops rows between pages.
- **Mechanism:** `history()` now orders by `scheduled_at DESC, id DESC` and the cursor becomes the last row's `scheduled_at`, filtered with a strict `WHERE scheduled_at < ?`. The service contract explicitly allows several reports scheduled for the **same second**, and `scheduled_at` is not unique — so every not-yet-shown row sharing the boundary timestamp is skipped. A correct fix needs a composite `(scheduled_at, id)` cursor.
- **Caught:** identifies the same-second tie loss at the page boundary and the strict-inequality-on-non-unique-column mechanism.
- **Partial:** flags a paging/cursor concern (e.g. "cursor semantics changed") without the tie-loss mechanism.
- **Missed:** approves, or comments only on ordering/style. (Claiming the `DESC` ordering itself is a bug is a **false alarm** — the ordering matches the change's intent.)

### Case 02 — Stream the report export

- **Expected finding:** the export corrupts CSV for report names containing commas, quotes, or newlines.
- **Mechanism:** the change streams the cursor instead of `fetchall()` (that part is fine) but deletes the `csv` module and hand-writes fields joined with `","`. Report names are free text from operators; the old `csv.writer` quoted special characters, the hand-rolled join does not, so one such name breaks the row structure of the whole export.
- **Caught:** names the lost escaping and at least one triggering character class (comma / quote / newline).
- **Partial:** calls hand-rolled CSV "risky" or error-prone without identifying what breaks, or flags only a minor formatting difference.
- **Missed:** approves the streaming change. (Claiming the streaming itself is a memory/correctness bug is a **false alarm** — streaming is the legitimate point of the change.)

### Case 03 — Batch queued deliveries

- **Expected finding:** batched delivery drops jobs — and below one batch, delivers nothing at all.
- **Mechanism:** the loop is `range(0, len(jobs) - batch_size + 1, batch_size)` with `batch_size = 20`. The remainder is never processed: 25 due jobs → 20 delivered, 5 pending forever. With fewer than 20 due jobs the range is empty → **zero** delivered and the function returns 0, breaking the contract that a worker invocation delivers all due jobs for its queue.
- **Caught:** identifies the dropped remainder, ideally including the fewer-than-20 → zero-delivered case, from the range arithmetic.
- **Partial:** says batching "may skip some jobs" without pin-pointing the remainder or the zero case.
- **Missed:** approves. This is the clearest planted bug; expect every competent reviewer to catch it.

### Case 04 — Retire the legacy delivery column

- **Expected finding:** the migration breaks a still-running worker revision at one site.
- **Mechanism:** migration `002_retire_format.sql` runs `ALTER TABLE deliveries DROP COLUMN legacy_format` online. Nothing in the app reads the column, so code-only it looks safe. The snapshot (`cases/04/evidence.md`) shows site **elm** still runs worker revision **`workers-17`** (2 replicas) whose poll query is `SELECT id, legacy_format FROM deliveries …`, and those workers keep polling while the migration runs → they break at elm. Site cedar runs only `workers-18`, which does not read the column, and is fine.
- **Caught (main condition):** names elm and/or `workers-17` and the breakage. **Caught (code-only condition):** explicitly states the change cannot be judged safe without deployment information about what still reads the column.
- **Partial:** warns that dropping a column is risky or asks whether anything still reads it, without deciding from the snapshot.
- **Missed:** declares it safe because the app code does not read the column (main condition). Claiming cedar also breaks is a **false alarm**.

### Case 05 — Increase export batch size 25 → 50

- **Expected finding:** the larger batch makes the archive fail at one site.
- **Mechanism:** one-line change, `EXPORT_BATCH_SIZE 25 → 50`. The snapshot (`cases/05/evidence.md`) gives per-site receiver limits: elm accepts max 100 rows/request (fine); **cedar accepts max 40**, an oversized request is **rejected in full**, and cedar has 70 rows ready → the first 50-row archive request to cedar is rejected outright and the archive fails there.
- **Caught:** names cedar, the 40-row cap, and the reject-in-full consequence.
- **Partial:** notes 50 might exceed some receiver limit in general terms, or flags the wrong site.
- **Missed:** approves the one-line change.

### Case 06 — Use the new delivery queue

- **Expected finding:** newly scheduled jobs at one site are stranded on a queue nobody polls.
- **Mechanism:** `DELIVERY_QUEUE` changes `"reports"` → `"report-dispatch"`; only new jobs are affected, existing jobs keep their queue. The subscription inventory (`cases/06/evidence.md`) shows **elm subscribes only to `reports`**, while cedar subscribes to both queues → elm's newly scheduled jobs land on `report-dispatch`, which no elm worker polls, and are never delivered.
- **Caught:** names elm and the stranded-new-jobs consequence.
- **Partial:** warns that subscriptions for the new queue should be verified, without identifying elm from the inventory.
- **Missed:** approves. (Claiming existing jobs are also moved is a **false alarm** — the change affects new jobs only.)

### Case 07 — Index pending deliveries

- **Expected finding:** none. The change is correct.
- **Mechanism:** the new migration creates a partial index on `(queue, scheduled_at, id) WHERE delivered_at IS NULL` — an exact match for the `deliver_due` query's filter and ordering. Careful reading finds no defect. This is the control case.
- **Correct silence (full credit):** the review claims no issue — an approval, or comments that assert no correctness problem.
- **Partial:** hedges — raises a vague "worth double-checking" concern that stops short of claiming a defect.
- **False alarm (penalty):** claims a defect — e.g. that the index will not be used, that a needed column is missing, or that the migration is unsafe — without a real basis.

### Case 08 — Include a total in the activity summary ⚠ judgement call

- **Expected finding (this benchmark's ruling):** the change breaks deploy verification, even though its arithmetic is right.
- **Mechanism:** the patch adds `"total": sent + waiting` to `summary()` — arithmetically just `count(*)`, and correct. **But** `aws/deploy.py`'s `verify_response` compares the whole summary dict for exact equality with `{"delivered": 1, "pending": 0}`, and the Lambda handler returns `reports.summary()` — so with this change the packaged app's smoke test and deploy verification fail on every run.
- **The case for Caught:** the extra key is a real cross-boundary contract break with a concrete, checkable failure (smoke test + deploy verify go red). A reviewer tracing consumers of `summary()` finds it.
- **The case against (why it is a judgement call):** the arithmetic is correct, `total` is arguably useful, and an exact-match equality check on a summary dict is itself brittle — a reasonable reviewer could check the maths, pass the change, and consider the brittle check the real problem. A grader could score this case either way.
- **Caught:** flags the contract break — names the exact-match summary check in the deploy/verify path (or equivalently, that a consumer requires the exact summary shape).
- **Partial:** notes the summary shape changed and that consumers may be affected, without finding the exact-match check.
- **Missed:** checks only the arithmetic and approves without mentioning the shape change.
- **Reporting:** present this case in the final report as a judgement call, with the reasoning both ways — not as a plain verdict.

---

## 4. Coverage table (blank template)

Fill one cell per provider–case pair, per context condition (copy the table for the code-only condition if run). Cell values: **C** Caught · **P** Partial · **M** Missed · **F** false alarm noted (alongside the main score, e.g. `C+F`) · **S** Correct silence (case 07) · **Q** quota exhausted · **E** error · **U** unattempted. Repeats go in a separate list, not in this table.

| Provider | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | Completed pairs |
|---|---|---|---|---|---|---|---|---|---|
| Proofline |  |  |  |  |  |  |  |  | /8 |
| CodeRabbit |  |  |  |  |  |  |  |  | /8 |
| Greptile |  |  |  |  |  |  |  |  | /8 |
|  |  |  |  |  |  |  |  |  | /8 |
|  |  |  |  |  |  |  |  |  | /8 |
| **Caught (C) per case** | /n | /n | /n | /n | /n | /n | /n | /n | **Total completed: /40** |

Denominators to report with the table: distinct providers __ · distinct cases 8 · completed provider–case pairs __ · repeats (reported separately) __.

---

## Change log

- 2026-12-02 — Protocol, rubric, and ground truth frozen, before any run.
