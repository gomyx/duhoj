# ratar: cron linter

ratar is a small TypeScript linter for cron schedules: it reads each expression, reports what it finds, and exits with a clear status code.

## Usage

```sh
npx ratar sample.txt
npx ratar --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--color", "sample.txt"]);
```

## Why

Time zones must be explicit or the host clock decides. That alone breaks more pipelines than people expect, and on top of it daylight-saving transitions can skip or repeat a scheduled hour.

## Install

```sh
npm install github:gomyx/duhoj  # then import from ./ratar
```

No runtime dependencies. Needs Node 20 or newer.

## Options

| Option | Effect |
|---|---|
| `--color auto|always|never` | control colored output |
| `--summary` | print only the totals line |
| `--baseline FILE` | ignore findings already listed in FILE |
| `--quiet` | print nothing and only set the exit code |
| `--include GLOB` | only check paths matching GLOB |

## Example report

```
ratar: sample.txt:303: ok - time zones must be explicit or the host clock decides
ratar: sample.txt:106: error - daylight-saving transitions can skip
ratar: sample.txt:372: error - quiet hours spanning midnight need wrap-around logic
ratar: sample.txt:326: ok - some implementations accept seconds as a sixth
ratar: 4 expressions checked, 1 need attention
```

## Edge cases it handles

- Quiet hours spanning midnight need wrap-around logic.
- Some implementations accept seconds as a sixth field and others reject it.

## Exit codes

- 0: every expression passed
- 1: at least one finding was reported
- 2: the input could not be read

## Configuration

```toml
[ratar]
strict = false
max_findings = true
fail_on_warn = false
```

Every key mirrors a command-line option; options on the command line win.

## FAQ

**Does it need network access?**
No. It reads local files or standard input and never opens a connection.

**What about very large inputs?**
It streams one expression at a time where the format allows, so memory stays roughly flat.

**Which versions are supported?**
Node 20 or newer; nothing else is required.


## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle and moves on.

## Notes

@reboot and other macros are not portable across schedulers, so ratar treats that case explicitly. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed; the report says which rule fired.

## Changelog

- 0.2.0: sorted findings by location.
- 0.1.0: initial version.

## Testing

Each edge case above has a fixture under `tests/` and a stored expected report; the suite compares them byte for byte. Add a fixture for every bug you fix.

## Design choices

There is no plugin system; one file does one job. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Output format

Each finding is one line: the tool name, `path:line`, a status (warn, fix, ok, error) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Common mistakes

- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed; ratar flags it as `fix`.
- @reboot and other macros are not portable across schedulers; ratar flags it as `warn`.

## When not to use it

For one-off checks an editor plugin may be faster; ratar is built for scripts and CI.
