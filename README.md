# qijuj

The qijuj CLI checks DomainKeys signing-key names on mail messages, with stable reports that suit version control.

qijuj: a DomainKeys key-name validator for mail

## Why it exists

Some context: non-ASCII addresses only work when every hop handles SMTPUTF8. Header lines also have to wrap before reaching 998 characters.

## How to invoke

```sh
python -m qijuj sample.email
```
As a library:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```
Return codes: 0 all good, 1 problems, 2 input not readable.

## Checks performed

- Many mail hosts, but not every one, accept the user+tag form.
- An address can be well formed while no inbox sits behind it.
- The standard treats the part before @ as case-sensitive, though real systems rarely do.

## Setup

```sh
pip install git+https://github.com/gomyx/qijuj
```
One stdlib-only file for Python 3.10+.

## Command options

| Switch | Behaviour |
|---|---|
| `--format ndjson` | one JSON record per problem |
| `--silent` | mute; rely on return code |
| `--write` | save repairs to <input>.fixed |

## Limitations

Widespread variants are handled; unusual ones are labelled as unknown.

## Contributing

Reports that include one small failing address are handled ahead of others.

## Background on mail addresses and headers

Non-ASCII addresses require SMTPUTF8 along the whole route. Header lines have to wrap before reaching 998 characters. Many mail hosts, but not every one, accept the user+tag form. An address can be well formed while no inbox sits behind it. The standard treats the part before @ as case-sensitive, though real systems rarely do. A name shown beside an address needs quotation marks if it has commas.

## Example output

```
qijuj [note] address #1: internationalized addresses need SMTPUTF8 support end to end
qijuj [repair] address #2: header lines must be folded under 998 characters
qijuj [note] address #3: plus addressing (user+tag) is supported by many providers bu
qijuj [repair] address #4: a valid syntax says nothing about whether the mailbox exists
qijuj [note] address #5: the local part is case-sensitive by spec but almost never in
qijuj [note] address #6: display names with commas must be quoted
```
## How it is tested

In tests/, each check has a sample and expected report, compared exactly. Every repaired defect adds one.

## Design decisions

Results come out sorted and repeatable. Reports use stdout, errors stderr. Unclear cases are surfaced instead of guessed at.

## Release history

- main: still under development.

## Further reading

- [How to use it](./USAGE.md)
- [How it is built](./DESIGN.md)
- [Downloads](https://github.com/gomyx/qijuj/releases)
- [Project wiki](https://github.com/gomyx/qijuj/wiki)
