# pahif: JSON audit tool

pahif is a small TypeScript audit tool for JSON documents: it reads each document, reports what it finds, and exits with a clear status code.

## Install

```sh
npm install github:gomyx/duhoj  # then import from ./pahif
```

No runtime dependencies. Needs Node 20 or newer.

## Usage

```sh
npx pahif sample.json
npx pahif --json sample.json > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--max", "sample.json"]);
```

## Options

| Option | Effect |
|---|---|
| `--max N` | stop after N findings |
| `--fix` | write a corrected copy next to the input |
| `--summary` | print only the totals line |
| `--fail-on warn|error` | choose which severity fails the run |
| `--include GLOB` | only check paths matching GLOB |
| `--strict` | stop at the first problem instead of collecting all of them |
| `--sort` | sort findings by location before printing |

## Exit codes

- 0: every document passed
- 1: at least one finding was reported
- 2: the input could not be read

## Why

The tool exists because deeply nested arrays can exhaust a recursive parser's stack. A related trap is that duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Edge cases it handles

- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Key order is not significant, so canonical output needs an explicit sort.
- NaN and Infinity are not valid JSON even though JavaScript can print them.

## Example report

```
pahif: sample.json:293: fix - deeply nested arrays can exhaust a r
pahif: sample.json:264: error - duplicate object keys are legal per RFC 8259 but mo
pahif: sample.json:310: ok - a UTF-8 byte order mark before the first
pahif: sample.json:89: error - key order is not significant, so canonical output
pahif: sample.json:294: error - NaN and Infinity are not valid JSON
pahif: sample.json:117: fix - integers above 2^53 lose precision whe
pahif: sample.json:261: ok - deeply nested arrays can exhaust a recursive parser's sta
pahif: 7 documents checked, 1 need attention
```

## FAQ

**Can it run in CI?**
Yes. The exit code is the contract, and `--json` gives one machine-readable finding per line.

**Why not use a bigger library?**
If you already depend on one, use it. pahif is for scripts and CI jobs where one small file is easier to audit.

**Does it need network access?**
No. It reads local files or standard input and never opens a connection.

**Does it change my JSON documents?**
Only with `--fix`, and even then it writes a new file next to the input.


## Limitations

Locale-specific formats are detected but not converted.

## Output format

Each finding is one line: the tool name, `path:line`, a status (error, warn, fix, ok) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Notes

Integers above 2^53 lose precision when parsed as IEEE-754 doubles, so pahif treats that case explicitly. NaN and Infinity are not valid JSON even though JavaScript can print them; the report says which rule fired.

## Changelog

- 0.2.0: added a baseline file.
- 0.1.0: initial version.

## Testing

Each edge case above has a fixture under `tests/` and a stored expected report; the suite compares them byte for byte. A failing fixture prints a diff of expected and actual output.

## Design choices

Paths in the report are relative to the working directory. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Common mistakes

- Integers above 2^53 lose precision when parsed as IEEE-754 doubles; pahif flags it as `warn`.

## When not to use it

If you need to rewrite JSON documents in bulk, use a full parser library; pahif only reports and makes small, safe fixes.
