# sisud

sisud exists because stone scorecard on measured quantities kept going wrong in our scripts.

sisud - stone scorecard for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

It is easy to assume this is solved. It is not: dimensionless ratios still need a stated base to compare, while kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/vub
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx sisud sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
sisud [pass] quantity #1: dimensionless ratios still need a stated base to compare
sisud [note] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
sisud [note] quantity #3: US customary and imperial gallons differ by about 20 percent
sisud [pass] quantity #4: the abbreviation m can mean metre or minute depending on con
sisud [note] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
sisud [pass] quantity #6: floating-point rounding makes repeated unit conversion drift
sisud [repair] quantity #7: dimensionless ratios still need a stated base to compare
sisud [note] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
sisud [note] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
