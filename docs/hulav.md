# hulav: statistics CLI for text strings

hulav is a small Python statistics CLI for text strings: it reads each string, reports what it finds, and exits with a clear status code.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a similarity ratio needs a stated denominator to be comparable, and the longest common subsequence is quadratic in time without pruning.

## Usage

```sh
python -m hulav sample.txt
python -m hulav --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--json", "sample.txt"])
raise SystemExit(code)
```

## Example report

```
hulav: sample.txt:244: ok - a similarity ratio needs a stated denominator to be co
hulav: sample.txt:87: fix - the longest common subsequence is quadr
hulav: sample.txt:234: ok - case folding is not the same as lowercasing for some
hulav: sample.txt:254: warn - Unicode normalization (NFC vs NFD) changes b
hulav: sample.txt:126: warn - whitespace includes more than space and tab in Unic
hulav: sample.txt:157: warn - grapheme clusters, not code points, are what users
hulav: 6 strings checked, 6 need attention
```

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Install

```sh
pip install "git+https://github.com/gomyx/duhoj#subdirectory=hulav"
```

No runtime dependencies. Needs Python 3.10 or newer.

## Options

| Option | Effect |
|---|---|
| `--json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--exclude GLOB` | skip paths matching GLOB |
| `--jobs N` | check N files in parallel |

## Configuration

```toml
[hulav]
jobs = 248
baseline_enabled = false
sort = true
```

Every key mirrors a command-line option; options on the command line win.

## Exit codes

- 0: every string passed
- 1: at least one finding was reported
- 3: the input could not be read

## Limitations

Very old dialects are read but flagged rather than silently accepted.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input print the same report.

**Can it run in CI?**
Yes. The exit code is the contract, and `--json` gives one machine-readable finding per line.

**Does it need network access?**
No. It reads local files or standard input and never opens a connection.

**How do I silence one finding?**
Add it to a baseline file and pass `--baseline`; the rest of the report is unchanged.


## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Line and column numbers are 1-based, like most editors.

## Notes

Grapheme clusters, not code points, are what users see as characters, so hulav treats that case explicitly. Whitespace includes more than space and tab in Unicode; the report says which rule fired.

## Changelog

- 0.1.0: added `--json` output.
- 0.1.0: initial version.

## Testing

Each edge case above has a fixture under `tests/` and a stored expected report; the suite compares them byte for byte. Run them with `python -m pytest`.

## Output format

Each finding is one line: the tool name, `path:line`, a status (fix, ok, warn, error) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Common mistakes

- Whitespace includes more than space and tab in Unicode; hulav flags it as `warn`.
- Grapheme clusters, not code points, are what users see as characters; hulav flags it as `fix`.

## When not to use it

If you need to rewrite text strings in bulk, use a full parser library; hulav only reports and makes small, safe fixes.
