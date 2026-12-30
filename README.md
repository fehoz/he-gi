# cewaj

cewaj validates calendar files for busy guard and reports problems in a stable, sortable format.

Busy guard checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/fehoz/he-gi/releases) and [wiki](https://github.com/fehoz/he-gi/wiki)

## The problem

Recurrence rules with time zones expand differently across DST changes. That alone justifies a check. Add the fact that VTIMEZONE blocks can disagree with the current IANA rules.

## Quick start

```sh
npx cewaj sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- All-day events use DATE values, not midnight date-times.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- Lines longer than 75 octets must be folded.

## Setup

```sh
npm install github:fehoz/he-gi
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

Recurrence rules with time zones expand differently across DST changes. VTIMEZONE blocks can disagree with the current IANA rules. All-day events use DATE values, not midnight date-times. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Lines longer than 75 octets must be folded. UID collisions make clients merge unrelated events.

## Example run

```
[FIXABLE] cewaj event=1 recurrence rules with time zones expand differently across D
[FIXABLE] cewaj event=2 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] cewaj event=3 all-day events use DATE values, not midnight date-times
[FIXABLE] cewaj event=4 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] cewaj event=5 lines longer than 75 octets must be folded
[WARN] cewaj event=6 UID collisions make clients merge unrelated events
[FIXABLE] cewaj event=7 recurrence rules with time zones expand differently across D
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

cewaj only handles busy guard for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
