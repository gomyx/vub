# ratez

ratez exists because strings scorecard on TOML files kept going wrong in our scripts.

ratez - strings scorecard for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

The short version: a table cannot be defined twice, even with the same keys. Also, dotted keys and table headers can define the same table in conflicting ways.

## Running it

```sh
python -m ratez sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.
- Local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/gomyx/vub
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
ratez [pass] table #1: a table cannot be defined twice, even with the same keys
ratez [repair] table #2: dotted keys and table headers can define the same table in c
ratez [pass] table #3: inline tables cannot span multiple lines in TOML 1.0
ratez [repair] table #4: integers are 64-bit, so larger values must be strings
ratez [note] table #5: local date-times carry no offset and are easy to misread as 
ratez [pass] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
ratez [pass] table #7: a table cannot be defined twice, even with the same keys
ratez [repair] table #8: dotted keys and table headers can define the same table in c
ratez [pass] table #9: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

ratez only handles strings scorecard for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
