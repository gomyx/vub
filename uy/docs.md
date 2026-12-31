# wezih

I wrote wezih after the third time ampere measure in measured quantities broke a release; it is one TypeScript file.

wezih - ampere measure for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Running it

```sh
npx wezih sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: floating-point rounding makes repeated unit conversion drift, while kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/vub
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare.

## Sample output

```
wezih [note] quantity #1: floating-point rounding makes repeated unit conversion drift
wezih [note] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
wezih [repair] quantity #3: the abbreviation m can mean metre or minute depending on con
wezih [pass] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
wezih [note] quantity #5: US customary and imperial gallons differ by about 20 percent
wezih [note] quantity #6: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
