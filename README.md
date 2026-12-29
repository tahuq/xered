# xered

Use xered when you want invoice lint on monetary amounts to fail loudly in CI instead of quietly in production.

Invoice lint checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/xered/releases) and [wiki](https://github.com/tahuq/xered/wiki)

## The problem

What goes wrong in practice: currencies have different minor units: JPY has none, KWD has three; and separately, floating-point arithmetic cannot represent most decimal cents exactly.

## Quick start

```sh
python -m xered sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- Rounding rules (half-even vs half-up) change totals.
- ISO 4217 codes change when currencies are redenominated.
- A symbol like $ is shared by many currencies.

## Setup

```sh
pip install git+https://github.com/tahuq/xered
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N amounts |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Currencies have different minor units: JPY has none, KWD has three. Floating-point arithmetic cannot represent most decimal cents exactly. Splitting an amount three ways must place the leftover cent somewhere. Rounding rules (half-even vs half-up) change totals. ISO 4217 codes change when currencies are redenominated. A symbol like $ is shared by many currencies.

## Example run

```
[FIXABLE] xered amount=1 currencies have different minor units: JPY has none, KWD has
[FIXABLE] xered amount=2 floating-point arithmetic cannot represent most decimal cent
[WARN] xered amount=3 splitting an amount three ways must place the leftover cent 
[OK] xered amount=4 rounding rules (half-even vs half-up) change totals
[OK] xered amount=5 ISO 4217 codes change when currencies are redenominated
[WARN] xered amount=6 a symbol like $ is shared by many currencies
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xered only handles invoice lint for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
