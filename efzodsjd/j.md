# sukif

sukif checks geographic coordinates for mercator checkup problems and prints a short, stable report you can diff in CI.

sukif - mercator checkup for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/vub
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sukif sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N points |

## Motivation

Background. Degrees-minutes-seconds strings use several symbol conventions. On top of that, ring winding order matters in GeoJSON RFC 7946.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Polygons that cross the antimeridian need special handling.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
sukif [note] point #1: degrees-minutes-seconds strings use several symbol conventio
sukif [note] point #2: ring winding order matters in GeoJSON RFC 7946
sukif [repair] point #3: WGS84 and web mercator coordinates look alike but are not in
sukif [repair] point #4: GeoJSON puts longitude before latitude, the reverse of most 
sukif [repair] point #5: polygons that cross the antimeridian need special handling
sukif [repair] point #6: distance on a sphere is not Euclidean; haversine is the usua
sukif [note] point #7: degrees-minutes-seconds strings use several symbol conventio
sukif [repair] point #8: ring winding order matters in GeoJSON RFC 7946
sukif [note] point #9: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
