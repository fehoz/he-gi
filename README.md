# zoqud

This repository holds zoqud, a dependency-free TypeScript helper that makes dotenv lint on environment files predictable.

zoqud: compact env utility for dotenv lint (typescript)


## Links

- [Releases](https://github.com/fehoz/he-gi/releases) and [wiki](https://github.com/fehoz/he-gi/wiki)

## Why

The tool exists because .env files have no single standard for quoting or escaping. A related trap is that export prefixes are accepted by some loaders and not others.

## Usage

```sh
npx zoqud input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Duplicate keys silently override earlier ones.
- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.
- Secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/he-gi
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N variables |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

.env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed.

## Example report

```
zoqud: variable 1: ok - .env files have no single standard for quoting or escaping
zoqud: variable 2: fix - export prefixes are accepted by some loaders and not others
zoqud: variable 3: fix - duplicate keys silently override earlier ones
zoqud: variable 4: warn - variable expansion like ${VAR} is loader-specific
zoqud: variable 5: fix - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

zoqud only handles dotenv lint for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest variable that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
