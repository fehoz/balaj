# balaj

This repository holds balaj, a dependency-free TypeScript helper that makes unused scan on environment files predictable.

balaj: compact env utility for unused scan (typescript)


## Links

- [Releases](https://github.com/fehoz/balaj/releases) and [wiki](https://github.com/fehoz/balaj/wiki)

## Install

```sh
npm install github:fehoz/balaj
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx balaj input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N variables |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

The tool exists because variable expansion like ${VAR} is loader-specific. A related trap is that duplicate keys silently override earlier ones.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Export prefixes are accepted by some loaders and not others.
- .env files have no single standard for quoting or escaping.
- Secrets end up in .env files that get committed.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed.

## Example report

```
balaj: variable 1: fix - variable expansion like ${VAR} is loader-specific
balaj: variable 2: fix - duplicate keys silently override earlier ones
balaj: variable 3: fix - multi-line values need quotes and are often mishandled
balaj: variable 4: fix - export prefixes are accepted by some loaders and not others
balaj: variable 5: warn - .env files have no single standard for quoting or escaping
balaj: variable 6: fix - secrets end up in .env files that get committed
balaj: variable 7: warn - variable expansion like ${VAR} is loader-specific
balaj: variable 8: fix - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
