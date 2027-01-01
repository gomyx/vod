# vod

I wrote vod after the third time catchall scorecard in email addresses and headers broke a release; it is one Python file.

vod - catchall scorecard for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/vod/releases) and [wiki](https://github.com/gomyx/vod/wiki)

## Motivation

It is easy to assume this is solved. It is not: the local part is case-sensitive by spec but almost never in practice, while a valid syntax says nothing about whether the mailbox exists.

## Running it

```sh
python -m vod sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Plus addressing (user+tag) is supported by many providers but not all.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/gomyx/vod
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. Header lines must be folded under 998 characters.

## Sample output

```
vod [repair] address #1: the local part is case-sensitive by spec but almost never in
vod [repair] address #2: a valid syntax says nothing about whether the mailbox exists
vod [pass] address #3: internationalized addresses need SMTPUTF8 support end to end
vod [pass] address #4: plus addressing (user+tag) is supported by many providers bu
vod [note] address #5: display names with commas must be quoted
vod [pass] address #6: header lines must be folded under 998 characters
vod [pass] address #7: the local part is case-sensitive by spec but almost never in
vod [pass] address #8: a valid syntax says nothing about whether the mailbox exists
vod [note] address #9: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vod only handles catchall scorecard for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
