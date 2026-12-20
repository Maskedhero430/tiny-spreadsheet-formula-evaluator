# Tiny Spreadsheet Formula Evaluator

A safe, dependency-free spreadsheet formula evaluator for Node.js. It parses
and computes common Excel-style formulas **without `eval`** — formulas are
tokenised, parsed into an AST, and evaluated by a small interpreter, so
untrusted formula text cannot execute arbitrary code.

## Usage

Input is tab-separated lines, one cell per line: `CELL<TAB>value`.
Values may be numbers, text, `TRUE`/`FALSE`, or formulas starting with `=`.
Prefix text that looks like a number with `'` to keep it as text.

```bash
printf 'A1\t10\nA2\t20\nA3\t=SUM(A1:A2)\n' | node scripts/evaluate.mjs
# A3	30
```

Output is one line per formula cell: `CELL<TAB>computed value`
(strings are JSON-quoted, booleans print as `TRUE`/`FALSE`).

## Supported

- Operators: `+ - * / ^ %`, comparisons `= <> < <= > >=`, concatenation `&`,
  parentheses, unary minus, percent literals.
- Cell refs `A1`–`Z999` (optional `$`), ranges `A1:B9`.
- Functions: SUM, AVERAGE, MIN, MAX, COUNT, IF, VLOOKUP (exact and
  approximate), INDEX, MATCH, CONCAT, LEFT, RIGHT, LEN, DATE, YEAR, MONTH, DAY.
- Excel-style error codes: `#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#N/A`,
  `#NUM!`, and `#CIRC!` for circular references.
- Excel-like type coercion (numeric text, booleans), case-insensitive text
  comparison, circular-reference detection.

## Limits

Single sheet, columns A–Z, no array formulas, no external links. Dates use
the Excel 1900 serial system.

Also packaged as an agent skill — see `SKILL.md`.

## License

MIT — see `LICENSE`.

## Use it with your AI agent

This evaluator is also packaged as a ready-to-install agent skill on Agensi:
[Excel Formula Evaluator on Agensi](https://www.agensi.io/skills/tiny-spreadsheet-formula-evaluator)
— check what a spreadsheet formula returns without opening Excel, calculated
exactly instead of guessed by your AI agent.

More skills by the same creator: https://www.agensi.io/creators/peter-chen
