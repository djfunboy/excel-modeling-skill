# Build, edit and test a model

Read at BUILD and again at TEST. These apply to people too, but agents skip
them most often.

## Build it so it can be checked

- **Calculate in the workbook.** Use formulas, not numbers worked out in code
  and pasted in. A pasted result cannot be checked or changed.
- **One formula per row.** In a row that runs across periods, every column uses
  the same formula. Check the first column, the last and one in the middle.
- **Recalculate and read it back in Excel, LibreOffice or Google Sheets before
  you hand it over.** Files saved by code libraries hold formulas without
  results until a spreadsheet app opens them. The finished workbook has zero
  error cells (`#REF!`, `#DIV/0!`, `#VALUE!`, `#NAME?`, `#N/A`).
- **Do not rewrite a workbook that has charts or images with a code library.**
  Libraries like openpyxl drop charts, images and some formatting when they
  save. Make those edits in a spreadsheet app.
- **Keep the inputs together** in one place, and freeze the label rows and
  columns on any sheet long or wide enough to scroll.

## Edit without breaking it

- **Match the format of the block.** A new row copies the number format of the
  rows around it.
- **Insert, do not overwrite.** Treat any non-empty cell as in use until you
  have checked what references it.
- **Re-point before you delete.** Find every formula that references a row or
  column and point it at the replacement first.
- **Check the totals after structural edits.** Confirm each SUM, MIN, MAX and
  AVERAGE still covers the range you intend.
- **No orphans or duplicates.** No unlabeled rows, and no two rows that compute
  the same value.
- **Before you call a value hardcoded or missing, read the whole sheet to its
  last row.** Then confirm the formula actually points at the input. An input
  that exists but feeds nothing is a bug.
- **Re-read the cells after any reported change,** your own included. "Fixed
  across the whole row" gets checked at both ends.

## Get the signs right

- **Pick one sign convention and use it everywhere.** Costs are either
  negatives that get added, or positives that get subtracted. The label says
  which.
- **Know which values can go negative.** Floor the ones that cannot (a fee, a
  count, an amount owed) with `MAX(0, ...)`, and never use `ABS()` to make a
  wrong sign look right. A cash balance can go negative; let it.

## Test with realistic inputs

- **Test realistic low, default and high values** for the key inputs, and keep
  each scenario possible: if costs are shares of revenue, costs plus profit
  still add to 100%.
- **Predict before you change an input.** Say which output should move, and one
  that should stay the same. A model wired to the wrong input fails this.
- **Test zero and blank.** Turn every optional input off. The model should fall
  back to the base case, not break or show a gain that is not there.
- **Put the inputs back.** After testing, restore every input to its value
  before the test. Never hand back a workbook left on a test scenario.

## Log what changed

Every change gets a dated entry on the Decisions Made tab: what changed, why,
which cells, and how it was checked.
