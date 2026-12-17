# luguw

luguw validates XML documents for c14n map and reports problems in a stable, sortable format.

C14n map checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about c14n map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/luguw/releases) and [wiki](https://github.com/tahuq/luguw/wiki)

## Setup

```sh
npm install github:tahuq/luguw
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx luguw sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N elements |

## The problem

What goes wrong in practice: an XML declaration's encoding must match the actual bytes; and separately, external entities can read local files if the parser resolves them (XXE).

## Checks

- CDATA sections and escaped text are equivalent after parsing.
- Attribute order is not significant, so canonical form needs sorting.
- Whitespace between elements may or may not be significant.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

An XML declaration's encoding must match the actual bytes. External entities can read local files if the parser resolves them (XXE). CDATA sections and escaped text are equivalent after parsing. Attribute order is not significant, so canonical form needs sorting. Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Example run

```
[FIXABLE] luguw element=1 an XML declaration's encoding must match the actual bytes
[WARN] luguw element=2 external entities can read local files if the parser resolve
[WARN] luguw element=3 CDATA sections and escaped text are equivalent after parsing
[WARN] luguw element=4 attribute order is not significant, so canonical form needs 
[OK] luguw element=5 whitespace between elements may or may not be significant
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
