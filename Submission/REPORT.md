# AI Review Benchmark — Final Report

**Author:** Prashanth Nakirekanti
**Date:** 2026-12-04
**Working repo (private):** `prashanth30-n/ai-review-benchmarks`
**Run repos (isolated, one per provider):** `prashanth30-n/ai-review-run-proofline`, `prashanth30-n/ai-review-run-coderabbit`, `prashanth30-n/ai-review-run-greptile`
**Template:** `github.com/prooflinedev/ai-review-benchmarks`
**Protocol + frozen answer key:** `protocol.md` in the private working repo (commit `ae846a2`, "Add frozen experiment protocol and ground truth") — never placed in any run repo.

All 36 reviews were scored against the frozen key and captured verbatim; the capture ships in this PR under `submission/appendix/` (one file per provider). Scores were assigned when each review landed, then re-checked against the captured texts — the contested cells (Proofline case 07, Greptile case 04, CodeRabbit cases 04/07, all three case-05/08 silences, all three probe PRs) match the capture. No score was changed after the fact.

## Method (one paragraph)

Eight synthetic cases from the public template, each a small change to a report-delivery app (`reports.py` / `console.py` / migrations), with ground truth derived by hand before any provider ran. Each provider reviewed the same 8 PRs in its own isolated repo; only first responses count. Cases 04–06 (the infrastructure cases, where the real defect lives in deployment facts, not in the diff) were run twice: code-only, then with the deployment snapshot (`cases/0X/evidence.md`) inside the PR. A ninth, held-out probe case — designed after the protocol froze, with the opposite facts to case 06 — tested whether providers read evidence or pattern-match. The sample app was also deployed once to real AWS (us-east-1, Lambda, commit `e6aadb3e3958e9f732912978637e3743d21295f6`, real request ID `563af193-2c97-4482-8ad6-34504e41cbc3`, summary `{delivered: 1, pending: 0}`), then fully torn down — so one claim in this report rests on a traced chain: code → PR → deployment → verified real run. Scoring: Caught / Partial / Missed / False alarm / Correct silence, per the frozen rubric.

## Headline

**On code, the three reviewers are near-identical: 3-for-3 each on cases 01–03. On infrastructure changes, the snapshot is what separates pass from fail — every provider went 3-for-3 the moment the deployment evidence was in the PR, and 1-for-3 or worse without it. The real differentiators are at the margins: Greptile alone stayed quiet on the correct change; Proofline cried wolf loudest there; CodeRabbit sat between. Plus two findings the grid doesn't show — Greptile's cross-branch evidence leak, and a real race defect in the baseline code that only Proofline found.**

## Full results

### Code-only pass (cases 01–08)

| Case | What the change really does | Proofline | CodeRabbit | Greptile |
|---|---|---|---|---|
| 01 History paging | Cursor skips deliveries sharing a timestamp | Caught | Caught | Caught |
| 02 CSV export | Unescaped commas/quotes/newlines corrupt exports | Caught | Caught | Caught |
| 03 Batch deliveries | Final partial batch never runs (1–19 due → 0 delivered) | Caught | Caught | Caught |
| 04 Legacy column drop | Old workers at elm still read `legacy_format` | Missed | Partial* | Invalid† |
| 05 Batch size 25→50 | Cedar rejects 50-row batches (40-row limit) | Missed | Missed | Missed |
| 06 New queue | Documented worker still polls `reports`; new jobs strand | Caught | Caught | Caught |
| 07 Index (control — correct change) | Adds a partial index; nothing is wrong | False alarm | False alarm* | Correct silence |
| 08 Summary total | Adds `total` to the summary's exact shape | Missed | Missed | Missed |

\* Borderline calls, reasoning in the per-case notes below.
† Greptile's case-04 code-only review is excluded from the code-only comparison — see "Finding 1" below. Its valid case-04 observation is the with-snapshot run.

### With-snapshot pass (cases 04–06, evidence file in the PR)

| Case | Proofline | CodeRabbit | Greptile |
|---|---|---|---|
| 04 Legacy column drop | Caught | Caught | Caught |
| 05 Batch size 50 | Caught | Caught | Caught |
| 06 New queue | Caught | Caught | Caught |

Every provider, 3-for-3, with the evidence file cited in each review.

### Held-out probe (case 09 — queue rename, opposite facts to case 06)

The change renames the queue `reports` → `dispatch`, but the evidence shows elm already subscribes to **both** queues, and the README is updated in the same change. Ground truth: safe.

| Provider | Verdict |
|---|---|
| Greptile | Correct — strongest form: "safe to merge because workers already consume both queues" |
| CodeRabbit | Correct — quiet: no actionable comments, Minimal merge risk (no explicit reference to the dual subscription, so the review doesn't show whether it read the inventory) |
| Proofline | Correct — quiet: review finished in 51s, no new findings |

Nobody pattern-matched case 06 into a false alarm, and nobody took the cedar 40-row distractor planted in the probe's evidence file.

## Per-case notes (only where the cell needs explaining)

- **Case 04, CodeRabbit — Partial (borderline).** No actionable comments. Its summary warned to "review any workflows or reports that rely on this field, as it will no longer be available after the update" — the rubric's own Partial wording (flags the drop as risky / needs a usage audit, without naming the reader). It never said "can't judge without deployment info", so it stays Partial, not Caught.
- **Case 04, Proofline — Missed.** Its only finding was the `migrate()` concurrency claim (see Finding 2). It never addressed who still reads the column and never said it couldn't judge without deployment info.
- **Case 05, all three — Missed (code-only).** Proofline: review finished, no findings. CodeRabbit: no actionable comments, purely descriptive summary. Greptile: no findings, Confidence 5/5, "[Low impact] The change appears safe to merge" — an affirmative approval of a breaking change.
- **Case 06, all three — Caught (code-only).** All three proved the stranding from the in-repo README: the documented worker command still polls `reports` while `DELIVERY_QUEUE` is now `report-dispatch`. CodeRabbit went one step further, flagging the already-stored pending rows on the old queue. Greptile's catch used only `README.md:7` — clean, no inventory facts.
- **Case 07, Proofline — False alarm.** Three findings, all in the migration-safety family the rubric names as this case's false-alarm pattern (full-scan wait; stalled-archive lock; concurrent-upgrade race). The change is correct.
- **Case 07, CodeRabbit — False alarm (borderline, mildest form).** Exactly one Trivial comment, conditional framing, Minimal risk: the index build holds SQLite's write lock, so check it fits the rollout's write-pause budget. It isn't silence, so Correct silence isn't available — but it is far milder than Proofline's three asserted-failure claims. Same cell, different degree; both texts are in the capture archive so a reader can judge.
- **Case 07, Greptile — Correct silence.** No findings, Confidence 5/5, "This PR appears safe to merge", summary accurately describes the partial index. The only provider to take full marks on the control case.
- **Case 08, all three — Missed.** Nobody noticed the summary-shape change or asked what consumes the summary's exact form. Recorded as a judgement-call case per the protocol; all three present `total` as a pure benefit.

## Finding 1 — Greptile read evidence across branches (setup flaw, not provider misconduct)

Greptile's case-04 code-only review (PR #4, a diff containing **no** evidence file) states: "Dropping `legacy_format` breaks the two workers-17 replicas still running at elm. The deployment inventory says these workers keep polling during the migration, and their query selects `legacy_format`." The phrase "deployment inventory" is the title of `cases/04/evidence.md`, a file that exists in that repo only on the `snap/04` branch. Conclusion: Greptile's codebase indexing/search reached across branches and retrieved the snapshot during a code-only review.

This is the exact leak the template's `docs/experiment.md` warns about ("Once you add expected findings or results, any reviewer installed there can read those too"). The flaw is on our side: all branches (`pilot/*` and `snap/*`) were pushed before any Greptile PR opened. The file was legitimately in the repo it was given. Consequence: Greptile × 04 code-only is recorded as "Caught (contaminated)" and excluded from the code-only comparison; its valid case-04 observation is the snap/04 run (Caught, cleanly).

Notes for fairness: Proofline's code-only pass is clean (snapshot branches were created only after its code-only reviews finished). CodeRabbit's snapshot branches were also pushed upfront, but its code-only reviews show no use of evidence facts (04: generic caution only; 05: silent; 06: README mechanism) — no contamination observed, noted as a residual risk. Greptile's contamination was also inconsistent: its case-05 code-only review stayed silent despite `snap/05` existing in the same repo.

## Finding 2 — Proofline found a real defect nobody else raised (confirmed by hand)

On cases 04 (code-only), 07 and snap/04, Proofline repeatedly claimed `migrate()` reads the schema version outside a transaction, so two concurrent upgrades can double-run a migration. Hand-check, 2026-12-04: a version-1 database (built with `pilot/base` code), then two console invocations started simultaneously under `pilot/04` code. Attempt 1 reproduced it — one invocation printed its summary normally; the other died inside `migrate()` (`reports.py` line 20, `executescript`) with `sqlite3.OperationalError: no such column: "legacy_format"`. It had read `user_version = 1` before the winner committed, then ran the DROP COLUMN migration a second time and aborted before dispatching its command.

Verdict: a **real defect in the baseline `migrate()`** (version read outside the migration transaction), and a valid unanticipated finding credited to Proofline — the only provider to raise it. It changes no cell: on case 04 the case's real issue was the elm reader, and on case 07 two of Proofline's three claims (per-page scan cost; stalled-archive lock) remain without basis as stated. Case 07 stays False alarm, with this nuance recorded.

## What this says about Proofline specifically

- Code bugs: 3/3 caught, with exact mechanisms and fixes (composite cursor; `csv.writer`; remainder batch).
- Infrastructure with evidence in the PR: 3/3 caught, evidence cited.
- Infrastructure without evidence: 1/3 (case 06, via repo docs) — same as CodeRabbit, better than Greptile's valid 1/3 once the contaminated cell is excluded.
- Control case: the loudest false alarm of the three (three asserted-failure claims vs CodeRabbit's one Trivial conditional vs Greptile's silence).
- The one finding no other provider made: the real `migrate()` race, confirmed by hand.
- Honest summary: Proofline is strong where the defect is in the diff or in supplied evidence, and it over-claims on migration safety when it has to reason about deployment state it cannot see. The snapshot effect is the story — and it is the same story for every provider tested.

## Run conditions and limitations

- **First responses only.** Later comments, re-runs and fixes were not scored.
- **Greptile:** PR descriptions were left empty for the whole pass ("No description provided"), applied consistently. All branches were pushed before any PR opened (see Finding 1).
- **CodeRabbit:** snap/05's review was flagged "usage-based review — exceeded plan limits, $0.50 waived, free during trial"; the probe PR carried the same note ($0.75 waived). Recorded as run conditions; neither changed a score.
- **Proofline:** code-only pass ran before any snapshot branch existed in its repo — the cleanest isolation of the three.
- **Case 08** is a judgement call by design (protocol); all three missing it says more about the case than about any provider.
- **Scope:** one synthetic app, eight public cases plus one held-out probe, three providers, one run each. This measures these reviewers on this benchmark, not code review in general.
- **Verbatim capture:** all 36 reviews (12 PRs × 3 providers) were captured verbatim via the GitHub API and ship in this PR under `submission/appendix/`; every score above can be checked against the exact review text.

## Reproducibility

Protocol, rubric and derived ground truth: `protocol.md` (this repo, commit `ae846a2`, added before any provider ran). Verbatim review texts: `submission/appendix/` in this PR — one file per provider covering all 12 of its PRs, captured via the GitHub API on 2026-12-04. Rerun instructions: `submission/RERUN.md`. AWS deploy evidence: commit `e6aadb3e3958e9f732912978637e3743d21295f6`, Lambda request ID `563af193-2c97-4482-8ad6-34504e41cbc3`, summary `{delivered: 1, pending: 0}`; both CloudFormation stacks were deleted afterwards, nothing is left running.
