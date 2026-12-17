# Using fipov-polygon-audit

This usage guide shows how to run fipov-polygon-audit on geographic coordinates, from a one-off polygon audit check to a step in a CI job.

```sh
python -m fipov-polygon-audit sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
