# Excel Formatting Standards

A short, banker-style formatting standard for Excel and Google Sheets models. Anyone who opens a workbook built this way can tell at a glance what they can change, what is calculated, and where each number came from.

A lot of the Excel work at my company is now built by AI agents, and I want all of it to look and work the same way. This is the standard we use, written so a person or an agent can follow it.

## The rules in 30 seconds

| Cell | Means |
|---|---|
| **Blue text on light gray** | An input. Type here. |
| **Black text** | A formula that uses only this sheet. |
| **Green text** | A formula that pulls from another sheet. |
| **Red text** | A link to another file. Avoid these. |

- No assumptions typed inside a formula. Rates, prices and dates get their own input cell.
- Exported data names its source: the system, the report, a link and the date pulled.
- Every workbook has a check cell that reads OK.
- No merged cells. Totals sit above any list that gets sorted or filtered.
- Zeros show as a dash, negatives in parentheses.
- Agents recalculate in a spreadsheet app, check signs, and test realistic low, high, zero and blank inputs before handing a model back.

The full standard covers number formats, tab colors, editing rules, how an agent should build and test a model, and a checklist for before you share.

## Use it with an AI agent

Copy `EXCEL-FORMATTING-STANDARDS.md` into your project and add one line to your `CLAUDE.md` or `AGENTS.md`:

```
Every workbook follows EXCEL-FORMATTING-STANDARDS.md. Read it before creating or restyling a workbook.
```

## Files

| File | What it is |
|---|---|
| [`EXCEL-FORMATTING-STANDARDS.md`](EXCEL-FORMATTING-STANDARDS.md) | The standard |
| [`Excel Standard - Example.xlsx`](Excel%20Standard%20-%20Example.xlsx) | A small model with every rule applied to live cells. The data is made up. |

## Where it comes from

The color rules are the standard investment banking convention. The rest comes from building models with agents: name the data source, always include a check, keep totals out of the sort range, and test with inputs that look like real life.

## License

[CC BY 4.0](LICENSE). Use it, change it and share it. Credit this repo.
