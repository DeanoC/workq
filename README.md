# workq

Small, dependency-light CLI work queue broker for cron-safe single-host workflows.

## Why

`workq` provides deterministic JSON output and lock-safe claim semantics without requiring sqlite/python.

## Quick start

```bash
node bin/workq.js help
./test/smoke.sh
```

## Commands

- `sync-backlog`
- `claim`
- `heartbeat`
- `complete`
- `status` / `list`

See `docs/workq.md` for full usage + migration notes.
