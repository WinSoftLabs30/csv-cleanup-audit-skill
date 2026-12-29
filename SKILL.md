---
name: CSV & Excel Cleanup Audit (Manual Edition)
description: 'Audit and clean a messy CSV or TSV by hand: 0-100 score, a fix per finding, change-log report. For Excel-exported files with duplicates, mixed dates/numbers, whitespace, placeholders, bad emails/phones, ragged rows.'
---

# CSV & Excel Cleanup Audit — Manual Edition

By-hand method matching the paid **CSV & Excel Cleanup Audit** by WinSoftLabs: every check, rule,
rubric and report template. No CLI, no deps.

## 1. Before you touch the file

- **CSV/TSV text only.** Never claim to read `.xlsx`/`.xls`; ask for Excel: File → Save As → CSV UTF-8.
- **Never edit the input.** Work on a copy; write a new cleaned file the user names.
- **Ask (or infer):** `required` columns (no blanks/placeholders) and the `key` column (record id).
- **Parse RFC 4180:** quoted fields with delimiters, `""` = `"`, embedded newlines; CRLF/LF/CR;
  strip BOM; skip blank lines; values stay strings; keep row order.
- **Delimiter** if unstated: comma, semicolon or tab, most consistent width over ~20 records
  (ties: more fields, then comma), quote-aware; one column → comma.
- **Row numbers** are 1-based data rows (header excluded), kept original after drops.
- **Ragged rows:** cell count differs from header → `ragged-row`, never touched, no cell rules,
  copied unchanged. If columns look shifted, stop and ask.

## 2. The 16 checks

Fields: `rule`, `severity`, `column`, `row`, `message`, `fix`; column-wide findings have no row.
H/M/L = high/medium/low.

| Rule (sev) | Trigger → clean action |
| --- | --- |
| `duplicate-header` (H) | Header repeated (case-insensitive, trimmed) → later copies become `name_2`, `name_3`… skipping taken names; empty header → `column_<n>`. |
| `ragged-row` (H) | Cell count differs from header → never auto-fixed; report row. |
| `blank-required` (H) | Required cell blank or placeholder → leave blank, report row; never fill. |
| `key-duplicate` (H) | With `key`: non-blank key already seen (after cleanup) → keep first row, drop later rows, report each with its duplicated row; skip rows already dropped as `duplicate-row`. |
| `duplicate-row` (M) | Same as an earlier row after cell cleanup (each copy past the first) → drop, report each. |
| `ambiguous-date` (M) | Slash `A/B/YYYY`, both parts ≤ 12 and different → never converted; ask DD/MM vs MM/DD. |
| `date-not-iso` (M) | Unambiguous non-ISO date (section 3) → `YYYY-MM-DD`. |
| `ambiguous-number` (M) | Semicolon file with comma decimal → never converted; ask decimal vs thousands. |
| `invalid-email` (M) | Email column value fails the pattern → unchanged; report row. |
| `mixed-numeric` (M) | Over 80% of non-blank values numeric, another isn't → format numeric cells; flag column. |
| `blank-heavy` (M) | Over 50% of a column's data cells blank after placeholders → notice only. |
| `whitespace` (L) | Stray/doubled spaces, inner tabs, NBSP, zero-width chars → trim, collapse spaces/tabs, NBSP → space, strip U+200B–U+200D and U+FEFF. |
| `placeholder-token` (L) | Non-required cell is `N/A`, `n/a`, `NA`, `null`, `NULL`, `none`, `-` or `--` (trimmed) → blank; a required cell is `blank-required` instead. |
| `case-variant` (L) | Values differing only by case → one finding per column; normalise each group to its most frequent spelling, ties to first seen. |
| `number-formatting` (L) | Numeric column value with currency symbols, thousands separators, inner spaces, leading `+` or `(123.45)` → plain number (`(123.45)` → `-123.45`), keep fractional digits. |
| `invalid-phone` (L) | Phone column value not 7–15 digits after stripping spaces, dashes, dots, brackets, `+` → unchanged; report row. |

**Column detection.** Email: header matches `email`, `mail`, `e-mail` or `email_address` (whole word `mail`, so Mailing Address and Gmail do not match), **or** over half of non-blank values look
like emails (`local@domain.tld`, no spaces, no `..`); then all non-blank values are checked.
Phone: header has `phone`, `mobile`, `cell` or the word `tel` (not Hotel). Numeric:
**strictly more than** 80% of non-blank values numeric after stripping. Pattern-only; nothing
goes online.

## 3. Date normalisation

After whitespace cleanup, try in order; anything else (datetimes, two-digit years, text) stays.
`YYYY-MM-DD` is already ISO: unchanged, not a finding.

| Input shape | Result | Notes |
| --- | --- | --- |
| `YYYY-M-D`, `YYYY/M/D` | `YYYY-MM-DD` | Zero-pad month and day. |
| `M/D/YYYY`, `D/M/YYYY` | `YYYY-MM-DD` | Only if one part > 12, or both equal (`05/05/2026` → `2026-05-05`). Both ≤ 12 and different → `ambiguous-date`, unchanged. |
| `Mon D, YYYY`, `Month D, YYYY` (comma optional) | `YYYY-MM-DD` | English months (`Jan`…`Dec`, `Sept`). |
| `D Mon YYYY`, `D Month YYYY` | `YYYY-MM-DD` | Same month names. |

Validate the calendar (month 1–12, day valid, leap years); impossible dates (`02/30/2026`,
`2026-2-29`) are not dates: leave as text, unflagged.

## 4. Number normalisation

Only in numeric columns. Output: optional `-`, digits, optional `.` and digits — no currency,
separators or spaces.

1. Accounting negative `(123.45)` → `-123.45`; currency inside or outside is stripped first.
2. Remove currency symbols, spaces, thousands separators and a leading `+`. In comma files a comma
   is a thousands separator.
3. In semicolon files a comma followed by 1–2 digits (`12,50`, `1.234,56`) is **not**
   converted: flag `ambiguous-number`, leave raw.
4. Keep digits as written; never round, pad or calculate. `.5` is valid.
5. Anything else (letters, `%`, `12abc`) is not a number: flag `mixed-numeric`, leave it.

## 5. Order of cleaning

1. Trim headers, name empty ones, rename duplicate headers.
2. Per non-ragged row: whitespace → placeholder / blank-required on required columns →
   placeholder-to-blank elsewhere → dates → numbers in numeric columns → case normalisation
   (winner = most frequent non-blank value, ties to first seen). Log each changed kept cell as
   `row`, `column`, `before`, `after`.
3. Drop rows identical to an earlier cleaned row (`duplicate-row`), then rows whose non-blank key
   already appeared (`key-duplicate`, with a key column). List drops in `removed` (row, reason,
   duplicate of row N); dropped rows are not in the change log.
4. Re-run all checks on the cleaned table for the **after** score; report both. Cleaning is
   idempotent: a second run on its output changes nothing.

## 6. Scoring rubric

Start at 100; subtract per finding up to each rule's cap; floor 0.

| Rule | Each | Cap | | Rule | Each | Cap |
| --- | ---: | ---: | --- | --- | ---: | ---: |
| `duplicate-row` | 2 | 15 | | `invalid-email` | 5 | 15 |
| `blank-required` | 5 | 25 | | `invalid-phone` | 3 | 9 |
| `placeholder-token` | 1 | 8 | | `mixed-numeric` | 3 | 6 |
| `ragged-row` | 5 | 10 | | `duplicate-header` | 8 | 8 |
| `case-variant` | 4 | 8 | | `blank-heavy` | 5 | 10 |
| `date-not-iso` | 2 | 8 | | `number-formatting` | 1 | 8 |
| `ambiguous-date` | 2 | 8 | | | | |

`whitespace`, `key-duplicate` and `ambiguous-number` count in totals but cost **no points**.
Bands: **Clean** 90+, **Light cleanup** 75+, **Messy** 50+, **Needs work** under 50. A cleaned
file can still score below 100; report that after score.

## 7. Report template

```markdown
# CSV Cleanup Audit — <file name>

**Verdict: <Band> — <score>/100.** <N> row(s) in, <C> column(s), <X> cell(s) changed, <R> row(s) removed by clean.

## Issues

| Severity | Rule | Column | Rows | What | Fix |
| --- | --- | --- | --- | --- | --- |
| high | `blank-required` | `Email` | 9, 13 | Blank or "N/A" in required column. | Fill in by hand. |

(Up to 10 rows per group + "(+N more)"; column-wide rows show "—".)

## Before / after

| | Before | After cleaning |
| --- | --- | --- |
| Score | 31/100 (Needs work) | 67/100 (Messy) |
| Rows | 15 | 13 |

## Change sample (first 25 of <X>)

| Row | Column | Before | After |
| ---: | --- | --- | --- |
| 1 | `Order Date` | `2026-1-5` | `2026-01-05` |

## Flagged rows

For 30 rows list them with their rules, e.g. `- Row 9: blank-required (Customer Name)`.

## What was not checked

No fuzzy matching, no external validation, no .xlsx reading, no value invention.

The input file was not modified.
```

## 8. Hard rules

- **Never modify the input file**; write only new cleaned and report files the user names.
- **Never invent values**: do not fill blanks, pick DD/MM vs MM/DD, or guess a decimal separator.
- **Never touch ragged rows**, never silently drop rows (list each with its reason and duplicated
  row), never claim a file is clean beyond the score, and never claim `.xlsx`, fuzzy matching,
  address or online checks, or formulas. End every report with "The input file was not modified."

## 9. Honest limits

- CSV/TSV only; export `.xlsx` first. No fuzzy matching or address checks. Email/phone checks are
  pattern-only, header detection is heuristic (IDs in a phone column get flagged), numbers keep
  written fractional digits, only semicolon-file comma decimals are flagged, and only the listed
  date formats convert (no two-digit years, datetimes or time zones).
- Manual work depends on the agent following this checklist and can slip on quoting, newlines,
  BOMs or encoding; large files are slow.

## Paid edition

The paid **CSV & Excel Cleanup Audit** edition by WinSoftLabs packages this method as a
deterministic, zero-dependency Node 22.6+ CLI: `audit` scores the file read-only, `clean` writes
a new file plus this report. It adds an RFC 4180 parser/writer with delimiter sniffing, JSON
output, a `--min-score` CI exit code, refusal to overwrite the input or an existing output
without `--force`, the same rules and scoring, 131 tests with strict TypeScript, and shipped
examples with generated reports. Same rubric, same report shape — upgrade for repeatable machine
output and a safe writer.
