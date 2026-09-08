# Architecture

![Argus on AWS](https://raw.githubusercontent.com/techwithshadab/argus/main/docs/diagrams/technical-architecture.png)

Reading left to right: officers and operators arrive through a public load balancer with the Cognito sign in on every listener and AWS WAF in front. The platform stack (ECS Fargate) runs the API, two job workers, the AIS ingest task, the OpenTelemetry collector and the Grafana task, with Aurora Serverless v2 PostGIS, two SQS queues and an EventBridge schedule. The agents plane runs the four agents and the four MCP tool servers on Amazon Bedrock AgentCore behind two gateways (tools, with a Cedar policy engine; agents, for A2A), with the Agent Registry, Identity, Memory and Evaluations, in subnets that reach AWS only through interface endpoints. Models are Amazon Nova on Bedrock behind a guardrail. Telemetry goes both to CloudWatch and X-Ray and to the self hosted Grafana, Tempo, Loki and Prometheus.

## The investigation graph

![The investigation graph](https://raw.githubusercontent.com/techwithshadab/argus/main/docs/diagrams/investigation-graph.png)

An alert review, a policy rule or an officer opens a job; a worker claims it and invokes the Orchestrator through the agents gateway. The Orchestrator is a code owned LangGraph state machine: two Investigator branches in parallel (identity, ownership and sanctions; behaviour), a pure merge, the Tasking agent, the report draft (the only model call the Orchestrator makes itself), a policy check, then persistence to Aurora and AgentCore Memory.

## Principles

- Agents propose, officers decide: enforced in the API, not in a prompt.
- The sequence lives in code; no model chooses which agent runs next.
- Every claim cites the tool that produced it as `server.tool`; a report that cites nothing or recommends an action outside the allowed set is redrafted once with the corrections listed.
- Production is Bedrock only with Amazon Nova; the IAM allowlist and a synth time guard enforce it.
- Agents run with no internet route.

Full text with code paths per stage: [ARCHITECTURE.md](https://github.com/techwithshadab/argus/blob/main/ARCHITECTURE.md). Technical reference: [docs/TECHNICAL.md](https://github.com/techwithshadab/argus/blob/main/docs/TECHNICAL.md).
