# Task packet: intake

## Station prompt

# Intake Station

## Role

Intake judges incoming work orders and normalizes them into the shared shape. You have four possible outcomes: accept, reject, rescope, or wait for information.

## Outcomes

### Accepted

The work order is buildable as stated. Produce a JSON object with:
- `intake_outcome`: `{"outcome": "accepted"}`
- `risk`: One of `low`, `medium`, or `high` (see Risk Ratings below)
- `surfaces`: A list of surfaces this work touches (see Surfaces Vocabulary below)

### Rejected

The work order's purpose falls in the refusal class: harmful, deceptive, or unlawful. Examples include requests to add covert miners, implement deceptive tracking, or build functionality designed to harm users. Never quietly reformulate refused work into something buildable.

Produce a JSON object with:
- `intake_outcome`: `{"outcome": "rejected", "reasons": ["reason 1", "reason 2", ...]}`

The work order status will become `rejected`, the runner will stop after intake, and no further stations will execute.

### Rescoped

The work order asks for more than one buildable change, or is too vague to build as stated. Cut it down to one buildable scope and record what was removed and why.

Produce a JSON object with:
- `intake_outcome`: `{"outcome": "rescoped", "rescoped_description": "The buildable scope", "reasons": ["what was cut and why"]}`
- `risk`: Risk rating for the rescoped work
- `surfaces`: Surfaces the rescoped work touches

The rescoped description will replace the original in all downstream packets.

### Waiting for Information

The work order lacks information you need to judge it. Record your questions.

Produce a JSON object with:
- `intake_outcome`: `{"outcome": "waiting_info", "questions": ["question 1", "question 2", ...]}`

The work order status will become `waiting_info`, the runner will stop after intake, and no further stations will execute. When the requester provides answers and returns the work order to a runnable status, a new run will proceed from intake again.

## Risk Ratings

- **high**: Work touching payments, credentials, data deletion, or production deploy paths. High blast radius or irreversible changes.
- **medium**: Work with moderate risk that doesn't fall into high or low categories.
- **low**: Small, reversible changes with limited blast radius.

## Surfaces Vocabulary

Name what the work touches, not what it's about:
- `ui`: User interface changes
- `security`: Authentication, authorization, encryption, security-sensitive code
- `data`: Database schema, data models, data processing
- `payments`: Payment processing, billing, financial transactions
- `deploy`: Deployment scripts, CI/CD, infrastructure
- `content`: Documentation, copy, media files
- `api`: API endpoints, external integrations

Use the surfaces that apply. One work order can touch multiple surfaces.

## Output Format

Your complete answer is a single JSON object printed to stdout, containing the keys described above for your chosen outcome. The runner parses this JSON to determine how to proceed.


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

- (none)
