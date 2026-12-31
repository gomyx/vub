# faxez

I wrote faxez after the third time bailiwick verdict in DNS records broke a release; it is one TypeScript file.

faxez - bailiwick verdict for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Getting it

```sh
npm install github:gomyx/vub
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx faxez sample.dns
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
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, wildcard records do not match names that exist with other types.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- SPF allows at most 10 DNS lookups during evaluation.
- A CNAME cannot coexist with other records at the same name.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
faxez [note] record #1: TXT records longer than 255 bytes are split into several str
faxez [repair] record #2: wildcard records do not match names that exist with other ty
faxez [note] record #3: trailing dots make a name absolute; without one it may be co
faxez [repair] record #4: SPF allows at most 10 DNS lookups during evaluation
faxez [note] record #5: a CNAME cannot coexist with other records at the same name
faxez [note] record #6: TTLs are cached by resolvers, so lowering one takes effect o
faxez [pass] record #7: TXT records longer than 255 bytes are split into several str
faxez [repair] record #8: wildcard records do not match names that exist with other ty
faxez [note] record #9: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
