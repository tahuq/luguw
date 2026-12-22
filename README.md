# hicih

hicih is a streaming filter for NDJSON, letting you select, count and group records in huge logs using constant memory.

## Niche

Full query languages can do anything, at the price of a manual you must reread. Day to day you merely want failing requests, a tally by endpoint or the worst latency. Plain options handle exactly that handful of needs.

## Examples

```sh
hicih server.ndjson --pick time,route --where code=502
hicih server.ndjson --count --group route
hicih server.ndjson --top 3 latency --where 'latency>1200'
```

Dotted paths reach into objects (`user.address.city`), and numeric segments index lists, e.g. `items.2`.

## Flags

| Switch | What it does |
|---|---|
| `--where` | retain only rows passing a test; may be given several times |
| `--pick` | project chosen keys |
| `--group` | aggregate on one key |
| `--count` | tally bucket sizes |
| `--top` | highest N values |
| `--tsv` | emit columns instead of JSON |

Multiple conditions must all hold. Alternatives are written with `in` (`code in 429,503`) or handled by two invocations.

## Malformed lines

Production output is messy: tracebacks, truncated writes, ASCII art at boot. Unparseable rows get skipped and summed up on stderr when processing finishes. If you would rather abort immediately, `--strict` does so and tells you where.

## Resource use

Processing is strictly sequential, record by record. Grouping stores a tally per unique key and ranking keeps only N candidates, so consumption follows cardinality rather than input length. Gzip and zstd files are decompressed on the fly based on their magic bytes.

## Following a live file

`--follow` keeps reading as the file grows and reopens it after rotation by watching the inode. Group counts are then redrawn every two seconds, which is enough to watch a deploy settle.

## Exit status

The result is 0 if any record matched, 1 if none did and 2 on a usage error, following the grep convention so it slots into shell conditionals.

## Comparisons

The operators are `=`, `!=`, `<`, `>`, `~` for a regular expression and `in` for a list. Values are compared as numbers when both sides parse as numbers and as text otherwise. A missing field never matches, not even `!=`, so records without a status are not mistaken for successful ones; use `--missing status` to find them.

## Timestamps

Time filters accept `--since 15m` or an absolute RFC 3339 instant and apply to the field named by `--time-field`, which defaults to `ts`. Records with an unreadable time are counted alongside the parse failures.

## Composing

Output is JSON lines again unless you ask for a table, so one invocation can feed the next or be piped into any other tool.

## Installation

The program is one static binary with no runtime to install, so it can be copied onto a production host during an incident and deleted afterwards. It reads files and standard input and writes nothing except its results.

## When another tool fits better

Reshaping documents, joining two logs or computing percentiles over hours of data are better done with a real query engine. hicih is for the first five minutes of looking. The binary is under five megabytes, small enough to copy over a slow shell session.
