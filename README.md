# caxus

Use caxus when you want perm map on archives to fail loudly in CI instead of quietly in production.

Perm map checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/he-gi/releases) and [wiki](https://github.com/fehoz/he-gi/wiki)

## Setup

```sh
pip install git+https://github.com/fehoz/he-gi
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m caxus sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N entrys |
| `--apply` | write fixes to a new file |

## The problem

Entries with ../ in the name can write outside the target directory (zip slip). That alone justifies a check. Add the fact that tar stores Unix permissions and owners that zip usually does not.

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- A small archive can expand to a huge size (decompression bombs).
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

Entries with ../ in the name can write outside the target directory (zip slip). Tar stores Unix permissions and owners that zip usually does not. Timestamps in zip have two-second resolution and no time zone. A small archive can expand to a huge size (decompression bombs). ZIP file names have no fixed encoding unless the UTF-8 flag is set. The central directory at the end of a zip is the authoritative index.

## Example run

```
[FIXABLE] caxus entry=1 entries with ../ in the name can write outside the target di
[OK] caxus entry=2 tar stores Unix permissions and owners that zip usually does
[WARN] caxus entry=3 timestamps in zip have two-second resolution and no time zon
[FIXABLE] caxus entry=4 a small archive can expand to a huge size (decompression bom
[OK] caxus entry=5 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] caxus entry=6 the central directory at the end of a zip is the authoritati
[WARN] caxus entry=7 entries with ../ in the name can write outside the target di
[FIXABLE] caxus entry=8 tar stores Unix permissions and owners that zip usually does
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
