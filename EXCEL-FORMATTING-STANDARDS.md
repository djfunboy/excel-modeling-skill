# Excel Formatting Standards

How every workbook is formatted, so anyone can open a file and know at a glance what they can change, what is calculated, and where each number comes from. Applies to Excel and Google Sheets, whether a person or an AI agent builds the file.

Last updated 2026-12-15.

The workbook `Excel Standard - Example.xlsx` shows every rule here applied to live cells.

## 1. The core rules

These apply to every workbook, new or existing.

### Text color says where a number comes from

| Text color | Hex | Meaning | Examples |
|---|---|---|---|
| **Blue** | `#0000FF` | An input. A value someone types in and is meant to change. | Pricing, assumptions, scenario toggles, a new award amount |
| **Black** | `#000000` | A formula that uses only cells on the same sheet. | Sums, ratios, totals |
| **Green** | `#008000` | A formula that pulls from another sheet in the same workbook. | `=Inputs!B31`, a lookup against a data tab |
| **Red** | `#FF0000` | A link to a different file. Avoid these. | `=[Other.xlsx]Sheet1!A1` |

- A formula is never blue. Blue means "you can type here."
- If a formula touches another sheet at all, it is green, even if it also does math.
- Text labels are black.
- Color never carries meaning. No red for "bad" numbers, no green for "good."

### Inputs are blue text on a light gray fill

Every input cell gets a light gray fill (`#D9D9D9`) as well as blue text, so an empty input is still visible. Nothing else gets that fill.

### No assumptions typed inside a formula

Any number that could change (a rate, a price, a count, a date) goes in its own input cell, and the formula points at it. Fixed facts are fine inside a formula: the 12 in months per year, the 1 in `1 + growth rate`.

### Name the source of the data

If a workbook uses exported or pasted data, it says where the data came from: the system, the name of the report or file, a link when one exists, and the date it was pulled. For example: "Source: CRM report 'Open Invoices by Customer' (link), pulled 12/14/2026."

Raw imported data goes on its own tab, marked "do not edit." It stays black; blue is only for numbers a person is meant to change. Working sheets pull from that tab in green.

### Include a visible check

Every workbook has at least one check cell that reads OK. Where the workbook uses imported data, the check ties its totals back to the source. Otherwise it proves the math agrees with itself, for example that the parts add up to the total. If the check fails, the workbook is not ready to share.

### No merged cells, and every row is labeled

Show structure with bold text and header fills. Merged cells break sorting, filtering, copy and paste, and automated edits. Every row that holds data or a formula has a label, and the header names the unit: "Revenue ($)", "Rate (%/mo)", "Options Held (shares)".

In a list people will sort or filter, put the totals row **above the header**, not under the last row. Excel pulls a total that sits directly under the data into the sort, and its sums then add up the wrong rows.

## 2. Number formats and font

These are the defaults for every new workbook. An existing model that already has its own consistent formats and font keeps them; new sheets added to it follow that model's existing format.

| Type | Format | Looks like |
|---|---|---|
| Dollars | Accounting, no decimals: `_($* #,##0_);_($* (#,##0);_($* "-"??_);_(@_)` | `$ 1,250,000` |
| Dollars where cents matter (per-share prices, small amounts) | Accounting, two decimals: `_($* #,##0.00_);_($* (#,##0.00);_($* "-"??_);_(@_)` | `$ 1,250.00` |
| Percentages | `0.0%_);(0.0%);"-"_)` by default. Two decimals, `0.00%_);(0.00%);"-"_)`, for rates where precision matters. | `12.5%` / `(3.2%)` / `1.99%` |
| Share and unit counts, other large quantities | Accounting with no dollar sign: `_(* #,##0_);_(* (#,##0);_(* "-"??_);_(@_)` | `1,250,000` |
| Days and small counts | `0` (no decimals, no thousands separator) | `55` |
| Multiples | `0.00"x"_);(0.00"x");"-"_)` | `1.25x` / `(0.50x)` |
| Dates | `mm/dd/yyyy` | `12/14/2026` |
| Years | Text, not a number | `2026`, never `2,026` |

- **Zeros show as a dash** (`-`), not `0` or `0.00`. The formats above do this for you. Days and small counts are the one exception: they show plain numbers.
- **Negatives show in parentheses**: `(123)` and `(3.2%)`, not `-123` and `-3.2%`.
- **Font is Calibri 10 pt** throughout. Bold for section headers and totals. *Italic* for short explainer notes.
- A header row may carry a light fill (light blue, `#E8F0FE`). A **yellow background** (`#FFFF00`) marks a cell that needs attention; use it sparingly and clear it when resolved.

## 3. Tab colors

Tab colors are optional. Use them when they help a reader see what goes together.

- Sheets about the same thing share a color. A sheet about something else gets a different color.
- Gray works well for raw imported data.
- Do not use red or yellow on tabs. Red reads as an error and yellow means "needs attention."

## 4. When you edit a workbook

- **Match the format of the block.** A new row copies the number format of the rows around it.
- **Insert, do not overwrite.** Treat any non-empty cell as in use until you have checked what references it.
- **Re-point before you delete.** Find every formula that references a row or column and point it at the replacement first.
- **Check the totals after structural edits.** Confirm each SUM, MIN, MAX and AVERAGE still covers the range you intend.
- **No orphans or duplicates.** No unlabeled rows, and no two rows that compute the same value.
- **Keep inputs together** in one place, and freeze the label rows and columns on any sheet long or wide enough to scroll.
- **Name the sheet when you cite a cell** in notes and documentation: `Inputs!B31`, not `B31`.

## 5. When an agent builds or tests a model

These apply to people too, but agents skip them most often.

### Build it so it can be checked

- **Calculate in the workbook.** Use formulas, not numbers worked out in code and pasted in. A pasted result cannot be checked or changed.
- **One formula per row.** In a row that runs across periods, every column uses the same formula. Check the first column, the last and one in the middle.
- **Recalculate and read it back in Excel or Google Sheets before you hand it over.** Files saved by code libraries hold formulas without results until a spreadsheet app opens them. The finished workbook has zero error cells (`#REF!`, `#DIV/0!`, `#VALUE!`, `#NAME?`, `#N/A`).
- **Do not rewrite a workbook that has charts or images with a code library.** Libraries like openpyxl drop charts, images and some formatting when they save. Make those edits in Excel.
- **Before you call a value hardcoded or missing, read the whole sheet to its last row.** Then confirm the formula actually points at the input. An input that exists but feeds nothing is a bug.
- **Re-read the cells after any reported change,** your own included. "Fixed across the whole row" gets checked at both ends.

### Get the signs right

- **Pick one sign convention and use it everywhere.** Costs are either negatives that get added, or positives that get subtracted. The label says which.
- **Know which values can go negative.** A cash balance or a net position can. A fee, a count, an amount owed or a funding need cannot, so floor those with `MAX(0, ...)`. Do not floor a value that really can go negative, like cash on hand.
- **Use `ABS()` only when you mean the size of a number.** Never use it to make a wrong sign look right. If a result comes out negative and should not, find out why.
- **Guard every division.** `IF(denominator=0, 0, ...)`, so a zero input shows a dash, not `#DIV/0!`.

### Test with realistic inputs

- **Write down a realistic range for each key input,** as a note next to the input, not a limit on it. Test the low end, the default and the high end.
- **Keep test scenarios possible.** Inputs that share a whole move together. If costs are shares of revenue, the costs plus profit still add to 100%; never set every cost to its high end at once.
- **Make inputs that default to the same value differ.** Two cost shares both at 30% hide a formula that points at the wrong row. Run at least one test where they differ, and check that each row's formula uses the row its label names.
- **Test zero and blank.** Turn every optional input off. The model should fall back to the base case, not break or show a gain that is not there.
- **Check that money adds up.** When a model moves money between buckets, the buckets still sum to the same total after the move.
- **Put the inputs back.** After testing, restore every input to its value before the test. Never hand back a workbook left on a test scenario.

### Log what changed

In a model that keeps changing, keep a Decisions tab: the date, what changed, why, which cells, and how it was checked.

## 6. Before you share a workbook

| Check | Pass when |
|---|---|
| Inputs | Every input is blue on light gray, and nothing blue is a formula |
| Cross-sheet formulas | Every formula that references another sheet is green |
| Formulas | No assumptions typed inside a formula |
| Source | Exported data names its source and the date it was pulled |
| Check cell | Reads OK |
| Errors | No error cells anywhere, after recalculating in a spreadsheet app |
| Tested | Low, high, zero and blank cases run with realistic inputs, and every input restored |
| Formats | Zeros are dashes, negatives are in parentheses, headers name their units |
| Structure | No merged cells, no unlabeled rows, totals above any list that gets sorted or filtered |
