# Data Model

![The PostGIS data model](https://raw.githubusercontent.com/techwithshadab/argus/main/docs/diagrams/data-model.png)

- Positions are range partitioned by day and have no primary key on purpose: spoofed MMSIs and duplicate AIS reports share `(mmsi, ts)`. Use `positions_ensure_partitions` before bulk inserts.
- Evidence snapshots freeze the tool output an investigation used; a manifest per investigation records prompts, models, tools and tiers.
- Review state (draft, accepted, rejected) on findings and reports is separate from approval status on actions.
- `audit_events` is append only by trigger; every API state change writes an event naming the actor.
- Personal data (beneficial owners, person entities) exists only encrypted with a data key from Secrets Manager; the registry tool decrypts for the one lookup that needs it. Re keying is `make rekey-aws`.
- The database password rotates monthly; connection pools rebuild themselves on the first failed authentication.
- Schema changes are new numbered files under `data/sql/`, written idempotently; the ingest task applies them on Aurora at start.

Related: [ADR-0005 partitions and evidence](https://github.com/techwithshadab/argus/blob/main/docs/adr/0005-partitioned-positions-and-evidence-snapshots.md), [ADR-0006 provenance manifest](https://github.com/techwithshadab/argus/blob/main/docs/adr/0006-provenance-manifest-per-investigation.md), [ADR-0015 Aurora is the record](https://github.com/techwithshadab/argus/blob/main/docs/adr/0015-aurora-is-the-record-memory-is-derived.md). API reference: [docs/API.md](https://github.com/techwithshadab/argus/blob/main/docs/API.md).
