# kojel

kojel exists because quotedkey lineage on TOML files kept going wrong in our scripts.

kojel - quotedkey lineage for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

It is easy to assume this is solved. It is not: inline tables cannot span multiple lines in TOML 1.0, while arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m kojel sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/gomyx/vub
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
kojel [pass] table #1: inline tables cannot span multiple lines in TOML 1.0
kojel [note] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
kojel [pass] table #3: a table cannot be defined twice, even with the same keys
kojel [repair] table #4: local date-times carry no offset and are easy to misread as 
kojel [note] table #5: integers are 64-bit, so larger values must be strings
kojel [repair] table #6: dotted keys and table headers can define the same table in c
kojel [note] table #7: inline tables cannot span multiple lines in TOML 1.0
kojel [pass] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

kojel only handles quotedkey lineage for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
