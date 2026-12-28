# Builder report: wo-gh-4, model routing migration (run 3, after the owner ruling)

## Summary

The migration from run 2 is already in the tree at HEAD ea4f131, so this run makes no new code change. I re-checked every spec scenario against the current tree and all of them hold. The test suite passes (`Ran 6 tests`, `OK`).

## State of the write set, by requirement

| File | State at HEAD | Serves |
|---|---|---|
| `anvil.yaml` | All 13 stations are pinned explicitly. Approver is on `claude-fable-5-2`; the other 12 are on `claude-opus-5-5`. That includes intake and triage-human, which are **pinned explicitly to `claude-opus-5-5`** rather than left on a default (the choice R2 asks me to report). | R1, R2 |
| `tools/claude_station.py` | `station_model()` reads `ANVIL_CONFIGURED_MODEL` and passes it to `claude --model`. The executor exports that variable from the station's configured model (`.anvil-factory/anvil/executor.py:123-124`). The wrapper uses `MODEL = "claude-opus-5-5"` only when the variable is unset or empty. A value that is not a plain token is rejected with exit 6. | R1, R3, S2, S3 |
| `.github/workflows/anvil-execute.yml` | The smoke test runs with `--model claude-opus-5-5`. The commit message and report text say "decision 0012 routing (claude-opus-5-5, approver claude-fable-5-2)". | R4 |
| `README.md` | The runtime paragraph describes the decision 0012 routing, the `ANVIL_CONFIGURED_MODEL` handoff and the fallback constant. | R5 |

`tests/` and `anvil.json` were not touched.

## Verification (run on the final tree)

- **S1 / R1:** `grep -rlI 'claude-sonnet-4-5' --exclude-dir=runs --exclude-dir=.git --exclude-dir=.anvil-factory .` finds nothing in the write set. The 5 files it does match are all records or order text:
  - `work_orders/wo-gh-4.json` and `work-orders/issue-4.json`: the order itself
  - `.openspec/.../spec.md`: the spec
  - `status/usage.json` and `status/index.html`: dashboard pages generated from earlier runs
- **R6:** `python3 -m unittest discover -s tests` gave `Ran 6 tests in 0.002s` / `OK`.
- **R2:** `anvil.config.resolve_model` resolves approver to `claude-fable-5-2` and all 12 other stations to `claude-opus-5-5`.
- **R3 / S2 / S3:** I put a stub `claude` on PATH that prints the `--model` value it receives, then ran `tools/claude_station.py` with different `ANVIL_CONFIGURED_MODEL` values:
  - **Unset:** exit 0, `MODEL_ARG=claude-opus-5-5` (the S3 fallback).
  - **`claude-fable-5-2`:** exit 0, `MODEL_ARG=claude-fable-5-2` (the configured model is the one executed).
  - **Empty string:** exit 0, `MODEL_ARG=claude-opus-5-5` (fallback).
  - **`--evil`:** exit 6 with "is not a model id".

## Open or unverified

1. **`executed_model` is null in the report.** The factory never fills that field for these stations. Under the owner ruling of 2026-12-27 it is not evidence for this order; the follow-up is anvil-factory issue #67.
2. **The approver runs no model.** It aggregates reviews in code, so its `claude-fable-5-2` pin is only a configured value. S2 as amended accepts this.
3. **`status/*` still names the retired model.** Those pages are generated from earlier runs' evidence and sit outside the write set, so I left them. They will update the next time the dashboard is regenerated.
4. **Stale comment in the workflow.** The header comment in `anvil-execute.yml` still names `anvil/run-issue-3` as the trigger. That is operator wiring unrelated to model routing, so I left it.
5. **This reply repeats the report on purpose.** The wrapper writes the model's chat output over the output file, so `runs/wo-gh-4/builder.output.md` may end up holding this reply rather than the file I wrote.
