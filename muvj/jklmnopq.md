# wepeh

I wrote wepeh after the third time projection grade in geographic coordinates broke a release; it is one Python file.

wepeh - projection grade for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

It is easy to assume this is solved. It is not: WGS84 and web mercator coordinates look alike but are not interchangeable, while degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m wepeh sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/gomyx/vub
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
wepeh [note] point #1: WGS84 and web mercator coordinates look alike but are not in
wepeh [note] point #2: degrees-minutes-seconds strings use several symbol conventio
wepeh [repair] point #3: polygons that cross the antimeridian need special handling
wepeh [pass] point #4: ring winding order matters in GeoJSON RFC 7946
wepeh [note] point #5: GeoJSON puts longitude before latitude, the reverse of most 
wepeh [repair] point #6: distance on a sphere is not Euclidean; haversine is the usua
wepeh [note] point #7: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

wepeh only handles projection grade for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

wepeh only handles projection grade for geographic coordinates. Anything else is left to other tools.
