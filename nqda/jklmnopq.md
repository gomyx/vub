# mipep

I wrote mipep after the third time gregorian rollup in dates and durations broke a release; it is one TypeScript file.

mipep - gregorian rollup for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

It is easy to assume this is solved. It is not: ISO 8601 allows week dates and ordinal dates as well as calendar dates, while time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:gomyx/vub
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx mipep sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
mipep [repair] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
mipep [pass] timestamp #2: time zone abbreviations like CST are ambiguous across region
mipep [note] timestamp #3: adding a month to January 31 has no single right answer
mipep [note] timestamp #4: leap seconds exist in UTC but most systems ignore them
mipep [pass] timestamp #5: the IANA time zone database changes several times a year
mipep [pass] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

mipep only handles gregorian rollup for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
