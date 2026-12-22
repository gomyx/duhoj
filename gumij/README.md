# gumij: INI schema checker

gumij is a small Python schema checker for INI and config files: it reads each setting, reports what it finds, and exits with a clear status code.

## Why

Two details cause most bugs here. First, inline comments after a value are part of the value for some parsers. Second, there is no INI standard; every parser picks its own comment and escape rules.

## Install

```sh
pip install "git+https://github.com/gomyx/duhoj#subdirectory=gumij"
```

No runtime dependencies. Needs Python 3.10 or newer.

## Usage

```sh
python -m gumij sample.txt
python -m gumij --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--stdin", "sample.txt"])
raise SystemExit(code)
```

## Options

| Option | Effect |
|---|---|
| `--stdin` | read from standard input |
| `--fix` | write a corrected copy next to the input |
| `--sort` | sort findings by location before printing |
| `--baseline FILE` | ignore findings already listed in FILE |
| `--include GLOB` | only check paths matching GLOB |
| `--color auto|always|never` | control colored output |
| `--exclude GLOB` | skip paths matching GLOB |

## Edge cases it handles

- Section names may or may not be case-sensitive.
- Line continuation with leading whitespace is a Python configparser feature.

## Example report

```
gumij: sample.txt:281: warn - inline comments after a value are part of the value for s
gumij: sample.txt:366: warn - there is no INI standard; every pars
gumij: sample.txt:190: fix - section names may or may not be case-sensitive
gumij: sample.txt:307: fix - line continuation with leading whitespace is a
gumij: sample.txt:148: warn - keys outside any section are accepted by some parsers and reject
gumij: sample.txt:128: error - repeated keys either override, append or raise,
gumij: sample.txt:275: ok - inline comments after a value are part of the value for some par
gumij: 7 settings checked, 3 need attention
```

## Exit codes

- 0: every setting passed
- 2: at least one finding was reported
- 3: the input could not be read

## FAQ

**How do I silence one finding?**
Add it to a baseline file and pass `--baseline`; the rest of the report is unchanged.

**Does it change my INI and config files?**
Only with `--fix`, and even then it writes a new file next to the input.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input print the same report.


## Limitations

It does not try to repair every malformed setting; it reports what it cannot handle and moves on.

## Configuration

```toml
[gumij]
baseline_enabled = false
strict = 236
max_findings = 54
```

Every key mirrors a command-line option; options on the command line win.

## Notes

Repeated keys either override, append or raise, depending on the library, so gumij treats that case explicitly. Keys outside any section are accepted by some parsers and rejected by others; the report says which rule fired.

## Changelog

- 0.4.0: first public version.
- 0.1.0: initial version.

## Design choices

Errors go to stderr and findings to stdout. There is no plugin system; one file does one job. Findings are sorted so output is stable.

## Output format

Each finding is one line: the tool name, `path:line`, a status (error, ok, fix, warn) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Testing

Fixtures are tiny on purpose: one setting per file, named after the problem it shows. Add a fixture for every bug you fix.
