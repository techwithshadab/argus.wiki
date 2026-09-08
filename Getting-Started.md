# Getting Started

## Local stack (replay mode)

Prerequisites: Docker Desktop, Python 3.12, `uv`, and a model provider credential. The default provider is Bedrock through an AWS profile in `~/.aws` with Amazon Nova access in `AWS_REGION`; `anthropic`, `openai` and `gemini` work for development with their API key.

```
cp .env.example .env      # set MODEL_PROVIDER and its credential; .env comments go on their own lines
make up                   # 20 containers; UI on :8088, API on :8000/docs, Grafana on :3000 (admin/admin)
make sweep                # or press "Sweep 12 h" on the watch floor
```

The scripted eastern Mediterranean scenario replays at sixty times real speed on a loop, with planted anomalies (a dark gap in a cable corridor, an MMSI spoof, loitering in an exercise area, a rendezvous). Alerts appear about ninety seconds after a sweep; an investigation takes two to four minutes.

On Apple Silicon set `POSTGIS_IMAGE=imresamu/postgis:17-3.5` in `.env`.

## Live AIS

Set `AIS_MODE=live` and an `AISSTREAM_API_KEY` (free). `WATCH_AREAS` picks the regions from `data/areas.yaml` watched besides the scenario box (`all` by default). Live mode has no planted anomalies, so the evaluation suites are meaningless there.

## Lifecycle

`make stop` and `make start` pause with volumes intact. `make down` deletes every volume (the database included). Schema files under `data/sql/` only run on a fresh volume.

## Deploy to AWS

See [[Operations]]. Short version: `OFFICER_EMAIL` in `.env`, Docker running, `make deploy`.

Full text: [README, Quick start](https://github.com/techwithshadab/argus/blob/main/README.md#quick-start-local).
