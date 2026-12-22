# sugun: pretty-printer for locale identifiers

sugun is a small Python pretty-printer for locale identifiers: it reads each locale, reports what it finds, and exits with a clear status code.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: plural rules vary: some languages have six plural forms, and number formatting swaps comma and period between locales.

## Install

```sh
pip install "git+https://github.com/gomyx/duhoj#subdirectory=sugun"
```

No runtime dependencies. Needs Python 3.10 or newer.

## Usage

```sh
python -m sugun sample.txt
python -m sugun --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--max", "sample.txt"])
raise SystemExit(code)
```

## Options

| Option | Effect |
|---|---|
| `--max N` | stop after N findings |
| `--color auto|always|never` | control colored output |
| `--jobs N` | check N files in parallel |
| `--exclude GLOB` | skip paths matching GLOB |
| `--stdin` | read from standard input |

## Edge cases it handles

- Fallback chains decide what a user sees when a translation is missing.
- Script subtags like zh-Hant matter more than region for Chinese.

## Example report

```
sugun: sample.txt:1: ok - plural rules vary: some languages have six plural forms
sugun: sample.txt:92: ok - number formatting swaps comma and period between locales
sugun: sample.txt:16: ok - fallback chains decide what a user sees whe
sugun: sample.txt:323: fix - script subtags like zh-Hant matter more than region
sugun: sample.txt:99: warn - BCP 47 tags use hyphens while POSIX locales use underscores
sugun: sample.txt:180: warn - sorting order depends on locale, not on code point order
sugun: sample.txt:191: error - plural rules vary: some languages have six
sugun: 7 locales checked, 7 need attention
```

## Exit codes

- 0: every locale passed
- 1: at least one finding was reported
- 4: the input could not be read

## FAQ

**Does it need network access?**
No. It reads local files or standard input and never opens a connection.

**What about very large inputs?**
It streams one locale at a time where the format allows, so memory stays roughly flat.


## Limitations

It checks structure, not meaning; a well-formed locale can still be wrong for your use.

## Configuration

```toml
[sugun]
jobs = false
strict = 471
color = false
```

Every key mirrors a command-line option; options on the command line win.

## Notes

Sorting order depends on locale, not on code point order, so sugun treats that case explicitly. BCP 47 tags use hyphens while POSIX locales use underscores; the report says which rule fired.

## Testing

Each edge case above has a fixture under `tests/` and a stored expected report; the suite compares them byte for byte. Run them with `python -m pytest`.

## Changelog

- 0.4.0: added `--json` output.
- 0.1.0: initial version.

## Output format

Each finding is one line: the tool name, `path:line`, a status (warn, ok, error, fix) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. There is no plugin system; one file does one job.

## Common mistakes

- BCP 47 tags use hyphens while POSIX locales use underscores; sugun flags it as `error`.
- Sorting order depends on locale, not on code point order; sugun flags it as `ok`.

## When not to use it

If your locale identifiers come from one trusted generator and never change by hand, a schema test in that generator is simpler.
