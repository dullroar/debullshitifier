---
gist: "Read when: you check why the full test level of this repository has its commands, or its proof."
---

# Declaration of the full level

declaration: declared
runner-commit: 5bb81cc414f50849744c0a1faa7911f344621c52
validator: ok
full-level: passed
verdict: fresh

Note: `runner-commit` is the candidate commit that the check ran on, as the step requires a 40-character commit. The runner is at `<runner>`; the scratch is `<scratch>`.

## Commands (`[levels.full]`, `timeout_minutes = 10`)

| Command | Time |
| --- | --- |
| `python3 scripts/plan_preflight.py --all` | 0.0 s |
| `python3 -m unittest discover -s tests -v` | 0.4 s |
| `python3 scripts/check_context.py` | 0.1 s |

The longest run is below 1 s, so the minimum of 10 minutes applies. `ci_only` is empty: the hosted job runs only the first command, which is also in `commands`.

## Checks run

- `python3 -I <runner>/lib/levels.py validate test-levels.toml`: `levels: ok`.
- `python3 -I <runner>/lib/checkpoint.py check . test-levels <scratch>/rt/test-levels <head> --level full`: `CHECK PASSED`.
- `python3 -I <runner>/lib/evidence.py status . test-levels <scratch>/rt/test-levels`: `verdict fresh`.

## Skipped checks

- `scripts/build_indexes.py` does not exist. Skipped. The repository uses `scripts/build_context_indexes.py`, which `check_context.py` already checks. Next check: none.
