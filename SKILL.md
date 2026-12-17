---
name: tiny-spreadsheet
description: Evaluate spreadsheet formulas without Excel. Use when the user gives cell values and formulas (SUM, AVERAGE, IF, VLOOKUP, INDEX, MATCH, CONCAT, LEFT/RIGHT/LEN, DATE/YEAR/MONTH/DAY, arithmetic, comparisons, ranges like A1:B9) and wants the computed results, or wants to check what a formula returns before putting it in a real spreadsheet.
---

# Tiny Spreadsheet Formula Evaluator

A dependency-free Node.js evaluator for common spreadsheet formulas. It computes
formula cells from a small grid of inputs and returns Excel-style values and
error codes (`#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#N/A`, `#NUM!`, `#CIRC!`
for circular references).

## How to use

1. Write the grid as tab-separated lines: `CELL<TAB>value`, one cell per line.
   Values may be numbers, text, `TRUE`/`FALSE`, or formulas starting with `=`.
   Prefix text that looks like a number with `'` to keep it as text.
2. Pipe it to the evaluator:

   ```bash
   printf 'A1\t10\nA2\t20\nA3\t=SUM(A1:A2)\n' | node scripts/evaluate.mjs
   ```

3. Output is one line per formula cell: `CELL<TAB>computed value`
   (strings are JSON-quoted, booleans print as `TRUE`/`FALSE`).

## Supported

- Operators: `+ - * / ^ %`, comparisons `= <> < <= > >=`, concatenation `&`,
  parentheses, unary minus, percent literals.
- Cell refs `A1`–`Z999` (optional `$`), ranges `A1:B9`.
- Functions: SUM, AVERAGE, MIN, MAX, COUNT, IF, VLOOKUP (exact and approximate),
  INDEX, MATCH, CONCAT, LEFT, RIGHT, LEN, DATE, YEAR, MONTH, DAY.
- Excel-like type coercion (numeric text, booleans), case-insensitive text
  comparison, circular-reference detection.

## Limits

Single sheet, columns A–Z, no array formulas, no external links, dates use the
Excel 1900 serial system. For anything beyond this, say so rather than guessing.
