# jadav: linter for file paths

jadav is a small Python linter for file paths: it reads each path, reports what it finds, and exits with a clear status code.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: path length limits differ between systems and APIs, and case-insensitive file systems make Readme.md and README.md collide.

## Install

```sh
pip install "git+https://github.com/gomyx/duhoj#subdirectory=jadav"
```

No runtime dependencies. Needs Python 3.10 or newer.

## Usage

```sh
python -m jadav sample.txt
python -m jadav --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--fix", "sample.txt"])
raise SystemExit(code)
```

## Options

| Option | Effect |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--jobs N` | check N files in parallel |
| `--baseline FILE` | ignore findings already listed in FILE |
| `--fail-on warn|error` | choose which severity fails the run |
| `--color auto|always|never` | control colored output |

## Edge cases it handles

- Symlinks can make two different paths point to one file.
- Windows accepts both slashes but some APIs only one.

## Example report

```
jadav: sample.txt:210: warn - path length limits differ between systems and APIs
jadav: sample.txt:32: warn - case-insensitive file systems make Rea
jadav: sample.txt:102: fix - symlinks can make two different paths point to on
jadav: sample.txt:109: error - Windows accepts both slashes but some APIs only one
jadav: sample.txt:253: error - reserved names like CON and NUL canno
jadav: sample.txt:277: ok - Unicode file names may be stored in NFC or NFD depending on the OS
jadav: 6 paths checked, 2 need attention
```

## Exit codes

- 0: every path passed
- 2: at least one finding was reported
- 3: the input could not be read

## FAQ

**Can it run in CI?**
Yes. The exit code is the contract, and `--json` gives one machine-readable finding per line.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input print the same report.


## Limitations

It checks structure, not meaning; a well-formed path can still be wrong for your use.

## Configuration

```toml
[jadav]
baseline_enabled = false
strict = false
sort = 415
```

Every key mirrors a command-line option; options on the command line win.

## Notes

Unicode file names may be stored in NFC or NFD depending on the OS, so jadav treats that case explicitly. Reserved names like CON and NUL cannot be files on Windows; the report says which rule fired.

## Changelog

- 0.2.0: first public version.
- 0.1.0: initial version.

## Testing

Each edge case above has a fixture under `tests/` and a stored expected report; the suite compares them byte for byte. Run them with `python -m pytest`.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no plugin system; one file does one job.

## Output format

Each finding is one line: the tool name, `path:line`, a status (fix, error, ok, warn) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Common mistakes

- Reserved names like CON and NUL cannot be files on Windows; jadav flags it as `error`.
- Unicode file names may be stored in NFC or NFD depending on the OS; jadav flags it as `ok`.

## When not to use it

For one-off checks an editor plugin may be faster; jadav is built for scripts and CI.
