# Number formats, font and tab colors

Read at BUILD.

## Number formats

These are the defaults for every new workbook. An existing model that already
has its own consistent formats and font keeps them; new sheets added to it
follow that model's existing format.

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

- **Zeros show as a dash** (`-`), not `0` or `0.00`. The formats above do this
  for you. Days and small counts are the one exception: they show plain numbers.
- **Negatives show in parentheses**: `(123)` and `(3.2%)`, not `-123` and `-3.2%`.
- In code libraries, escape the parentheses where the library needs it
  (openpyxl: `'0.0%_);\(0.0%\);"-"_)'`), then confirm in a spreadsheet app that
  the format renders as the table shows.

## Font and fills

- **Font is Calibri 10 pt** throughout. Bold for section headers and totals.
  *Italic* for short explainer notes next to the cell they explain.
- A header row may carry a light fill (light blue, `#E8F0FE`).
- A **yellow background** (`#FFFF00`) marks a cell that needs attention. Use it
  sparingly and clear it when resolved.
- The light gray input fill (`#D9D9D9`) goes on inputs and nothing else.

## Tab colors

Tab colors are optional. Use them when they help a reader see what goes together.

- Sheets about the same thing share a color. A sheet about something else gets
  a different color.
- Gray works well for raw imported data.
- Do not use red or yellow on tabs. Red reads as an error and yellow means
  "needs attention."
