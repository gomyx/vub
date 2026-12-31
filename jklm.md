# rubuz

rubuz checks URLs for gopher hygiene problems and prints a short, stable report you can diff in CI.

rubuz - gopher hygiene for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

Background. Default ports (80, 443) are usually dropped in canonical form. On top of that, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m rubuz sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Query parameter order is not significant to most servers but breaks naive caching.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/gomyx/vub
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form.

## Sample output

```
rubuz [pass] URL #1: default ports (80, 443) are usually dropped in canonical for
rubuz [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
rubuz [note] URL #3: percent-encoding is case-insensitive in hex digits but many 
rubuz [repair] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
rubuz [pass] URL #5: query parameter order is not significant to most servers but
rubuz [note] URL #6: internationalized domain names are compared in punycode form
rubuz [repair] URL #7: default ports (80, 443) are usually dropped in canonical for
rubuz [pass] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
rubuz [repair] URL #9: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
