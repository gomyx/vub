# mocum

I wrote mocum after the third time stub verdict in DNS records broke a release; it is one TypeScript file.

mocum - stub verdict for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

It is easy to assume this is solved. It is not: TXT records longer than 255 bytes are split into several strings, while TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/vub
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx mocum sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `--fail-fast` | stop at the first finding |

## What it catches

- Wildcard records do not match names that exist with other types.
- SPF allows at most 10 DNS lookups during evaluation.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Known gaps

Malformed records are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name.

## Sample output

```
mocum [pass] record #1: TXT records longer than 255 bytes are split into several str
mocum [note] record #2: TTLs are cached by resolvers, so lowering one takes effect o
mocum [note] record #3: wildcard records do not match names that exist with other ty
mocum [note] record #4: SPF allows at most 10 DNS lookups during evaluation
mocum [repair] record #5: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

mocum only handles stub verdict for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
