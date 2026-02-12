# Integration notes

## PM loop (example)

```bash
node /safe/Safe/openclaw-config/workspace/workq/bin/workq.js sync-backlog \
  --state /safe/Safe/openclaw-config/workspace/.workq/zsc-state.json \
  --file /safe/Safe/openclaw-config/workspace/docs/WORK_ITEMS_GLOBAL.md

node /safe/Safe/openclaw-config/workspace/workq/bin/workq.js claim \
  --state /safe/Safe/openclaw-config/workspace/.workq/zsc-state.json \
  --queue zsc \
  --session pm-loop
```

## Progress guard (example)

```bash
node /safe/Safe/openclaw-config/workspace/workq/bin/workq.js status \
  --state /safe/Safe/openclaw-config/workspace/.workq/zsc-state.json \
  --stale \
  --ttl-ms 7200000
```
