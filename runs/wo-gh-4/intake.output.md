Intake accepted wo-gh-4 as written, with no rescoping and medium risk.

- **Buildable as one change:** this is a single model-routing migration with a stated write set (`anvil.yaml`, `tools/claude_station.py`, `.github/workflows/anvil-execute.yml`, `README.md`). The canonical spec is present at `.openspec/specs/model-routing-migration/spec.md`.
- **Retired model still in live files:** a search for `sonnet-4-5` outside `runs/` matches `anvil.yaml`, `README.md` and `tools/claude_station.py`, which is what the order describes.
- **Workflow:** `anvil-execute.yml` has no remaining matches. Its smoke test already calls `claude-opus-5-5` (the operator's wiring). That fixes only the smoke call; the commit message and report text still need updating under spec R4.
- **Other matches:** `status/index.html` and `status/usage.json` mention the retired model, but they are generated run-status output that quotes the run-1 record and the work order title. They count as records, like `runs/`, and are not part of the write set. The spec, the work order file and the run history mention it by design.
- **Risk:** medium. The change edits the CI execution workflow and the wrapper that runs every station, so the blast radius is wider than low. It is all text and config, easy to reverse, and touches no payments, credentials or data deletion.

```json
{
  "intake_outcome": {"outcome": "accepted"},
  "risk": "medium",
  "surfaces": ["deploy", "api", "content"]
}
```
