# gesut

This repository holds gesut, a dependency-free Python helper that makes eol mixed on CSV files predictable.

gesut: compact csv utility for eol mixed (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about eol mixed
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/gesut/releases) and [wiki](https://github.com/fehoz/gesut/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: numeric-looking IDs lose leading zeros when opened in spreadsheets, and header names often differ only in case, spaces or punctuation.

## Usage

```sh
python -m gesut input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Mixed line endings appear when files are concatenated.
- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.

## Install

```sh
pip install git+https://github.com/fehoz/gesut
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N rows |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Numeric-looking IDs lose leading zeros when opened in spreadsheets. Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
gesut: row 1: fix - numeric-looking IDs lose leading zeros when opened in spread
gesut: row 2: ok - header names often differ only in case, spaces or punctuatio
gesut: row 3: fix - mixed line endings appear when files are concatenated
gesut: row 4: warn - Excel adds a BOM and may use semicolons in some locales
gesut: row 5: fix - empty trailing columns change the field count per row
gesut: row 6: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
gesut: row 7: warn - numeric-looking IDs lose leading zeros when opened in spread
gesut: row 8: ok - header names often differ only in case, spaces or punctuatio
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
