# manal: consistency checker for checksums and digests

manal is a small TypeScript consistency checker for checksums and digests: it reads each digest, reports what it finds, and exits with a clear status code.

## Why

In practice two things go wrong: truncated digests are common in UIs but weaker, and line-ending conversion changes the hash of a text file. manal reports both instead of guessing.

## Usage

```sh
npx manal sample.txt
npx manal --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--baseline", "sample.txt"]);
```

## Example report

```
manal: sample.txt:355: warn - truncated digests are common in UIs but weake
manal: sample.txt:30: error - line-ending conversion changes the hash of a text file
manal: sample.txt:390: warn - hex digests may be upper or lower case for the same value
manal: sample.txt:384: error - SRI strings prefix the algorithm name, which plai
manal: sample.txt:63: error - base64 and base64url encodings differ in two characters and p
manal: 5 digests checked, 4 need attention
```

## Edge cases it handles

- Hex digests may be upper or lower case for the same value.
- SRI strings prefix the algorithm name, which plain digests lack.
- Base64 and base64url encodings differ in two characters and padding.

## Install

```sh
npm install github:gomyx/duhoj  # then import from ./manal
```

No runtime dependencies. Needs Node 20 or newer.

## Options

| Option | Effect |
|---|---|
| `--baseline FILE` | ignore findings already listed in FILE |
| `--stdin` | read from standard input |
| `--strict` | stop at the first problem instead of collecting all of them |
| `--color auto|always|never` | control colored output |
| `--exclude GLOB` | skip paths matching GLOB |
| `--max N` | stop after N findings |

## Configuration

```toml
[manal]
baseline_enabled = true
strict = false
fail_on_warn = true
```

Every key mirrors a command-line option; options on the command line win.

## Exit codes

- 0: every digest passed
- 2: at least one finding was reported
- 3: the input could not be read

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Does it need network access?**
No. It reads local files or standard input and never opens a connection.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input print the same report.


## Output format

Each finding is one line: the tool name, `path:line`, a status (fix, warn, ok, error) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Notes

The same file hashed in text mode on Windows can differ, so manal treats that case explicitly. Base64 and base64url encodings differ in two characters and padding; the report says which rule fired.

## Design choices

The parser never guesses silently; it reports ambiguity. Paths in the report are relative to the working directory. Defaults are strict; flags relax them.

## Testing

The tests run every fixture through the same entry point the command line uses, so a passing suite means the CLI behaves the same way. Add a fixture for every bug you fix.

## Changelog

- 0.3.0: added `--json` output.
- 0.1.0: initial version.

## Common mistakes

- The same file hashed in text mode on Windows can differ; manal flags it as `error`.

## When not to use it

If you need to rewrite checksums and digests in bulk, use a full parser library; manal only reports and makes small, safe fixes.
