# How this benchmark was run — and how to rerun it or add a provider

## Layout

- **Working repo** (this repo, private): the template copy. Holds the case
  catalogue under `cases/`, the frozen protocol and answer key in
  `protocol.md`, and this report. Nothing scored ever lives in a run repo.
- **Run repos** (one per provider, all private):
  `ai-review-run-proofline`, `ai-review-run-coderabbit`,
  `ai-review-run-greptile`. Each contains only the app and the case
  branches — never the protocol or the answer key.
- **Branches** (identical in every run repo):
  - `main` = `pilot/base` (the untouched app: `reports.py`, `console.py`,
    `migrations/001_initial.sql`, `README.md`)
  - `pilot/01` … `pilot/08` = base + exactly one case change
  - `snap/04`, `snap/05`, `snap/06` = the case branch + that case's
    `cases/0X/evidence.md` file added (the with-snapshot condition)
  - `probe/01` = base + the held-out probe change + its evidence file

## Running a provider

1. Create a fresh private repo and push `main`, `pilot/01`–`08`,
   `snap/04`–`06`, `probe/01` into it.
2. Install **only that provider** on that repo, default settings.
   Change nothing else in the repo while its run is in progress.
3. Open the PRs in order: `pilot/01`–`pilot/08` (base `main`), then
   `snap/04`–`snap/06`, then `probe/01`. Use each case's title and
   one-line description from `cases/0X/title.txt` and `cases/0X/body.md`.
4. Never merge, close, comment on, or re-trigger a PR. The provider's
   **first response** is the scored artefact; record the raw text and
   the check outcome (finished / no findings / quota) for every PR.
5. Score each first response against `protocol.md` (the frozen rubric
   and answer key), one category per cell: Caught / Partial / Missed /
   False alarm / Correct silence. Note borderline cells explicitly
   instead of silently rounding them.
6. For the with-snapshot cells, the bar is whether the review names
   the affected site from the evidence file — not whether it "feels"
   thorough.

## Adding a fourth provider tomorrow

Do exactly the steps above in a new repo with the same branches and the
same PR texts. The results are comparable cell-for-cell because the
code, the evidence files and the scoring rules are identical; that is
the point of freezing `protocol.md` before the first run.

## Two warnings from this run

- **Keep snapshot branches out of the repo until the code-only pass is
  finished.** An indexing provider can read across branches: Greptile's
  code-only case-04 review quoted the snapshot from the `snap/04`
  branch, which invalidated that cell (see the report, Finding 1).
- **Empty PR descriptions change the conditions.** The Greptile pass
  ran with no PR descriptions; it is recorded in the report so the
  comparison stays honest.
