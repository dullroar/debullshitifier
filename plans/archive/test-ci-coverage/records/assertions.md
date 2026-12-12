# Assertion ownership

No assertions or tests were removed. There are no identified duplicate groups with the same input, observable outcome and boundary; hence there is no removed-to-retained mapping. The table inventories every retained owner. IDs are prefixed `test_plan_preflight.`; all run in the local `python3 -m unittest discover -s tests -v` gate, which passed all 12 tests without skips. The hosted `preflight` job runs only the CLI on repository plans; it does not execute these tests. These owners protect the preflight behavior used by both the hosted job and the local `python3 scripts/plan_preflight.py --all` entry point. The separate `check_context.py` gate is not a consumer of these unittest assertions.

| Retained owner | Invariant / fixture and boundary |
| --- | --- |
| `GraphTests.test_segment_overlap` | Symmetric overlap result for 16 path/glob pairs, including negatives; direct function. |
| `GraphTests.test_block_inline_and_quoted_values_parse_the_same` | Both block and inline quoting parse to the full expected step; direct parser. |
| `GraphTests.test_transitively_ordered_pairs_are_ignored` | Transitive ordering suppresses conflicts; direct graph. |
| `GraphTests.test_ancestor_of_only_one_member_cannot_witness_a_conflict` | Ancestor and descendant cases cannot falsely witness gate conflict; direct graph. |
| `GraphTests.test_done_or_unknown_dependencies_do_not_connect_live_steps` | Done and unknown nodes cannot connect active steps; direct graph. |
| `GraphTests.test_dependency_cycle_gets_a_diagnostic` | Cycle raises a diagnostic; direct graph. |
| `PreflightCliTests.test_clean_and_done_fixtures_pass` | Clean and completed fixtures return zero and exact summary; subprocess CLI. |
| `PreflightCliTests.test_overlap_fails_with_gate_of_one_member` | Overlapping touches produce exit 1 and exact error and remedy; subprocess CLI. |
| `PreflightCliTests.test_lane_fails_with_gate_of_independent_step` | Shared lane and independent controls gate produce exit 1 and exact diagnostic; subprocess CLI. |
| `PreflightCliTests.test_note_is_counted_but_visible_only_on_request` | Safe lane note counted by default and displayed with `--notes`; subprocess CLI. |
| `PreflightCliTests.test_all_checks_only_active_folders_with_steps` | `--all` includes and orders active plans, excludes archive and empty folders; temporary tree and subprocess CLI. |
| `PreflightCliTests.test_bad_input_exits_two` | Invalid arguments, missing directory/front matter and unreadable encoding fail with diagnostics; temporary tree and subprocess CLI. |

These assertions collectively preserve the existing preflight contract for R2 and the full-gate comparison in R4. Positive and negative cases, parser syntaxes, and CLI versus direct-function boundaries remain distinct. The README's prompt contract has no reproducible automated model-quality harness; no quality assertion is inferred. A scratch mutation of a clean fixture's `s3` touch to equal `s2` changed CLI exit 0 to 1 with the expected overlap diagnostic; this exercises the overlap detection behavior, not every assertion or a mutation of the test itself. No removed work requires a retained-assertion mutation proof.
