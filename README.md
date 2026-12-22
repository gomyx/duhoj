# duhoj: a toolbox of 10 small command-line checkers

duhoj is a collection of 10 small, dependency-free command-line tools for structured text: linters, validators and formatters for formats such as INI, JSON, checksums and digests, cron, environment files, file paths. Each tool lives in its own folder or doc page and can be used on its own.

## Tools

- lepis: file paths size checker (in `lepis/README.md`)
- botoj: environment files schema checker (in `docs/botoj.md`)
- fuzet: measured quantities formatter (in `fuzet/README.md`)
- hulav: text strings statistics CLI (in `docs/hulav.md`)
- gumij: INI schema checker (in `gumij/README.md`)
- jadav: file paths linter (in `docs/jadav.md`)
- pahif: JSON audit tool (in `pahif/README.md`)
- manal: checksums and digests consistency checker (in `docs/manal.md`)
- ratar: cron linter (in `ratar/README.md`)
- sugun: locale identifiers pretty-printer (in `docs/sugun.md`)

## Conventions shared by every tool

- Findings go to stdout, one per line, as `tool: path:line: status - reason`.
- Errors go to stderr.
- Exit status 0 means nothing was found, 1 means findings were reported, and a higher number means the input could not be read.
- `--json` prints one JSON object per finding.
- Nothing is rewritten unless `--fix` is passed, and then a new file is written next to the input.

## Quick start

```sh
# file paths size checker
lepis --json input  # lepis is a small Python size checker for file paths
# environment files schema checker
botoj --json input  # botoj is a small TypeScript schema checker for environment f
# measured quantities formatter
fuzet --json input  # fuzet is a small TypeScript formatter for measured quantitie
# text strings statistics CLI
hulav --json input  # hulav is a small Python statistics CLI for text strings
# INI schema checker
gumij --json input  # gumij is a small Python schema checker for INI and config fi
# file paths linter
jadav --json input  # jadav is a small Python linter for file paths
# JSON audit tool
pahif --json input  # pahif is a small TypeScript audit tool for JSON documents
# checksums and digests consistency checker
manal --json input  # manal is a small TypeScript consistency checker for checksum
# cron linter
ratar --json input  # ratar is a small TypeScript linter for cron schedules
# locale identifiers pretty-printer
sugun --json input  # sugun is a small Python pretty-printer for locale identifier
```

## Why one toolbox

Small checks are easier to trust than one large framework: each tool here reads one kind of input, reports what it finds, and stops. Keeping them together means they share one output format, one set of exit codes and one test harness, so a CI job can run several of them and read the results the same way.

## Layout

Some tools have a folder with their own README; others are documented as a single page under `docs/`. The code for each tool is one file, so it can be copied into another project without the rest of the toolbox.

## Contributing

Open an issue with the smallest input that shows the problem and the output you expected. New tools are welcome if they do one job and need no dependencies.
