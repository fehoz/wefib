# wefib

This repository holds wefib, a dependency-free Python helper that makes rename track on Git repositories predictable.

wefib: compact git utility for rename track (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about rename track
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/wefib/releases) and [wiki](https://github.com/fehoz/wefib/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: merged branches are not always deleted on the remote, and branch names can contain slashes, which look like paths.

## Usage

```sh
python -m wefib input.git
```

Or from code:

```python
from main import run

status = run(["--report", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Default branch names vary between main, master and others.
- Commit dates and author dates differ after a rebase.
- Tags can be lightweight or annotated, with different metadata.
- Shallow clones hide history that age checks depend on.

## Install

```sh
pip install git+https://github.com/fehoz/wefib
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N refs |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Merged branches are not always deleted on the remote. Branch names can contain slashes, which look like paths. Default branch names vary between main, master and others. Commit dates and author dates differ after a rebase. Tags can be lightweight or annotated, with different metadata. Shallow clones hide history that age checks depend on.

## Example report

```
wefib: ref 1: ok - merged branches are not always deleted on the remote
wefib: ref 2: ok - branch names can contain slashes, which look like paths
wefib: ref 3: fix - default branch names vary between main, master and others
wefib: ref 4: ok - commit dates and author dates differ after a rebase
wefib: ref 5: fix - tags can be lightweight or annotated, with different metadat
wefib: ref 6: warn - shallow clones hide history that age checks depend on
wefib: ref 7: warn - merged branches are not always deleted on the remote
wefib: ref 8: ok - branch names can contain slashes, which look like paths
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
