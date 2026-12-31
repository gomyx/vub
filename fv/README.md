# sefej

sefej is a TypeScript utility that inspects YAML documents for anchorref quota issues and returns a precise exit code.

sefej - anchorref quota for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

Background. Tabs are not allowed for indentation, only spaces. On top of that, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:gomyx/vub
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx sefej sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
sefej [repair] document #1: tabs are not allowed for indentation, only spaces
sefej [note] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
sefej [pass] document #3: anchors and aliases can expand exponentially (the billion la
sefej [note] document #4: a document can hold several streams separated by ---
sefej [pass] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
sefej [pass] document #6: the Norway problem: unquoted NO, off and y become booleans u
sefej [note] document #7: tabs are not allowed for indentation, only spaces
sefej [repair] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
sefej [note] document #9: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
