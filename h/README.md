# nowav

I wrote nowav after the third time betanum inventory in version strings broke a release; it is one TypeScript file.

nowav - betanum inventory for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Getting it

```sh
npm install github:gomyx/vub
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx nowav sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: build metadata after + is ignored for precedence. Also, caret ranges treat 0.x versions differently from 1.x and above.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
nowav [note] version #1: build metadata after + is ignored for precedence
nowav [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
nowav [repair] version #3: a leading v is common in tags but not part of the semver gra
nowav [repair] version #4: pre-release versions sort before the release with the same c
nowav [repair] version #5: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

nowav only handles betanum inventory for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
