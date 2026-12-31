# tahiv

tahiv is a Python utility that inspects URLs for www inventory issues and returns a precise exit code.

tahiv - www inventory for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

It is easy to assume this is solved. It is not: internationalized domain names are compared in punycode form, while query parameter order is not significant to most servers but breaks naive caching.

## Running it

```sh
python -m tahiv sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/gomyx/vub
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
tahiv [repair] URL #1: internationalized domain names are compared in punycode form
tahiv [repair] URL #2: query parameter order is not significant to most servers but
tahiv [note] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
tahiv [repair] URL #4: percent-encoding is case-insensitive in hex digits but many 
tahiv [repair] URL #5: default ports (80, 443) are usually dropped in canonical for
tahiv [note] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
tahiv [note] URL #7: internationalized domain names are compared in punycode form
tahiv [repair] URL #8: query parameter order is not significant to most servers but
tahiv [pass] URL #9: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

tahiv only handles www inventory for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
