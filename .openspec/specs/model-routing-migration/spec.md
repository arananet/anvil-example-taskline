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
  model. The run report's executed model per station is the
  evidence.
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
- S2: The run report of wo-gh-4 lists executed model
  claude-opus-5-5 for intake, builder, reviewer-spec and
  reviewer-security, and claude-fable-5-2 for approver.
- S3: A station with no configured model executes
  claude-opus-5-5 through the wrapper fallback.
