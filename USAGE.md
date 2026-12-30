# Using caxus

This usage guide shows how to run caxus on archives, from a one-off zip slip check to a step in a CI job.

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
