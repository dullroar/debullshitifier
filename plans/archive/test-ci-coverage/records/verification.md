# Local verification

Baseline `2b5076f2c2e1f56581547cb71f3f4ce497d6b9e9`; reviewed snapshot `b1501ffc0465d48d985c8c6d0c1da563e60e456e`; guidance and review record commit `37cadd08d7ee51624ad20483ec8d76e783dab1ec`. The independent review and its limits are in [review](review.md). `git diff` from baseline to `37cadd0` shows no changes to `prompt.md`, `scripts/`, `tests/`, or `.github/`. Thus all original assertions, test inputs, workflow events, pinned action, job permissions and execution behavior remain; see [assertion owners](assertions.md) and [baseline](baseline.md). No coverage percentage was measured. There is no release, deployment, matrix or artifact stage in the existing workflow.

Three paired local runs used Git-rooted scratch checkouts of baseline and `37cadd0` on the same WSL2/Python 3.12.3 environment with `PYTHONDONTWRITEBYTECODE=1`. Each pair ran baseline then candidate; elapsed seconds include process startup:

| Pair | Baseline unittest / preflight / context | Candidate unittest / preflight / context | Baseline total | Candidate total |
| --- | --- | --- | ---: | ---: |
| 1 | .4785 / .0389 / .1122 | .4421 / .0312 / .1170 | .6296 | .5904 |
| 2 | .3951 / .0292 / .1107 | .4204 / .0296 / .1191 | .5350 | .5691 |
| 3 | .4066 / .0312 / .1129 | .3988 / .0317 / .1277 | .5507 | .5582 |

All commands exited zero, unittest ran 12 tests with no skips in each run, and context output named the target plans. Median totals were .5507 s baseline and .5691 s candidate; ranges were .5350–.6296 and .5582–.5904 s. Three samples and run-order effects cannot establish a performance change; no speedup is claimed. These are local, not hosted, times. The first attempted exports lacked Git roots and `check_context.py` selected an ancestor directory; those context results and totals were discarded, then rerun in actual Git checkouts. The timing candidate predates this verification record, so final-candidate local gates must also be run after these edits.

A clean fixture scratch mutation changed one concurrent step's touch to match another and caused preflight to return exit 1 with the intended overlap diagnostic; see [reuse](reuse.md). No assertions were removed. This probe does not cover every possible regression. The independent reviewer reported no material findings and did not run checks or assess model output quality.

Hosted exact-candidate status: **pending**. Baseline hosted success is documented in [baseline](baseline.md); it is not evidence for the later candidate. Refresh the branch rules and inspect the final head, workflow run, checkout and job conclusion before claiming hosted verification or merging. Missing, stale, skipped, neutral and failed checks are not successful evidence. No live prompt evaluation or vendor calls were performed.

## Hosted implementation candidate

[PR #6](https://github.com/dullroar/debullshitifier/pull/6) had base `2b5076f2c2e1f56581547cb71f3f4ce497d6b9e9`, implementation head `8a3fb27d7fea12a666904368521a07131701edf3` and synthetic candidate `e4f533fab38ff39e4ef655db8a0cf295247e75a0`. The candidate had the recorded base and head parents and its tree matched the head tree.

- `.github/workflows/plan-preflight.yml` attempt 1 completed with `preflight` (success). [Actions run](https://github.com/dullroar/debullshitifier/actions/runs/49014636214)

The archive update requires an independent exact-head run before merge. The PR keeps that final hosted result and merge record.
