# cuzok

cuzok exists because tildes review on YAML documents kept going wrong in our scripts.

cuzok - tildes review for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Running it

```sh
npx cuzok sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. On top of that, tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:gomyx/vub
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- A document can hold several streams separated by ---.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
cuzok [pass] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
cuzok [note] document #2: tabs are not allowed for indentation, only spaces
cuzok [note] document #3: a document can hold several streams separated by ---
cuzok [repair] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
cuzok [pass] document #5: the Norway problem: unquoted NO, off and y become booleans u
cuzok [pass] document #6: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

cuzok only handles tildes review for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
