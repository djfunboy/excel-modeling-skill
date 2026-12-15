<img src=".github/media/banner.svg" alt="excel-formatting-standards: blue is an input, green crosses sheets, every number has a source" width="100%">

# excel-formatting-standards

An agent skill that makes every workbook an agent builds readable at a glance:
what you can change, what is calculated, and where each number came from.

**[Live preview →](https://djfunboy.github.io/excel-formatting-standards-skill/examples/excel-formatting-standards.html)**
the example workbook, rendered in the browser. Click a tab to see each sheet.

Give it a model to build or a workbook to fix. It applies the banker
conventions (blue inputs, black formulas, green cross-sheet links, accounting
formats), names the source of any imported data, and adds a check cell. Then
it recalculates the file in a spreadsheet app and tests the model with
realistic inputs before it hands it back, and says "UNVERIFIED" when it could
not.

<img src=".github/media/screenshot-light.png" alt="The example workbook, rendered in the live preview" width="100%">

Works in Claude Code and any agent that reads the
[Agent Skills](https://github.com/vercel-labs/skills) layout
(`skills/<name>/SKILL.md`). Excel and Google Sheets both.

## Install

```bash
npx skills add djfunboy/excel-formatting-standards-skill
```

Or copy the folder by hand. For Claude Code:

```bash
git clone https://github.com/djfunboy/excel-formatting-standards-skill
cp -R excel-formatting-standards-skill/skills/excel-formatting-standards ~/.claude/skills/
```

Any other agent: point it at `skills/excel-formatting-standards/SKILL.md` and
tell it to follow the procedure.

## Use

It loads on its own whenever the agent creates, edits, reviews or tests a
workbook:

```
build a 12-month cash forecast in Excel
clean up this model so it follows our formatting
stress test this workbook before I send it
```

The skill runs six stages.

```
┌────────┐   ┌────────┐   ┌─────────────┐   ┌────────┐   ┌────────┐   ┌───────────┐
│  READ  │──►│ BUILD  │──►│ RECALCULATE │──►│  TEST  │──►│ CHECK  │──►│ HAND BACK │
│ every  │   │ core   │   │ open it in  │   │ signs, │   │ the    │   │ what      │
│ sheet, │   │ rules, │   │ a spread-   │   │ low,   │   │ check- │   │ changed,  │
│ to the │   │ real   │   │ sheet app,  │   │ high,  │   │ list   │   │ what was  │
│ last   │   │ formu- │   │ zero error  │   │ zero,  │   │        │   │ tested,   │
│ row    │   │ las    │   │ cells       │   │ blank  │   │        │   │ UNVERIFIED│
└────────┘   └────────┘   └─────────────┘   └────────┘   └────────┘   └───────────┘
```

| Stage | What it produces | What it refuses to do |
|---|---|---|
| **READ** | a full read of an existing workbook, starting with its Context tab | call a value hardcoded before reading to the last row |
| **BUILD** | formulas in the workbook, formatted to the standard | compute numbers in code and paste them in |
| **RECALCULATE** | the file opened in Excel, LibreOffice or Google Sheets, values read back | hand back a file no spreadsheet app has opened |
| **TEST** | low, high, zero and blank runs with realistic inputs, signs checked, inputs restored | test impossible scenarios, or leave the workbook on one |
| **CHECK** | the checklist, every row passing | skip a row because it is probably fine |
| **HAND BACK** | each decision logged on the Decisions Made tab, what changed, the check cell's value, the tests run | say "done" when it could not recalculate |

## What the output looks like

Every workbook follows one convention, so two models built by different agents
read the same way.

- **Every model opens with a Context tab,** a README for the workbook: what it
  is, how to use it, where the data comes from and how it works. The next agent
  reads it before touching a cell.
- **Every decision is logged on a Decisions Made tab.** Optional reading, there
  for when someone needs the history behind a choice.
- **Blue text on light gray is an input,** with a plain display name next to
  it. Nothing else is blue, and nothing blue is a formula.
- **Black is a formula on the same sheet. Green pulls from another sheet.**
  Red is a link to another file, and those are avoided.
- **Color never means good or bad.** No red for a loss, no green for a gain.
- **Imported data names its source:** the system, the report, a link and the
  date pulled. It sits on its own tab marked "do not edit."
- **Every workbook has a check cell that reads OK.**
- **Zeros are dashes, negatives are in parentheses,** every header names its
  unit, and nothing is merged.

<p>
  <img src=".github/media/screenshot-dark.png" alt="The live preview in dark mode" width="66%">
  <img src=".github/media/screenshot-phone.png" alt="The live preview at phone width" width="24%">
</p>

The workbook itself is
[`skills/excel-formatting-standards/assets/example.xlsx`](skills/excel-formatting-standards/assets/example.xlsx):
a small forecast with every rule applied to live cells. The data is made up.

## Layout

```
skills/excel-formatting-standards/
├── SKILL.md                    the procedure, the core rules and the checklist
├── references/
│   ├── formats.md              number formats, font, fills, tab colors
│   └── build-and-test.md       building, editing, signs, and the realistic-input test routine
└── assets/
    └── example.xlsx            every rule applied to a small working model
```

## Why the rules are so specific

"Make it look professional" is not an instruction an agent can follow. "Every
formula that references another sheet is green" is. Each rule here can fail a
specific check.

The testing rules each come from a model that broke. A total row sat directly
under a list, so sorting pulled it into the data and every sum doubled. A labor
row pointed at the materials row and passed every review, because both
defaults were 30%. A cash balance was floored at zero when real cash goes
negative. Agents now build a lot of the Excel work at my company, and these are
the mistakes they make.

## Contributing

Issues are welcome, especially a workbook the skill got wrong and why.
Pull requests may be declined; the convention is deliberately fixed.

## Author

Chris Doyle - [@djfunboy](https://x.com/djfunboy)

Also by me: [workflow-artifact](https://github.com/djfunboy/workflow-artifact-skill),
an agent skill that turns "explain how X works" into a diagrams-first HTML
document, and [Stash](https://yourstash.ai), a Mac screenshot, screen-recording
and clipboard tool built so AI agents can read your captures, not just look at
the pixels.

## License

MIT
