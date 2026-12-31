# hulot

hulot is a Python utility that inspects color values for luminance ranking issues and returns a precise exit code.

hulot - luminance ranking for color values, in Python


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

Background. Hex colors come in 3, 4, 6 and 8 digit forms. On top of that, WCAG contrast uses relative luminance, not perceived lightness.

## Running it

```sh
python -m hulot sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Getting it

```sh
pip install git+https://github.com/gomyx/vub
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
hulot [repair] color #1: hex colors come in 3, 4, 6 and 8 digit forms
hulot [repair] color #2: WCAG contrast uses relative luminance, not perceived lightne
hulot [repair] color #3: named CSS colors differ slightly from X11 names with the sam
hulot [note] color #4: sRGB values are gamma-encoded, so averaging them darkens the
hulot [pass] color #5: alpha may be written as 0-1 or as a percentage
hulot [note] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
hulot [repair] color #7: hex colors come in 3, 4, 6 and 8 digit forms
hulot [pass] color #8: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

hulot only handles luminance ranking for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
