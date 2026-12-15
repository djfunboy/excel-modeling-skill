---
name: excel-formatting-standards
license: MIT
description: "USE THIS whenever you create, edit, restyle, review or test an Excel or Google Sheets workbook: a financial model, forecast, calculator, budget, cap table, planner, tracker or any .xlsx/.xlsm file, including one written from code (openpyxl, xlsxwriter, pandas, SheetJS, Apps Script). Applies the established investment-banking and ICAEW/FAST modeling conventions so anyone can tell at a glance what they can change, what is calculated and where each number came from: blue inputs on light gray, black same-sheet formulas, green cross-sheet formulas, accounting number formats, a named source for imported data, a visible check cell, no merged cells. Also the build-and-test routine agents skip: recalculate and read back, zero error cells, sign checks, realistic low/high/zero/blank test inputs, restore the inputs afterwards. Read it before writing the first cell."
---

# excel-formatting-standards: workbooks anyone can read at a glance

## The one thing to get right

**Anyone who opens the workbook can tell three things without asking: what they
can change, what is calculated, and where every number came from.** Color says
the first two. A source line and a check cell say the third.

None of this is invented here. The color code is the one investment banks
use, and the structure rules come from the ICAEW Financial Modelling Code and
the FAST Standard. The table at the end of the standard says which rule comes
from where. Follow the convention exactly; a model that matches it can be read
by anyone trained in finance.

## The standard

### Text color says where a number comes from

| Text color | Hex | Meaning | Examples |
|---|---|---|---|
| **Blue** | `#0000FF` | An input. A value someone types in and is meant to change. | Pricing, assumptions, scenario toggles |
| **Black** | `#000000` | A formula that uses only cells on the same sheet. | Sums, ratios, totals |
| **Green** | `#008000` | A formula that pulls from another sheet in the same workbook. | `=Inputs!B31`, a lookup against a data tab |
| **Red** | `#FF0000` | A link to a different file. Avoid these. | `=[Other.xlsx]Sheet1!A1` |

- A formula is never blue. Blue means "you can type here."
- If a formula touches another sheet at all, it is green, even if it also does math.
- Text labels are black.
- Color never carries meaning. No red for "bad" numbers, no green for "good."

### Inputs are blue text on a light gray fill

Every input cell gets a light gray fill (`#D9D9D9`) as well as blue text, so an
empty input is still visible. Nothing else gets that fill.

Every input has a display name next to it, in plain words with its unit:
"Revenue growth (%/mo)", never a code or a bare cell address.

### No assumptions typed inside a formula

Any number that could change (a rate, a price, a count, a date) goes in its own
input cell, and the formula points at it. Fixed facts are fine inside a formula:
the 12 in months per year, the 1 in `1 + growth rate`.

### Name the source of the data

If a workbook uses exported or pasted data, it says where the data came from:
the system, the name of the report or file, a link when one exists, and the date
it was pulled. For example: "Source: CRM report 'Open Invoices by Customer'
(link), pulled 12/14/2026."

Raw imported data goes on its own tab, marked "do not edit." It stays black;
blue is only for numbers a person is meant to change. Working sheets pull from
that tab in green.

### Include a visible check

Every workbook has at least one check cell that reads OK. Where the workbook
uses imported data, the check ties its totals back to the source. Otherwise it
proves the math agrees with itself, for example that the parts add up to the
total. If the check fails, the workbook is not ready to share.

### No merged cells, and every row is labeled

Show structure with bold text and header fills. Merged cells break sorting,
filtering, copy and paste, and automated edits. Every row that holds data or a
formula has a label, and the header names the unit: "Revenue ($)",
"Rate (%/mo)", "Units Held (shares)".

In a list people will sort or filter, put the totals row **above the header**,
not under the last row. Excel pulls a total that sits directly under the data
into the sort, and its sums then add up the wrong rows.

### Accounting number formats

Zeros show as a dash, negatives in parentheses, dollars without decimals unless
cents matter, and every header names its unit. Calibri 10 throughout. The exact
format codes, font, fills and tab colors are in `references/formats.md`.

### Every model has a Context tab and a Decisions Made tab

The first tab is **Context**: plain typed text, like a README for the workbook.
It gives the next reader, person or agent, what they need before they touch a
cell.

| Section | What it says |
|---|---|
| What it is | What the model answers, and who uses it |
| How to use it | Which tab holds the inputs, which holds the answer, which cell is the check |
| Where the data comes from | Each source, with the date it was pulled |
| How it works | The main calculation in a few lines, plus anything that looks wrong but is deliberate |
| Open questions | Anything not yet settled |

Read it before you change anything.

**Decisions Made** is a separate tab that logs every decision about the model,
newest first: the date, what changed, why, which cells, and how it was checked. Log every decision,
especially in a complex model. Reading it is optional; open it when you need the history behind a specific choice, not on
every review.

## Where these rules come from

| Rule | Established by |
|---|---|
| Blue inputs, black formulas, green links to other sheets, red links to other files | Investment-banking convention: [Wall Street Prep](https://www.wallstreetprep.com/knowledge/financial-modeling-best-practices-and-conventions/), [Financial Edge](https://www.fe.training/free-resources/financial-modeling/financial-model-formatting-numbers/) |
| Inputs get a fill as well as blue text | [ICAEW Financial Modelling Code](https://www.icaew.com/-/media/corporate/files/technical/technology/excel-community/financial-modelling-code.ashx): "not just a defined font colour"; Financial Edge: blue on a colored background for assumptions |
| No assumptions typed inside a formula | ICAEW Code, "Avoid hardcoding" |
| One formula per row across periods | ICAEW Code, "Use consistent formulas"; [FAST Standard](https://www.fast-standard.org/the-fast-standard/) 3.02-01, "Formulas must be consistent" |
| Units in every header | ICAEW Code, "Use clear units" |
| One clear sign convention | ICAEW Code, "Use a clear sign convention" |
| A visible check cell | ICAEW Code, "Include checks"; FAST 2.03-05, master error checks |
| No merged cells | FAST 4.02-02, "Do not merge cells" |
| Negatives in parentheses | [Financial Edge](https://www.fe.training/free-resources/financial-modeling/financial-model-formatting/); zeros as a dash is Excel's built-in Accounting format |
| A Context tab | ICAEW Code, "Include user guidance": a worksheet dedicated to being a user guide, not a separate file |
| Predict before you change an input | ICAEW Code, "Review and test your models": set expectations, change inputs, compare |
| Name the data source, totals above sortable lists, a Decisions Made tab, restore inputs after testing | Added here, from models agents broke |

## The procedure

```
READ ──► BUILD ──► RECALCULATE ──► TEST ──► CHECK ──► HAND BACK
```

| Stage | Do | Never |
|---|---|---|
| **READ** | Editing an existing workbook: read its Context tab first, then every sheet to its last row. A workbook's own rules win where they are more specific. Keep the formats a model already uses. | Claim a value is hardcoded or missing before reading the whole sheet |
| **BUILD** | Apply the core rules below. Number formats, font and tab colors are in `references/formats.md`. | Compute numbers in code and paste the results in |
| **RECALCULATE** | Open the file in Excel, LibreOffice or Google Sheets, recalculate, and read the values back | Hand back a file no spreadsheet app has opened |
| **TEST** | Run the routine in `references/build-and-test.md`: signs, realistic low/high inputs, zero and blank | Leave the workbook on a test scenario |
| **CHECK** | Run the checklist at the end of this file | Skip a row because "it is probably fine" |
| **HAND BACK** | Log each decision on the Decisions Made tab. Say which sheets and cells changed, what the check cell reads, which tests ran, and anything you could not verify, labelled UNVERIFIED | Say "done" when you could not recalculate |

`assets/example.xlsx` is a small model with every rule applied to live cells.
Open it when a rule is unclear.

## The checklist: before you hand it back

| Check | Pass when |
|---|---|
| Context | The first tab explains the model; every decision is logged on Decisions Made |
| Inputs | Every input is blue on light gray with a display name, and nothing blue is a formula |
| Cross-sheet formulas | Every formula that references another sheet is green |
| Formulas | No assumptions typed inside a formula; one formula per row across periods |
| Source | Imported data names its source and the date it was pulled |
| Check cell | Reads OK |
| Errors | No error cells anywhere, after recalculating in a spreadsheet app |
| Tested | Low, high, zero and blank cases run with realistic inputs, and every input restored |
| Formats | Zeros are dashes, negatives are in parentheses, headers name their units |
| Structure | No merged cells, no unlabeled rows, totals above any list that gets sorted or filtered |
