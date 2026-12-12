# Baseline: debullshitifier

Measured 2026-12-12 at commit `2b5076f2c2e1f56581547cb71f3f4ce497d6b9e9`, clean before this record, repository root as working directory. WSL2 Linux 6.6.87.2 x86_64, Python 3.12.3, standard library only; no dependency lock or setup installation. First run is the first observed invocation, not a controlled cold-cache measurement; later runs are warm. No cache eviction or hosted rerun was performed. All commands exited zero. Times are elapsed seconds, including process startup, on the same tree before adding this record:

| Command | First | Repeat 1 | Repeat 2 |
| --- | ---: | ---: | ---: |
| `python3 scripts/plan_preflight.py --all` | .0335 | .0444 | .0548 |
| `python3 -m unittest discover -s tests -v` | .4340 | .5169 | .4827 |
| `python3 scripts/check_context.py` | .1321 | .1195 | .1467 |
| `python3 scripts/build_context_indexes.py --check` | .0274 | .0318 | .0283 |
| `python3 scripts/check_plan.py` | .0240 | .0218 | .0261 |
| `python3 scripts/check_links.py` | .0324 | .0358 | .0389 |
| `python3 scripts/scan_context_secrets.py` | .0312 | .0339 | .0277 |

The context command starts the four listed checks as separate Python processes. These are local context governance checks, not part of the hosted workflow. The preflight scans `plans/TEMPLATE`, `plans/adopt-plan-preflight`, and `plans/test-ci-coverage`; all reported zero errors and notes. The README describes the reusable prompt and its intended behavior, not an automated product-quality acceptance harness. No live model or vendor call was made. Existing adoption-plan verification is historical evidence, not an additional current CI job.

## Test inventory

`unittest discover` runs 12 tests, all passed, no skips. Stable IDs below are prefixed `test_plan_preflight.`:

- `GraphTests.test_segment_overlap`: 16 glob/path pairs, checked in both argument orders; includes recursive segments, character classes, case sensitivity and conservative glob intersections.
- `GraphTests.test_block_inline_and_quoted_values_parse_the_same`: two distinct parsing forms against a complete expected `Step`.
- `GraphTests.test_transitively_ordered_pairs_are_ignored`; `GraphTests.test_ancestor_of_only_one_member_cannot_witness_a_conflict` (ancestor and descendant subtests); `GraphTests.test_done_or_unknown_dependencies_do_not_connect_live_steps`; `GraphTests.test_dependency_cycle_gets_a_diagnostic`.
- `PreflightCliTests.test_clean_and_done_fixtures_pass` (clean and done subtests); `test_overlap_fails_with_gate_of_one_member`; `test_lane_fails_with_gate_of_independent_step`; `test_note_is_counted_but_visible_only_on_request`; `test_all_checks_only_active_folders_with_steps`; `test_bad_input_exits_two` (no arguments, conflicting arguments, missing folder, missing metadata, invalid UTF-8).

CLI cases test exit codes and diagnostics using distinct subprocesses and fixture trees; graph cases test internal results. These are not interchangeable assertions. The symmetry checks exercise both argument orders; the two parser assertions cover different syntax. No true duplicate assertion identified for removal. No test changes justified by the baseline.

## Cost and reuse assessment

A `cProfile` run of the actual preflight reported nine `Path.read_text` and nine `parse_step` calls, three `analyze` calls, with read and parse each below its .001-second display precision; whole profiled execution was .013 seconds excluding interpreter startup. The nine reads correspond to each current step once. No metadata hashing occurs in this path. Validation and graph analysis are part of each plan scan. `check_plan.py` separately reads step front matter and specs for a different local governance contract; `check_context.py` invokes it through a subprocess. The two gates have independent invocations and processes, so a cross-command snapshot would require a new combined interface or persistent cache, adding invalidation and isolation complexity. The test suite makes 12 CLI subprocess calls across its fixture cases; startup contributes to its elapsed time, but each invocation tests an independent CLI scenario. No measured basis for removing cases or introducing shared loader/cache: recommend a measured no-change decision and retain maintenance guidance. Parser microtimings are limited by profiler rounding; they do not support a precise percentage claim.

## Hosted surface and rules

Workflow `plan-preflight`, events `pull_request` and `push`, job/check `preflight`, `ubuntu-latest`, contents read, checkout pinned to `11d5960a326750d5838078e36cf38b85af677262` with credentials not persisted, then `python3 scripts/plan_preflight.py --all`. No matrix, dependency install, artifact, release or deployment step is configured. Local unittest and context checks are not hosted jobs. No deploy logs apply to this workflow.

Authenticated read-only branch/rules metadata supplied for this baseline reports `main` at the measured commit, protected by repository ruleset 27270368: deletion and non-fast-forward restrictions; pull request with zero approving reviews, code-owner review required, extra approval for unattributed changes, stale-review dismissal and last-push approval disabled, thread resolution not required; merge, squash and rebase allowed. Branch protection required-status contexts/checks are empty, and the returned rules contain no required status-check rule. Thus `preflight` is an executed check, not a required check under these returned rules. Rules may change; refresh for the candidate.

[Main push run 49005752541](https://github.com/dullroar/debullshitifier/actions/runs/49005752541) succeeded on the exact baseline SHA. Job created 17:45:51Z, started 17:46:33Z (42 s queue), completed 17:46:37Z; setup 0 s, checkout 1 s, preflight 0 s at API timestamp resolution, post-checkout 0 s. No dependency or artifact/deploy stages. [PR run 49005622045](https://github.com/dullroar/debullshitifier/actions/runs/49005622045) succeeded on a different SHA; queue 6 s, checkout 1 s, preflight 0 s at the same resolution. These are historical observations, not evidence for a later candidate. No controlled cold hosted setup or raw deploy logs available.
