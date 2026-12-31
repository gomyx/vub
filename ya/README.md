# xaraw

I wrote xaraw after the third time constraint outline in version strings broke a release; it is one TypeScript file.

xaraw - constraint outline for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

The short version: pre-release versions sort before the release with the same core version. Also, a leading v is common in tags but not part of the semver grammar.

## Running it

```sh
npx xaraw sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:gomyx/vub
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid.

## Sample output

```
xaraw [repair] version #1: pre-release versions sort before the release with the same c
xaraw [note] version #2: a leading v is common in tags but not part of the semver gra
xaraw [note] version #3: caret ranges treat 0.x versions differently from 1.x and abo
xaraw [repair] version #4: numeric pre-release identifiers compare numerically, others 
xaraw [repair] version #5: build metadata after + is ignored for precedence
xaraw [repair] version #6: leading zeros in numeric fields are invalid
xaraw [repair] version #7: pre-release versions sort before the release with the same c
xaraw [repair] version #8: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

xaraw only handles constraint outline for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
