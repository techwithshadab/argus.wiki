# Operations

## Lifecycle, all through CDK

```
make deploy       # create or update the four stacks (network, data, platform, agents)
make stop-aws     # ECS to zero, Aurora pauses, scheduler off; data kept
make start-aws
make destroy      # destroy plus bootstrap asset garbage collection
```

`scripts/deploy.sh` reads `AIS_MODE`, `WATCH_AREAS`, the feed keys and `OFFICER_EMAIL` from the environment or `.env`, deploys, then stores the keys in the platform stack's secrets and restarts the reader. Never create AWS resources by hand; add them to CDK so destroy can revert them.

## Prerequisites

AWS CLI, Node 20+, Python 3.12, Docker Desktop running (buildx; the certificate issuer bundles in a container), Amazon Nova access in the region, and a region where Bedrock AgentCore is available.

## Cost

About $400 a month idle (two NAT gateways, two load balancers, Aurora at its floor, the Fargate services, the observability task), about $140 paused, under $2 destroyed. An investigation costs a few cents in Nova tokens. Switches: `-c natPerAz=false` (one NAT), `-c auroraReader=true`, `-c grafanaStack=false`.

## Alarms and boards

31 CloudWatch alarms on the `argus-alerts` topic (queues, dead letters, load balancers, running tasks, Aurora, NAT, WAF, degraded branches, the eval gate); Grafana rules for the API's own metrics; one generated Grafana board (`make dashboards`). Every alarm has a runbook entry.

## Rotation and re keying

The database password rotates monthly through Secrets Manager; the personal data key is re keyed with `make rekey-aws`.

Full text: [docs/RUNBOOK.md](https://github.com/techwithshadab/argus/blob/main/docs/RUNBOOK.md).
