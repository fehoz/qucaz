# qucaz

qucaz is a small Python tool for alt svc parse on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

qucaz: compact http utility for alt svc parse (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about alt svc parse
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/qucaz/releases) and [wiki](https://github.com/fehoz/qucaz/wiki)

## Why

The tool exists because redirects drop or keep the method depending on the status code. A related trap is that Vary: Origin is needed when the allowed origin depends on the request.

## Usage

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

## Edge cases it handles

- A CORS preflight is only sent for non-simple methods or headers.
- Header names are case-insensitive but some proxies still mangle them.
- A 304 response carries no body, so validators matter.

## Install

```sh
pip install git+https://github.com/fehoz/qucaz
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N requests |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers. Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Example report

```
qucaz: request 1: ok - redirects drop or keep the method depending on the status co
qucaz: request 2: fix - Vary: Origin is needed when the allowed origin depends on th
qucaz: request 3: fix - a CORS preflight is only sent for non-simple methods or head
qucaz: request 4: ok - header names are case-insensitive but some proxies still man
qucaz: request 5: ok - a 304 response carries no body, so validators matter
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
