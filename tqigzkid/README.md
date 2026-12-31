# zaxop

zaxop exists because harmony measure on color values kept going wrong in our scripts.

zaxop - harmony measure for color values, in Python


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

Background. Hex colors come in 3, 4, 6 and 8 digit forms. On top of that, sRGB values are gamma-encoded, so averaging them darkens the result.

## Running it

```sh
python -m zaxop sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Getting it

```sh
pip install git+https://github.com/gomyx/vub
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
zaxop [pass] color #1: hex colors come in 3, 4, 6 and 8 digit forms
zaxop [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
zaxop [repair] color #3: alpha may be written as 0-1 or as a percentage
zaxop [pass] color #4: named CSS colors differ slightly from X11 names with the sam
zaxop [repair] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
zaxop [repair] color #6: WCAG contrast uses relative luminance, not perceived lightne
zaxop [pass] color #7: hex colors come in 3, 4, 6 and 8 digit forms
zaxop [note] color #8: sRGB values are gamma-encoded, so averaging them darkens the
zaxop [repair] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

zaxop only handles harmony measure for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
