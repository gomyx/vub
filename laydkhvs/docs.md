# fakim

fakim exists because kibi sample on measured quantities kept going wrong in our scripts.

fakim - kibi sample for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx fakim sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.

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
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
fakim [note] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
fakim [note] quantity #2: US customary and imperial gallons differ by about 20 percent
fakim [pass] quantity #3: dimensionless ratios still need a stated base to compare
fakim [repair] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
fakim [repair] quantity #5: floating-point rounding makes repeated unit conversion drift
fakim [pass] quantity #6: the abbreviation m can mean metre or minute depending on con
fakim [note] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

fakim only handles kibi sample for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
