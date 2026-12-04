# Using qucaz

This usage guide shows how to run qucaz on HTTP exchanges, from a one-off alt svc parse check to a step in a CI job.

```sh
python -m qucaz input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N requests |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
