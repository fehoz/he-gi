# cocun

cocun is a small Python tool for analyze guard on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

cocun: compact sql utility for analyze guard (python)


## Links

- [Releases](https://github.com/fehoz/he-gi/releases) and [wiki](https://github.com/fehoz/he-gi/wiki)

## Why

Two details cause most bugs here. First, identifier quoting differs between dialects (double quotes, backticks, brackets). Second, a trailing semicolon is optional in some clients and required in others.

## Usage

```sh
python -m cocun input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- NULL comparisons need IS NULL, not =.
- String literals may contain semicolons.

## Install

```sh
pip install git+https://github.com/fehoz/he-gi
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. String literals may contain semicolons. Comments can hide parts of a statement from naive splitters.

## Example report

```
cocun: statement 1: warn - identifier quoting differs between dialects (double quotes, 
cocun: statement 2: fix - a trailing semicolon is optional in some clients and require
cocun: statement 3: warn - keywords are case-insensitive but identifiers may not be
cocun: statement 4: ok - NULL comparisons need IS NULL, not =
cocun: statement 5: warn - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

cocun only handles analyze guard for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
