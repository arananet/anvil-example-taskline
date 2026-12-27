# Swimlane

**Exit status**: completed (run completed with verdict no_reviews)

**Cost**: No measured steps (0 executed steps)

| Station | Status | Duration ms | Artifacts | Cost |
|---|---|---|---|---|
| intake | failed | 1468.225 | runs/wo-gh-4/intake.packet.md | null |
| builder | failed | 786.481 | runs/wo-gh-4/builder.packet.md | null |
| reviewer-spec | failed | 784.662 | runs/wo-gh-4/reviewer-spec.packet.md | null |
| reviewer-security | failed | 712.514 | runs/wo-gh-4/reviewer-security.packet.md | null |
| approver | completed | 0.033 | runs/wo-gh-4/report.json | null |
| triage-human | completed | 0.018 | - | null |
| deployer | packet_ready | 0.221 | runs/wo-gh-4/deployer.packet.md | null |

## Decision

- Approver: No reviews were produced in this run, so the verdict is no_reviews; standing project reviews are never counted. (Counted 0 reviews, expected 2.)
- Human gate: Verdict is no_reviews, not approved, so a human is required.
