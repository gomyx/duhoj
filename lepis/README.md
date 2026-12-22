# lepis: size checker for file paths

lepis is a small Python size checker for file paths: it reads each path, reports what it finds, and exits with a clear status code.

## Usage

```sh
python -m lepis sample.txt
python -m lepis --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--strict", "sample.txt"])
raise SystemExit(code)
```

## Why

Path length limits differ between systems and APIs. That alone breaks more pipelines than people expect, and on top of it Unicode file names may be stored in NFC or NFD depending on the OS.

## Install

```sh
pip install "git+https://github.com/gomyx/duhoj#subdirectory=lepis"
```

No runtime dependencies. Needs Python 3.10 or newer.

## Options

| Option | Effect |
|---|---|
| `--strict` | stop at the first problem instead of collecting all of them |
| `--fail-on warn|error` | choose which severity fails the run |
| `--summary` | print only the totals line |
| `--jobs N` | check N files in parallel |
| `--sort` | sort findings by location before printing |
| `--baseline FILE` | ignore findings already listed in FILE |
| `--max N` | stop after N findings |

## Example report

```
lepis: sample.txt:33: warn - path length limits differ between syste
lepis: sample.txt:345: ok - Unicode file names may be stored in NFC or NFD depending o
lepis: sample.txt:282: error - Windows accepts both slashes but some A
lepis: sample.txt:90: error - case-insensitive file systems make Readme.md and README.md collid
lepis: 4 paths checked, 2 need attention
```

## Edge cases it handles

- Windows accepts both slashes but some APIs only one.
- Case-insensitive file systems make Readme.md and README.md collide.

## Exit codes

- 0: every path passed
- 2: at least one finding was reported
- 3: the input could not be read

## Configuration

```toml
[lepis]
baseline_enabled = false
sort = 83
jobs = false
```

Every key mirrors a command-line option; options on the command line win.

## FAQ

**How do I silence one finding?**
Add it to a baseline file and pass `--baseline`; the rest of the report is unchanged.

**Why not use a bigger library?**
If you already depend on one, use it. lepis is for scripts and CI jobs where one small file is easier to audit.

**Which versions are supported?**
Python 3.10 or newer; nothing else is required.


## Limitations

It does not try to repair every malformed path; it reports what it cannot handle and moves on.

## Testing

Each edge case above has a fixture under `tests/` and a stored expected report; the suite compares them byte for byte. A failing fixture prints a diff of expected and actual output.

## Output format

Each finding is one line: the tool name, `path:line`, a status (warn, error, ok, fix) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Design choices

Line and column numbers are 1-based, like most editors. There is no plugin system; one file does one job. Paths in the report are relative to the working directory.

## Changelog

- 0.4.0: sorted findings by location.
- 0.1.0: initial version.

## Notes

Symlinks can make two different paths point to one file, so lepis treats that case explicitly. Reserved names like CON and NUL cannot be files on Windows; the report says which rule fired.

## Common mistakes

- Reserved names like CON and NUL cannot be files on Windows; lepis flags it as `warn`.
- Symlinks can make two different paths point to one file; lepis flags it as `warn`.

## When not to use it

If your file paths come from one trusted generator and never change by hand, a schema test in that generator is simpler.
