# Agents and Models

| Agent | Framework | Tier and model | Role |
|---|---|---|---|
| Watch | Strands Agents | fast: Amazon Nova Lite | Reviews detector candidates from a sweep; raises or dismisses each by id with a written reason |
| Investigator | LangGraph | standard: Amazon Nova 2 Lite, escalates to strong | Two branches: identity, ownership and sanctions; behaviour. Emits findings with evidence |
| Tasking | Strands Agents | standard: Amazon Nova 2 Lite | Decides whether imagery is worth collecting and proposes a request |
| Orchestrator | LangGraph, code graph | strong: Amazon Nova Pro for the report | Owns the sequence, merges findings, drafts and checks the report, persists |

## Why the Watch sweep is a pre pass plus judgement

Detectors run first and build candidates with a fixed MMSI, kind, window and evidence. The model only chooses to raise or dismiss a candidate by id. A small model that names windows itself copies one vessel's gap onto another and recall swings between 0.4 and 0.8 run to run. Two kinds cannot be dismissed at all: an MMSI reporting from two places and a rendezvous outside any declared anchorage. Candidates are ranked and capped per sweep.

## Models

All model construction goes through `agents/shared/models.py`; tiers map to models in `agents/shared/config.py`. Provider availability errors escalate one tier (Investigator retries once, the report node rebuilds its agent). One Bedrock Guardrail applies to every call, calibrated so it does not block legitimate investigation prompts.

## Prompts

`agents/shared/prompts/*.md`, published to Bedrock Prompt Management at deploy time and fetched by version at start (file fallback). They use `str.format`, so literal braces are doubled. Every investigation's manifest records the prompt version, model and tier per node.

Related: [ADR-0002 model egress](https://github.com/techwithshadab/argus/blob/main/docs/adr/0002-model-egress-policy.md), [ADR-0003 code owned graph](https://github.com/techwithshadab/argus/blob/main/docs/adr/0003-code-owned-investigation-graph.md), [ADR-0012 prompts and observability](https://github.com/techwithshadab/argus/blob/main/docs/adr/0012-native-agent-observability.md).
