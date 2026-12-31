# bifot

bifot is a TypeScript utility that inspects dates and durations for cutoff review issues and returns a precise exit code.

bifot - cutoff review for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Getting it

```sh
npm install github:gomyx/vub
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bifot sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

Background. The IANA time zone database changes several times a year. On top of that, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
bifot [repair] timestamp #1: the IANA time zone database changes several times a year
bifot [pass] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
bifot [pass] timestamp #3: leap seconds exist in UTC but most systems ignore them
bifot [pass] timestamp #4: adding a month to January 31 has no single right answer
bifot [note] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
bifot [pass] timestamp #6: time zone abbreviations like CST are ambiguous across region
bifot [pass] timestamp #7: the IANA time zone database changes several times a year
bifot [repair] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
