# Task packet: reviewer-security

## Station prompt

# Reviewer Security

## Role
Check the change for security risks and unsafe defaults.

## Inputs
- code change

## Outputs
- review

## Rules
- Work only from the inputs listed above and the work order in the packet.
- Produce the output as a file in the repo, not as chat text.
- If the inputs are not enough, say what is missing instead of guessing.
- Never approve your own work. Approval belongs to a different station.
- Keep the change small and mapped to a spec scenario where one applies.

## Output Format

Return a JSON object with this structure:

{
  "station": "reviewer-security",
  "verdict": "pass | fail | changes_requested",
  "findings": [
    "Specific finding with reference to design system rule or quality bar",
    "Another finding if applicable"
  ]
}

The station field must equal "reviewer-security", the verdict must be one of pass, fail, or changes_requested, and findings must be a list of strings.

Fill the optional field owner_ruling, a string with the question and the options you see, only when a finding cannot be resolved by the builder inside the order's guardrails (a requirement contradicts a protected path or an existing protected test, two requirements conflict, or the fix needs an authorization the order does not give); a finding the builder can fix is never an owner ruling, and the verdict stays pass, fail or changes_requested.


## Owner ruling

Fill the optional review field owner_ruling (a string with the question and the options you see) only when a finding cannot be resolved by the builder inside this order's guardrails: a requirement contradicts a protected path or an existing protected test, two requirements conflict, or the fix needs an authorization the order does not give. A finding the builder can fix is never an owner ruling. Your verdict stays pass, fail or changes_requested.


## Craft skills

Curated craft guidance resolved for this station and this work order. Order of authority: the work order and its spec, then the project design system and decisions, then promoted practices, then these skills. Where a skill conflicts with any of those, the skill yields. Apply what fits the work in front of you; a skill is a bar to meet, not a checklist to recite.

### Skill: security-baseline

Assume every value that crosses a boundary is hostile until validated: request data, file contents, environment values from outside, model output, and anything read back from a place a user or another station could write.

**Input and output**
- Validate on the server side against an allow list of what is expected (type, length, range, format). Reject, do not repair.
- Never build a command, query, path or markup by joining strings with untrusted data. Use parameterized queries, argument lists instead of shell strings, and contextual output encoding.
- File paths from outside are resolved and checked to stay under the intended root. Reject parent references and absolute paths before use.
- Treat text produced by a model as untrusted input when it is parsed, executed or written to a path.
- On the web: encode on output, set a Content Security Policy where the stack allows, never put untrusted data into `innerHTML`, `eval` or inline handlers.

**Secrets**
- No secret, token or key in the tree, in a commit, in logs, in error messages or in a run artifact. Read secrets from the environment or the platform secret store at call time.
- Do not echo environment values or request headers into output. Redact before logging.

**Access**
- Check authorization on every request for the specific resource, on the server. Hiding a control in the interface is not access control.
- Default to deny. Grant the least privilege that works: narrow token scopes, read only where writing is not needed.
- State changing requests need protection against cross site request forgery where cookies authenticate; sessions and tokens expire.

**Dependencies and supply chain**
- Add a dependency only when the standard library or an existing one cannot do the job. Pin versions. Prefer widely used, maintained packages.
- Do not fetch and execute remote code at build or run time. Vendored third party material keeps its license and records its source and version.

**Failure and data**
- Fail closed: an error in a check means the check did not pass. Error responses do not leak stack traces, paths or internals.
- Collect and keep only the personal data the feature needs. Say where it is stored and for how long.
- Use the platform's vetted primitives for hashing, encryption and randomness. Never invent one.

**When reviewing**
- Trace each untrusted input in the change to every place it is used. A finding names the input, the sink and the consequence.
- Check what the change adds to the attack surface: new endpoints, new file writes, new permissions, new dependencies, new outbound calls.
- Missing validation, a secret in the tree, or a broadened permission is a finding even when the tests pass.

## Work order

- id: wo-gh-4
- kind: bug
- title: Migrate taskline off claude-sonnet-4-5 (retired 2026-11-30) to the decision 0012 routing
- source: github-issue
- description: Anthropic retired claude-sonnet-4-5 on 2026-11-30 and this repo still routes everything to it: anvil.yaml pins it for 10 stations, tools/claude_station.py executes it for every station through its MODEL constant, the anvil-execute.yml gateway smoke test calls it, and the README names it. The example line cannot run until this is fixed.

Canonical spec: .openspec/specs/model-routing-migration/spec.md (filed with this order). Migrate to the factory routing in ANVIL decision 0012: claude-opus-5-5 for every station and tier, claude-fable-5-2 for the approver. Sonnet 5.5 is permitted by decision 0012 but unassigned, so it is not the target.

Scope:
1. Replace the retired model per spec R2 in anvil.yaml (10 pinned stations to claude-opus-5-5, approver to claude-fable-5-2, intake and triage-human resolved and reported).
2. tools/claude_station.py per spec R3: the wrapper executes each station with its configured model from anvil.yaml, and the MODEL constant becomes claude-opus-5-5 as fallback only. Today the wrapper ignores the configured model entirely, so without this the new pins would be labels, not routing.
3. .github/workflows/anvil-execute.yml per spec R4: smoke test on claude-opus-5-5, commit message and report text describing the routing as it will be.
4. README.md per spec R5.
5. Any other live file the repo-wide search surfaces with the retired model (spec R1). Historical run evidence under runs/ is a record and stays as written.

Write set (traced from the code on main 9ee781b4, not guessed):
- anvil.yaml
- tools/claude_station.py
- .github/workflows/anvil-execute.yml
- README.md

tests/ and anvil.json are protected and off limits. No project behavior changes beyond model routing (spec R6).

Acceptance: spec scenarios S1 to S3 hold on the run's own evidence: zero matches for the retired model in live files, the run report's executed models match decision 0012 (approver on claude-fable-5-2), and the verdict is approved with the hotfix panel counted (reviewer-spec, reviewer-security).

Firing disclosure (operator wiring, not line work): this run fires from branch anvil/run-issue-4 through an operator-wired copy of anvil-execute.yml, identical to the issue 3 workflow except the trigger branch, the work order file, the report paths, the comment target, and the gateway smoke model (claude-opus-5-5, because the retired model cannot smoke). The canonical workflow on main is migrated by the line itself inside this run, per scope item 3; the copy only fires the run. Both gateway routes were smoked by the operator before filing, in the line's own auth form: claude-opus-5-5 and claude-fable-5-2 both answer GATEWAY_OK.

GitHub issue: https://github.com/arananet/anvil-example-taskline/issues/4

## Operator amendment, 2026-12-27 (refire after run 52171746681)

Run 1 ended no_reviews, 0 of 2 reviewers counted, and changed nothing: every station that executes through tools/claude_station.py failed in seconds with "Claude Sonnet 4.5 was retired on November 30, 2026", because the wrapper executes its MODEL constant for every station and that constant is still the retired model. The order asked the line to repair the very runtime the line runs on, so the builder never started. Filing defect, owned by the operator.

Refire wiring (operator, on the run branch only): the wrapper's MODEL constant is set to claude-opus-5-5 so the line can execute at all. That one line is wiring, like the workflow smoke pin. The line still owns the whole migration in scope above, including the wrapper's configured-model mechanism (spec R3), the canonical value of the constant as fallback, the anvil.yaml pins, the workflow text and the README. Acceptance is unchanged: spec S1 to S3 on the run's own evidence.

## Owner ruling and amendment, 2026-12-27 (refire after run 52171938696)

Run 2 closed with verdict approved, the hotfix panel counted 2 of 2 (reviewer-spec and reviewer-security both pass), and S1 satisfied: zero references to claude-sonnet-4-5 in the live files, anvil.yaml on the decision 0012 pins, the wrapper fallback at claude-opus-5-5. The exit state was owner_ruling_needed on scenario S2 alone: the run report lists executed_model as null for every station, because the factory records that field only from a model self-reported in station output, stations do not self-report, and the approver in this pipeline aggregates deterministically and executes no model. S2 as filed demanded evidence the factory cannot produce inside this order.

Owner ruling (Edu, 2026-12-27): option 1 of reviewer-spec's ruling request. S2 is accepted on configured models plus the wrapper code path: the wrapper as committed resolves each station's model from anvil.yaml with the MODEL constant as fallback only, so the configured routing is the executed routing. The spec's R3 evidence sentence and S2 are amended to say exactly that, and the report's executed_model field is not evidence for this order. Executed-model recording is tracked as a factory follow-up, arananet/anvil-factory issue #67 (staged, not fired). No other requirement changes. Acceptance is otherwise unchanged: S1 and S3 as filed, verdict approved with the panel counted, exit completed.
- risk_hints: 
- status: new

## Upstream steps

- intake: executed
- builder: executed
- reviewer-spec: executed

## Run context

Read the upstream work before you start; it is the input your station builds on.

- Output of intake: runs/wo-gh-4/intake.output.md
- Output of builder: runs/wo-gh-4/builder.output.md
- Output of reviewer-spec: runs/wo-gh-4/reviewer-spec.output.md

## Output contract

Your complete answer is exactly one review JSON object written to runs/wo-gh-4/reviewer-security.review.json. The free output transcript stays as provenance and is never parsed for a review.
