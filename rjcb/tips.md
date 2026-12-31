# honof

honof is a TypeScript utility that inspects DNS records for nxdomain sweep issues and returns a precise exit code.

honof - nxdomain sweep for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx honof sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.
- SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:gomyx/vub
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
honof [repair] record #1: TXT records longer than 255 bytes are split into several str
honof [pass] record #2: trailing dots make a name absolute; without one it may be co
honof [note] record #3: TTLs are cached by resolvers, so lowering one takes effect o
honof [repair] record #4: a CNAME cannot coexist with other records at the same name
honof [pass] record #5: wildcard records do not match names that exist with other ty
honof [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
honof [note] record #7: TXT records longer than 255 bytes are split into several str
honof [repair] record #8: trailing dots make a name absolute; without one it may be co
honof [note] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

honof only handles nxdomain sweep for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
