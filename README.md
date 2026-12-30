# cewah

cewah grew out of a script I kept copying between projects to handle rotate watch in log files.

cewah: compact log utility for rotate watch (python)


## Links

- [Releases](https://github.com/fehoz/he-gi/releases) and [wiki](https://github.com/fehoz/he-gi/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/he-gi
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m cewah input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: ANSI colour codes end up in files when a TTY is detected wrongly, and trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Edge cases it handles

- Time zones are often implied rather than written.
- Timestamps come in several formats in the same file once services are mixed.
- Log rotation can split one event across two files.
- Multi-line stack traces break line-oriented tools.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools.

## Example report

```
cewah: line 1: warn - ANSI colour codes end up in files when a TTY is detected wro
cewah: line 2: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
cewah: line 3: fix - time zones are often implied rather than written
cewah: line 4: fix - timestamps come in several formats in the same file once ser
cewah: line 5: warn - log rotation can split one event across two files
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

cewah only handles rotate watch for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
