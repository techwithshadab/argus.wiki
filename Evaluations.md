# Evaluations

A prompt or model change is not done until `evals/node_evals.py --gate` passes against a running stack.

| Suite | Floors |
|---|---|
| watch | recall 0.8, precision 0.6 |
| investigator | schema valid 1.0, evidence traceability 0.9, expected hits 0.7 |
| tasking | schema valid 1.0, decision match 0.5 |
| report | completion 1.0, policy clean 1.0, rubric average 3.5 of 5, expected hits 0.6 |

- Detector tests (`tests/integration`) run in CI against PostGIS and are model free.
- Unit tests run with only `pytest`, `pyyaml` and `pydantic`; no Docker, database or AWS. Several exist because a deploy found the bug, and pin it.
- CI gates: `ruff check`, `ruff format --check`, `pytest`, `docker compose config`; cdk-nag on every synth. `/ci-local` runs them all.
- On AWS, `make eval-aws` assumes the `argus-operator` role and runs the suites through the public load balancer's bearer path; AgentCore online Evaluations score live sessions with built in evaluators plus a report rubric.

Related: [ADR-0009 evals gate changes](https://github.com/techwithshadab/argus/blob/main/docs/adr/0009-evals-gate-prompt-and-model-changes.md). Cases: `evals/cases.yaml`; floors: `evals/thresholds.yaml`.
