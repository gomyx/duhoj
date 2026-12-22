# fuzet: formatter for measured quantities

fuzet is a small TypeScript formatter for measured quantities: it reads each quantity, reports what it finds, and exits with a clear status code.

## Install

```sh
npm install github:gomyx/duhoj  # then import from ./fuzet
```

No runtime dependencies. Needs Node 20 or newer.

## Usage

```sh
npx fuzet sample.txt
npx fuzet --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-on", "sample.txt"]);
```

## Options

| Option | Effect |
|---|---|
| `--fail-on warn|error` | choose which severity fails the run |
| `--jobs N` | check N files in parallel |
| `--baseline FILE` | ignore findings already listed in FILE |
| `--fix` | write a corrected copy next to the input |
| `--color auto|always|never` | control colored output |

## Exit codes

- 0: every quantity passed
- 1: at least one finding was reported
- 3: the input could not be read

## Why

Two details cause most bugs here. First, dimensionless ratios still need a stated base to compare. Second, the abbreviation m can mean metre or minute depending on context.

## Edge cases it handles

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.

## Example report

```
fuzet: sample.txt:342: fix - dimensionless ratios still need a state
fuzet: sample.txt:300: error - the abbreviation m can mean metre or minute
fuzet: sample.txt:285: ok - kB means 1000 bytes and KiB means 10
fuzet: sample.txt:241: error - floating-point rounding makes repeated unit conversion
fuzet: sample.txt:220: fix - US customary and imperial gallons differ by about 20 percent
fuzet: sample.txt:380: warn - Fahrenheit-Celsius conversion has an offset,
fuzet: 6 quantitys checked, 4 need attention
```

## FAQ

**Does it change my measured quantities?**
Only with `--fix`, and even then it writes a new file next to the input.

**How do I silence one finding?**
Add it to a baseline file and pass `--baseline`; the rest of the report is unchanged.

**Can it run in CI?**
Yes. The exit code is the contract, and `--json` gives one machine-readable finding per line.


## Limitations

It does not try to repair every malformed quantity; it reports what it cannot handle and moves on.

## Testing

The tests run every fixture through the same entry point the command line uses, so a passing suite means the CLI behaves the same way. Add a fixture for every bug you fix.

## Notes

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it, so fuzet treats that case explicitly. US customary and imperial gallons differ by about 20 percent; the report says which rule fired.

## Output format

Each finding is one line: the tool name, `path:line`, a status (ok, error, warn, fix) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Changelog

- 0.1.0: first public version.
- 0.1.0: initial version.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no plugin system; one file does one job.

## Common mistakes

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it; fuzet flags it as `fix`.
