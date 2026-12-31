# ruzoz

ruzoz checks version strings for upgrade sample problems and prints a short, stable report you can diff in CI.

ruzoz - upgrade sample for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

Background. Numeric pre-release identifiers compare numerically, others lexically. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## Running it

```sh
npx ruzoz sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.
- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:gomyx/vub
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version.

## Sample output

```
ruzoz [repair] version #1: numeric pre-release identifiers compare numerically, others 
ruzoz [note] version #2: caret ranges treat 0.x versions differently from 1.x and abo
ruzoz [note] version #3: build metadata after + is ignored for precedence
ruzoz [note] version #4: leading zeros in numeric fields are invalid
ruzoz [pass] version #5: a leading v is common in tags but not part of the semver gra
ruzoz [note] version #6: pre-release versions sort before the release with the same c
ruzoz [note] version #7: numeric pre-release identifiers compare numerically, others 
ruzoz [pass] version #8: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

ruzoz only handles upgrade sample for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
