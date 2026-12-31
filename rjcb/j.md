# woduw

woduw checks URLs for params lineage problems and prints a short, stable report you can diff in CI.

woduw - params lineage for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/vub
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m woduw sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: internationalized domain names are compared in punycode form, while percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Default ports (80, 443) are usually dropped in canonical form.
- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
woduw [note] URL #1: internationalized domain names are compared in punycode form
woduw [pass] URL #2: percent-encoding is case-insensitive in hex digits but many 
woduw [note] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
woduw [note] URL #4: default ports (80, 443) are usually dropped in canonical for
woduw [note] URL #5: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

woduw only handles params lineage for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
