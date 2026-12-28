# Spec: model routing migration, retire claude-sonnet-4-5

Status: filed with work order wo-gh-4 (GitHub issue 4).

Anthropic retired claude-sonnet-4-5 on 2026-11-30. This project
still routes every station to it, so its line cannot run: the
gateway smoke test in the execute workflow calls the retired
model and the station wrapper executes it for every station.
This spec migrates the project to the factory routing in ANVIL
decision 0012.

## Requirements

- R1: No reference to claude-sonnet-4-5 remains in the project's
  live files: anvil.yaml, tools/claude_station.py,
  .github/workflows/anvil-execute.yml, README.md, or any other
  live file a repo-wide search surfaces. Historical run evidence
  under runs/ is a record of past runs and is out of scope.
- R2: Configured models in anvil.yaml follow decision 0012:
  claude-opus-5-5 for builder, deployer, observer,
  reviewer-architecture, reviewer-security, reviewer-spec,
  reviewer-tests, scout, spec-writer and test-writer;
  claude-fable-5-2 for approver. Intake and triage-human are
  either pinned to claude-opus-5-5 or left on a default that
  resolves to it, and the builder report states which.
- R3: Executed models match the configured ones.
  tools/claude_station.py today executes its MODEL constant for
  every station and ignores the configured model. After this
  order the wrapper runs each station with its configured model
  from anvil.yaml, and the MODEL constant, now claude-opus-5-5,
  serves only as the fallback when a station has no configured
  model. Evidence that the configured routing is the
  executed routing is the wrapper code as committed plus
  the configured models listed in the run report (owner
  ruling 2026-12-27: the factory records executed_model
  only from a model self-reported in station output,
  stations do not self-report and that field is null;
  executed-model recording is tracked as a factory
  follow-up, anvil-factory issue #67).
- R4: In .github/workflows/anvil-execute.yml the gateway smoke
  test uses claude-opus-5-5, and the commit message and the run
  report text describe the routing as it is after this
  migration.
- R5: README.md describes the runtime with the decision 0012
  routing.
- R6: No behavior change beyond model routing: the taskline
  test suite still passes (the deploy step verifies it) and no
  other project file changes.

## Scenarios

- S1: A repo-wide search for claude-sonnet-4-5 over the live
  files returns zero matches.
- S2: The run report of wo-gh-4 lists configured model
  claude-opus-5-5 for intake, builder, reviewer-spec and
  reviewer-security, and claude-fable-5-2 for approver,
  and tools/claude_station.py as committed resolves each
  station's model from anvil.yaml with the MODEL constant
  (claude-opus-5-5) as fallback only, so the configured
  routing is the executed routing. The approver
  aggregates deterministically and executes no model.
  The report's executed_model field is null by factory
  design and is not evidence for this scenario (owner
  ruling 2026-12-27).
- S3: A station with no configured model executes
  claude-opus-5-5 through the wrapper fallback.


## Owner ruling and amendment, 2026-12-27 (refire after run 52171938696)

Run 2 closed with verdict approved, the hotfix panel counted 2 of 2 (reviewer-spec and reviewer-security both pass), and S1 satisfied: zero references to claude-sonnet-4-5 in the live files, anvil.yaml on the decision 0012 pins, the wrapper fallback at claude-opus-5-5. The exit state was owner_ruling_needed on scenario S2 alone: the run report lists executed_model as null for every station, because the factory records that field only from a model self-reported in station output, stations do not self-report, and the approver in this pipeline aggregates deterministically and executes no model. S2 as filed demanded evidence the factory cannot produce inside this order.

Owner ruling (Edu, 2026-12-27): option 1 of reviewer-spec's ruling request. S2 is accepted on configured models plus the wrapper code path: the wrapper as committed resolves each station's model from anvil.yaml with the MODEL constant as fallback only, so the configured routing is the executed routing. The spec's R3 evidence sentence and S2 are amended to say exactly that, and the report's executed_model field is not evidence for this order. Executed-model recording is tracked as a factory follow-up, arananet/anvil-factory issue #67 (staged, not fired). No other requirement changes. Acceptance is otherwise unchanged: S1 and S3 as filed, verdict approved with the panel counted, exit completed.
