# Swimlane

Routing: 2 reviewers (full panel)

**Exit status**: owner_ruling_needed (approver verdict approved; owner ruling needed, no loopback made: reviewer-spec asks: Acceptance S2 asks the run report to list executed models (intake, builder, reviewer-spec, reviewer-security on claude-opus-5-5, approver on claude-fable-5-2). It cannot hold inside this order's guardrails: (a) the factory records executed_model for a command runtime only from a self-reported model in the station output, and adding that report would break the review output contract (R6), while .anvil-factory is outside the write set; (b) the approver is a deterministic station and runs no model. Options: (1) accept S2 on configured_model plus the wrapper's code path (configured model passed straight to --model, the R3 evidence) and track executed-model recording as a factory follow-up; (2) authorize a factory change (for example, record the model passed by the executor, or a model field in the usage artifact) in a separate order; (3) amend S2 to drop 'approver executed on claude-fable-5-2' while the approver stays deterministic.)

**Cost**: No measured steps (4 executed steps)

| Station | Status | Duration ms | Artifacts | Cost |
|---|---|---|---|---|
| intake | executed | 16464.052 | runs/wo-gh-4/intake.output.md | null |
| builder | executed | 156134.593 | runs/wo-gh-4/builder.output.md | null |
| reviewer-spec | executed | 34318.907 | runs/wo-gh-4/reviewer-spec.output.md | null |
| reviewer-security | executed | 23098.295 | runs/wo-gh-4/reviewer-security.output.md | null |
| approver | completed | 0.048 | runs/wo-gh-4/report.json | null |
| triage-human | not_run | 0 | - | null |
| deployer | not_run | 0 | - | null |

## Decision

- Approver: All counted reviews passed.
- Human gate: Owner ruling needed: reviewer-spec put a question only the owner can settle, so the run stopped without a loopback and the human gate stays closed until the owner answers.
