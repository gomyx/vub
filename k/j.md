# huwix

huwix checks Dockerfiles for depends hygiene problems and prints a short, stable report you can diff in CI.

huwix - depends hygiene for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

Background. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. On top of that, ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m huwix sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.
- The latest tag is mutable and breaks reproducible builds.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/gomyx/vub
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
huwix [pass] instruction #1: each RUN line creates a layer, so cleanup in a later line do
huwix [pass] instruction #2: ADD auto-extracts local tar archives while COPY does not
huwix [repair] instruction #3: build arguments declared before FROM are only visible to FRO
huwix [pass] instruction #4: a .dockerignore file controls what reaches the build context
huwix [note] instruction #5: the latest tag is mutable and breaks reproducible builds
huwix [repair] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
huwix [note] instruction #7: each RUN line creates a layer, so cleanup in a later line do
huwix [note] instruction #8: ADD auto-extracts local tar archives while COPY does not
huwix [pass] instruction #9: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
