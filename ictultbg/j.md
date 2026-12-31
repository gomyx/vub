# cupuk

cupuk is a Python utility that inspects email addresses and headers for relay quota issues and returns a precise exit code.

cupuk - relay quota for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

It is easy to assume this is solved. It is not: internationalized addresses need SMTPUTF8 support end to end, while plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/gomyx/vub
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cupuk sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.
- A valid syntax says nothing about whether the mailbox exists.
- The local part is case-sensitive by spec but almost never in practice.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
cupuk [note] address #1: internationalized addresses need SMTPUTF8 support end to end
cupuk [repair] address #2: plus addressing (user+tag) is supported by many providers bu
cupuk [repair] address #3: display names with commas must be quoted
cupuk [pass] address #4: header lines must be folded under 998 characters
cupuk [repair] address #5: a valid syntax says nothing about whether the mailbox exists
cupuk [pass] address #6: the local part is case-sensitive by spec but almost never in
cupuk [repair] address #7: internationalized addresses need SMTPUTF8 support end to end
cupuk [pass] address #8: plus addressing (user+tag) is supported by many providers bu
cupuk [note] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
