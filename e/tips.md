# jaqux

jaqux checks URLs for amp findings problems and prints a short, stable report you can diff in CI.

jaqux - amp findings for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

The short version: percent-encoding is case-insensitive in hex digits but many tools compare bytes. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m jaqux sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/gomyx/vub
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
jaqux [pass] URL #1: percent-encoding is case-insensitive in hex digits but many 
jaqux [repair] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
jaqux [repair] URL #3: query parameter order is not significant to most servers but
jaqux [pass] URL #4: default ports (80, 443) are usually dropped in canonical for
jaqux [note] URL #5: internationalized domain names are compared in punycode form
jaqux [repair] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
jaqux [repair] URL #7: percent-encoding is case-insensitive in hex digits but many 
jaqux [pass] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
jaqux [pass] URL #9: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

jaqux only handles amp findings for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
