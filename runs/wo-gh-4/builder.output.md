The wrapper now runs each station on its configured model, falling back to claude-opus-5-5 only when none is handed over. The retired model is gone from every live file. Two parts of the acceptance check (S2) cannot show up in this run's report, explained under item 1 of the open list. The test suite passes (`Ran 6 tests`, `OK`).

The wrapper writes the model's chat reply over `runs/wo-gh-4/builder.output.md` when it finishes, so the full report is repeated below.

# Builder report: wo-gh-4, model routing migration

## What changed, by spec requirement

| File | Change | Serves |
|---|---|---|
| `anvil.yaml` | All 13 stations are pinned explicitly. Builder, deployer, observer, reviewer-architecture, reviewer-security, reviewer-spec, reviewer-tests, scout, spec-writer and test-writer go from `claude-sonnet-4-5` to `claude-opus-5-5`. Approver goes from `default` to `claude-fable-5-2`. **Intake and triage-human go from `default` to an explicit `claude-opus-5-5` pin** (spec R2 lets me choose; an explicit pin keeps the value from depending on the factory's tier map). The file keeps its one-line JSON format, with keys sorted and compact separators. | R1, R2 |
| `tools/claude_station.py` | The wrapper now runs each station on the model the ANVIL command executor hands over in `ANVIL_CONFIGURED_MODEL`. The executor resolves that value from the station's `anvil.yaml` model, applying tier labels and routing overrides (`.anvil-factory/anvil/executor.py:123-124`, `.anvil-factory/anvil/runner.py:2199-2215`). The new `station_model()` falls back to `MODEL = "claude-opus-5-5"` only when the variable is missing or empty. A value that is not a plain model token (for example one starting with `-`, which the CLI could read as a flag) is rejected with exit 6 and a message naming the value. The docstring no longer names the retired model and now describes the routing. The error message on a non-zero `claude` exit now names the model. | R1, R3, S3 |
| `README.md` | The runtime paragraph now describes the decision 0012 routing (claude-opus-5-5 for every station and tier, claude-fable-5-2 for the approver), how the configured model is handed off, and the fallback constant. | R1, R5 |
| `.github/workflows/anvil-execute.yml` | **Not changed.** On this branch it already meets R4: the smoke test uses `--model claude-opus-5-5`, and the commit message and report text already say "decision 0012 routing (claude-opus-5-5, approver claude-fable-5-2)". It has no match for the retired model. | R4 (already met) |

Nothing else in the project changed: outside `runs/`, only `README.md`, `anvil.yaml` and `tools/claude_station.py` are modified. `tests/` and `anvil.json` were not touched, and `anvil.json` has no match for the retired model.

## Verification (commands run on the final tree)

- **S1:** `grep -rln 'claude-sonnet-4-5' anvil.yaml tools .github README.md brain docs taskline tests PIPELINES.md` found **0 files**. Across the whole repo, outside `runs/` and `.git`, the remaining matches are only in records and in files that describe the order:
  - `status/index.html` and `status/usage.json`: generated output quoting run 1, which intake classed as records.
  - `work-orders/issue-4.json` and `work_orders/wo-gh-4.json`: the order text.
  - `.openspec/specs/model-routing-migration/spec.md`: the spec.
- **R6, test suite:** `python3 -m unittest discover -s tests` gave `Ran 6 tests in 0.003s` / `OK`.
- **R3 and S3, run the way the executor runs it:** I put a stub `claude` on PATH that echoes its `--model` argument, then ran `tools/claude_station.py <packet> <output>`:
  - `ANVIL_CONFIGURED_MODEL` unset gave `MODEL_ARG=claude-opus-5-5` (the S3 fallback).
  - `ANVIL_CONFIGURED_MODEL=claude-fable-5-2` gave `MODEL_ARG=claude-fable-5-2` (the configured model is honored).
  - `ANVIL_CONFIGURED_MODEL=""` gave `MODEL_ARG=claude-opus-5-5` (fallback).
  - `ANVIL_CONFIGURED_MODEL=--evil` gave exit 6 with `... is not a model id ...`.
- **R2, factory resolution:** `anvil.config.resolve_model` over the new `anvil.yaml` resolves approver to `claude-fable-5-2` and every other station to `claude-opus-5-5`. `load_anvil_config(Path('anvil.yaml'))` loads the file.

## Open, unmet or unverified

1. **S2 executed-model evidence will not be filled in by this change.**
   - The factory records `executed_model` for a command executor only when the runtime's output reports a model itself. `runner._executor_provenance` calls `_reported_model`, which looks for a JSON object with a `"model"` field in the output. This wrapper never emits one, and neither does the factory's own reference wrapper. This run's intake step already shows `configured_model: claude-opus-5-5, executed_model: null`.
   - I did not add a self-report. Reviewer outputs must parse as exactly one JSON object (`runner._review_object`), so appending a `{"model": ...}` trailer would break review parsing. That is a change to the output contract, which R6 rules out.
   - Result: the report's **configured** model matches the model actually passed to `claude --model`, but the **executed** column stays null.
   - Follow-up for the factory or the wrapper: record the model properly, for example as a `model` field in the usage artifact.
2. **The approver never runs a model.** `.anvil-factory/stations/approver/station.json` declares `"kind": "deterministic"`: the approver aggregates reviews in code. Pinning it to `claude-fable-5-2` sets its configured model, but S2's "approver executed on claude-fable-5-2" cannot appear in a run report unless the factory changes the approver's kind.
3. **The workflow on main is not verified.** This checkout is a shallow clone of `anvil/run-issue-4` with no `main` ref, so I could check only the operator copy here (R4 met, see above). When the branch merges, this file is what lands on main. Its header comment still says the trigger is a push to `anvil/run-issue-3`, while the `on:` block says `anvil/run-issue-4`. That comment is operator wiring, unrelated to model routing, so I left it.
4. **Effect on this run:** the line read `anvil.yaml` at start, which is why my own station received `ANVIL_CONFIGURED_MODEL=claude-sonnet-4-5`. The stations after me are not affected by the wrapper now honoring that variable:
   - The reviewers get `claude-opus-5-5` through routing overrides (`review-balanced` and `review-strong`).
   - The deployer runs the deploy command, not the wrapper.
5. **Existing issue, out of scope:** the wrapper writes the model's stdout over `{output}` when it finishes, so the builder report file can be replaced by the builder's final chat reply. That is why this reply repeats the report.
