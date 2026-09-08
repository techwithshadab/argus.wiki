# Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Agents fail at start with `model identifier is invalid` | An inline `# comment` after an empty `.env` value became the value | Comments on their own lines in `.env` |
| `make deploy` fails while bundling the certificate Lambda | Docker Desktop is not running | Start Docker, run again |
| Platform stack rolls back on the observability service | Grafana's database missing because the ingest task never connected | Check the ingest task log first; it creates the consoles' databases |
| Alarm flips but no notification arrives | The SNS topic policy lacks the CloudWatch Alarms allow | Present in `platform_stack.py`; check `describe-alarm-history --history-item-type Action` |
| UI shows "starting, waiting for positions" and every call is 401 | The API rejected the load balancer's token | The verifier must pass the raw token to PyJWT (padding included); see `services/api/officerauth.py` |
| "An error was encountered with the requested page" on Grafana | The load balancer session expired while Cognito's own session lived on | Sign out through the Cognito logout URL and sign in again |
| First scheduled sweep fails with `ParameterNotFound` | It fired before the agents stack existed | The next sweep succeeds |
| Every invocation returns `424 Failed Dependency` | Interface endpoints without private DNS; agents hang binding tools | `private_dns_enabled=True` on the custom endpoints |
| Local investigations fail with 403 from an AWS gateway | Local agents resolved the AWS Agent Registry | `ARGUS_NO_REGISTRY=1` is set in compose for the orchestrator and worker |
| Schema edits ignored locally | `data/sql` only runs on a fresh volume | `make down` (deletes data) or apply by hand |

More in the runbook and the CLAUDE.md gotchas: [docs/RUNBOOK.md](https://github.com/techwithshadab/argus/blob/main/docs/RUNBOOK.md), [CLAUDE.md](https://github.com/techwithshadab/argus/blob/main/CLAUDE.md).
