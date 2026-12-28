# Swimlane

Routing: 2 reviewers (full panel)

**Exit status**: completed (run completed with verdict approved)

**Cost**: No measured steps (6 executed steps)

| Station | Status | Duration ms | Artifacts | Cost |
|---|---|---|---|---|
| intake | executed | 4039.534 | runs/wo-gh-4/intake.output.md | null |
| builder | executed | 77517.834 | runs/wo-gh-4/builder.output.md | null |
| reviewer-spec | executed | 36405.932 | runs/wo-gh-4/reviewer-spec.output.md | null |
| reviewer-security | executed | 26714.793 | runs/wo-gh-4/reviewer-security.output.md | null |
| approver | completed | 0.042 | runs/wo-gh-4/report.json | null |
| triage-human | completed | 0.018 | - | null |
| deployer | executed | 60.852 | runs/wo-gh-4/deployer.output.md | null |
| checks-gate | not_configured | 0.041 | runs/wo-gh-4/checks-gate.pre-deploy.output.md | null |
| verifier | executed | 40.445 | - | null |
| health-check | completed | 0.022 | - | null |

## Decision

- Approver: All counted reviews passed.
- Human gate: Verdict approved and no risk hints matched (scanned: auth, payments, data-deletion, production-deploy, secrets, publishing), so no human is required.

Deployment: deployed_verified

Verification:
- pass: sh -c 'cd deploy/$ANVIL_WORK_ORDER_ID && python3 -m unittest discover -s tests'

Health: unknown
