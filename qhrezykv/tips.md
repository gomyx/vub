# haxud

I wrote haxud after the third time csync sweep in DNS records broke a release; it is one TypeScript file.

haxud - csync sweep for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/vub/releases) and [wiki](https://github.com/gomyx/vub/wiki)

## Getting it

```sh
npm install github:gomyx/vub
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx haxud sample.dns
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
| `--limit N` | inspect at most N records |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: a CNAME cannot coexist with other records at the same name. Also, wildcard records do not match names that exist with other types.

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
haxud [pass] record #1: a CNAME cannot coexist with other records at the same name
haxud [pass] record #2: wildcard records do not match names that exist with other ty
haxud [note] record #3: SPF allows at most 10 DNS lookups during evaluation
haxud [repair] record #4: TTLs are cached by resolvers, so lowering one takes effect o
haxud [pass] record #5: trailing dots make a name absolute; without one it may be co
haxud [pass] record #6: TXT records longer than 255 bytes are split into several str
haxud [pass] record #7: a CNAME cannot coexist with other records at the same name
haxud [note] record #8: wildcard records do not match names that exist with other ty
haxud [repair] record #9: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
