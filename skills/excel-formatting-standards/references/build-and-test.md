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
- **Name the sheet when you cite a cell** in notes and documentation:
  `Inputs!B31`, not `B31`.
- **Rebuilding a workbook from code keeps the person's inputs.** Read what they
  typed from the old file and carry it into the new one. Never write over a file
  someone has open.

## Get the signs right

- **Pick one sign convention and use it everywhere.** Costs are either
  negatives that get added, or positives that get subtracted. The label says
  which.
- **Know which values can go negative.** A cash balance or a net position can.
  A fee, a count, an amount owed or a funding need cannot, so floor those with
  `MAX(0, ...)`. Do not floor a value that really can go negative, like cash on
  hand.
- **Use `ABS()` only when you mean the size of a number.** Never use it to make
  a wrong sign look right. If a result comes out negative and should not, find
  out why.
- **Guard every division.** `IF(denominator=0, 0, ...)`, so a zero input shows
  a dash, not `#DIV/0!`.

## Test with realistic inputs

- **Write down a realistic range for each key input,** as a note next to the
  input, not a limit on it. Test the low end, the default and the high end.
- **Predict before you change an input.** Say which output should move, and one
  that should stay the same. A model wired to the wrong input fails this.
- **Keep test scenarios possible.** Inputs that share a whole move together. If
  costs are shares of revenue, the costs plus profit still add to 100%; never
  set every cost to its high end at once.
- **Make inputs that default to the same value differ.** Two cost shares both at
  30% hide a formula that points at the wrong row. Run at least one test where
  they differ, and check that each row's formula uses the row its label names.
- **Test zero and blank.** Turn every optional input off. The model should fall
  back to the base case, not break or show a gain that is not there.
- **Sort and filter every list.** Totals and checks must read the same before
  and after.
- **Check that money adds up.** When a model moves money between buckets, the
  buckets still sum to the same total after the move.
- **Put the inputs back.** After testing, restore every input to its value
  before the test. Never hand back a workbook left on a test scenario.

## Log what changed

Every change gets a dated entry on the Decisions Made tab: what changed, why,
which cells, and how it was checked.
