# botoj: schema checker for environment files

botoj is a small TypeScript schema checker for environment files: it reads each variable, reports what it finds, and exits with a clear status code.

## Usage

```sh
npx botoj sample.txt
npx botoj --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--include", "sample.txt"]);
```

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: .env files have no single standard for quoting or escaping, and secrets end up in .env files that get committed.

## Install

```sh
npm install github:gomyx/duhoj  # then import from ./botoj
```

No runtime dependencies. Needs Node 20 or newer.

## Options

| Option | Effect |
|---|---|
| `--include GLOB` | only check paths matching GLOB |
| `--exclude GLOB` | skip paths matching GLOB |
| `--baseline FILE` | ignore findings already listed in FILE |
| `--fail-on warn|error` | choose which severity fails the run |
| `--quiet` | print nothing and only set the exit code |

## Example report

```
botoj: sample.txt:357: warn - .env files have no single standard fo
botoj: sample.txt:335: fix - secrets end up in .env files that get committed
botoj: sample.txt:20: fix - export prefixes are accepted by some loaders and not others
botoj: sample.txt:19: ok - variable expansion like ${VAR} is loader-specific
botoj: sample.txt:105: ok - multi-line values need quotes and are often mishandled
botoj: 5 variables checked, 5 need attention
```

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.

## Exit codes

- 0: every variable passed
- 1: at least one finding was reported
- 2: the input could not be read

## Configuration

```toml
[botoj]
max_findings = 114
fail_on_warn = true
sort = 10
```

Every key mirrors a command-line option; options on the command line win.

## FAQ

**What about very large inputs?**
It streams one variable at a time where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
If you already depend on one, use it. botoj is for scripts and CI jobs where one small file is easier to audit.

**Does it change my environment files?**
Only with `--fix`, and even then it writes a new file next to the input.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Output format

Each finding is one line: the tool name, `path:line`, a status (error, ok, fix, warn) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Notes

Duplicate keys silently override earlier ones, so botoj treats that case explicitly. Multi-line values need quotes and are often mishandled; the report says which rule fired.

## Testing

Fixtures are tiny on purpose: one variable per file, named after the problem it shows. Run them with `npm test`.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Paths in the report are relative to the working directory.

## Changelog

- 0.3.0: added a baseline file.
- 0.1.0: initial version.

## Common mistakes

- Duplicate keys silently override earlier ones; botoj flags it as `warn`.

## When not to use it

For one-off checks an editor plugin may be faster; botoj is built for scripts and CI.
