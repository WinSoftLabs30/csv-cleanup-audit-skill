# CSV & Excel Cleanup Audit — Manual Edition

[![skills.sh](https://skills.sh/b/WinSoftLabs30/csv-cleanup-audit-skill)](https://skills.sh/WinSoftLabs30/csv-cleanup-audit-skill)


A by-hand method to audit and clean a messy CSV or TSV export (Excel: **Save As → CSV**), score
it 0–100, and write a change-log report. One `SKILL.md`, no scripts; same rules and scoring as
the paid CLI.

## Why

Excel exports are rarely import-ready: mixed dates and number formats, `N/A` and `null` among
real values, invisible NBSPs, `Paid`/`paid`/`PAID`, `03/04/2026` that could be March or April,
wrapped cells shifting a row. This checklist applies safe fixes, flags ambiguous values and logs
every edit.

## What it does

- All 16 checks with exact triggers and fixes: `duplicate-header`, `ragged-row`,
  `blank-required`, `key-duplicate`, `duplicate-row`, `ambiguous-date`, `date-not-iso`,
  `ambiguous-number`, `invalid-email`, `mixed-numeric`, `blank-heavy`, `whitespace`,
  `placeholder-token`, `case-variant`, `number-formatting`, `invalid-phone`.
- Exact date and number rules (supported dates → `YYYY-MM-DD`; currency, separators and spaces
  stripped; `(123.45)` → `-123.45`; numeric column only when over 80% of non-blank values parse;
  ambiguous dates and European comma decimals flagged, never converted), the scoring rubric with
  caps and bands, and both input and cleaned scores.
- A Markdown report template (verdict, issue table, before/after, change sample, flagged rows,
  "What was not checked", "The input file was not modified.") and hard rules: never edit input,
  invent values, pick a date or decimal convention, silently drop a row, or hide issues.

## Scoring at a glance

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

`whitespace`, `key-duplicate` and `ambiguous-number` are reported in totals but cost no points.
Bands: **Clean** 90+, **Light cleanup** 75+, **Messy** 50+, **Needs work** under 50.

## Install

```
npx skills add WinSoftLabs30/csv-cleanup-audit-skill
```

Copy `SKILL.md` into your agent's skills directory:

- OpenCode: `.opencode/skills/csv-cleanup-audit-manual/SKILL.md` (project) or
  `~/.config/opencode/skills/csv-cleanup-audit-manual/SKILL.md` (global)
- Claude Code: `.claude/skills/csv-cleanup-audit-manual/SKILL.md` (project) or
  `~/.claude/skills/csv-cleanup-audit-manual/SKILL.md` (global)

Any agent that reads `SKILL.md` can follow it.

## Use

Point the agent at your file and say:

- "Audit this CSV export and give me the score, issue table and report."
- "Clean it into `orders.clean.csv`: require `Order ID`, `Customer Name` and `Email`, keep
  `Order ID` unique, write the report."

The agent works on a copy and tells you what still needs a human (ambiguous dates or decimals,
blanks, bad emails or phones, ragged rows, odd tokens).

## Manual vs paid

| | Manual (free) | Paid Edition by WinSoftLabs |
| --- | --- | --- |
| All 16 rules, normalisation, scoring | Yes | Yes |
| Report template | Yes | Yes, generated |
| Runs | By hand in the agent session | Deterministic CLI (`audit`, `clean`) |
| Parsing | RFC 4180 followed by hand | RFC 4180 parser/writer, delimiter sniff (comma, semicolon, tab), BOM, CRLF/LF/CR |
| Safety | Agent instructed not to touch input | Refuses `--out` = input; existing outputs need `--force` |
| Outputs | Markdown report | Markdown report, JSON report, cleaned CSV/TSV |
| CI gate | None | `--min-score 90` exit code |
| Tests | None | 131 tests + strict TypeScript check |

Same rules and report shape. Start free; upgrade for repeatable machine output and a safe writer.

Paid edition on Agensi: [CSV & Excel Cleanup Audit](https://www.agensi.io/r/WINSOFTLABS30?to=/skills/messy-csv-excel-cleanup-clean-copy-change-log).

## Honest limits

- CSV and TSV text only; `.xlsx` workbooks must be exported to CSV first.
- No fuzzy name or address matching; no external validation (emails/phones are pattern-only).
- No value invention: blanks, ambiguous dates, European decimals, ragged rows and odd tokens
  are flagged and left for you. Header-based email/phone detection is heuristic.
- Quality depends on the agent following the checklist; manual edits can slip on quoting or encoding.

## License

MIT-0 (MIT No Attribution) — Copyright 2026 WinSoftLabs. Use, copy, modify and redistribute
freely; attribution is not required.
