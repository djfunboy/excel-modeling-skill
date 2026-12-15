<img src=".github/media/banner.svg" alt="excel-modeling: blue is an input, green crosses sheets, every number has a source" width="100%">

# excel-modeling

An agent skill that makes every workbook an agent builds readable at a glance:
what you can change, what is calculated, and where each number came from.

**[Live preview →](https://djfunboy.github.io/excel-modeling-skill/examples/excel-modeling.html)**
the example workbook, rendered in the browser. Click a tab to see each sheet.

It applies the conventions finance already uses: the investment-banking color
code (blue inputs, black formulas, green cross-sheet links), accounting number
formats, and the structure rules of the ICAEW Financial Modelling Code and the
FAST Standard. Then it recalculates the file in a spreadsheet app and tests the
model with realistic inputs before it hands it back, and says "UNVERIFIED" when
it could not.

<img src=".github/media/screenshot-light.png" alt="The example workbook, rendered in the live preview" width="100%">

Works in Claude Code and any agent that reads the
[Agent Skills](https://github.com/vercel-labs/skills) layout
(`skills/<name>/SKILL.md`). Excel and Google Sheets both.

## The standard

Every workbook follows one convention, so two models built by different agents
read the same way.

- **Blue text on light gray is an input,** with a plain display name next to
  it. Nothing else is blue, and nothing blue is a formula.
- **Black is a formula on the same sheet. Green pulls from another sheet.**
  Red is a link to another file, and those are avoided.
- **Color never means good or bad.** No red for a loss, no green for a gain.
- **No assumptions typed inside a formula.** Every rate, price or date that
  could change has its own input cell.
- **Imported data names its source:** the system, the report, a link and the
  date pulled. It sits on its own tab marked "do not edit."
- **Every workbook has a check cell that reads OK.**
- **Zeros are dashes, negatives are in parentheses,** every header names its
  unit, and nothing is merged.
- **Every model opens with a Context tab,** a README for the workbook: what it
  is, how to use it, where the data comes from and how it works.
- **Every decision is logged on a Decisions Made tab.** Optional reading, there
  for when someone needs the history behind a choice.

## Where the rules come from

| Rule | Established by |
|---|---|
| Blue inputs, black formulas, green links to other sheets, red links to other files | Investment-banking convention: [Wall Street Prep](https://www.wallstreetprep.com/knowledge/financial-modeling-best-practices-and-conventions/), [Financial Edge](https://www.fe.training/free-resources/financial-modeling/financial-model-formatting-numbers/) |
| Inputs get a fill as well as blue text | [ICAEW Financial Modelling Code](https://www.icaew.com/-/media/corporate/files/technical/technology/excel-community/financial-modelling-code.ashx), Financial Edge |
| No assumptions typed inside a formula | ICAEW Code, "Avoid hardcoding" |
| One formula per row across periods | ICAEW Code, "Use consistent formulas"; [FAST Standard](https://www.fast-standard.org/the-fast-standard/) 3.02-01 |
| Units in every header, one clear sign convention | ICAEW Code, "Use clear units" and "Use a clear sign convention" |
| A visible check cell | ICAEW Code, "Include checks"; FAST 2.03-05 |
| No merged cells | FAST 4.02-02, "Do not merge cells" |
| Negatives in parentheses, zeros as a dash | [Financial Edge](https://www.fe.training/free-resources/financial-modeling/financial-model-formatting/); Excel's built-in Accounting format |
| A Context tab | ICAEW Code, "Include user guidance": a worksheet dedicated to being a user guide |
| Predict before you change an input | ICAEW Code, "Review and test your models" |
| Name the data source, totals above sortable lists, a Decisions Made tab, restore inputs after testing | Added here, from models agents broke |

<p>
  <img src=".github/media/screenshot-dark.png" alt="The live preview in dark mode" width="66%">
  <img src=".github/media/screenshot-phone.png" alt="The live preview at phone width" width="24%">
</p>

The workbook itself is
[`skills/excel-modeling/assets/example.xlsx`](skills/excel-modeling/assets/example.xlsx):
a 12-month operating and cash model with every rule applied to live cells. The data is made up.

## Install

```bash
npx skills add djfunboy/excel-modeling-skill
```

Or copy the folder by hand. For Claude Code:

```bash
git clone https://github.com/djfunboy/excel-modeling-skill
cp -R excel-modeling-skill/skills/excel-modeling ~/.claude/skills/
```

Any other agent: point it at `skills/excel-modeling/SKILL.md` and
tell it to follow the procedure.

To update later:

```bash
npx skills update
```

A hand-copied folder updates with `git pull` in the clone, then the same copy step.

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

## Layout

```
skills/excel-modeling/
├── SKILL.md                    the standard, its sources, the procedure and the checklist
├── references/
│   ├── formats.md              number formats, font, fills, tab colors
│   └── build-and-test.md       building, editing, signs and realistic-input tests
└── assets/
    └── example.xlsx            every rule applied to a small working model
```

## Why the rules are so specific

"Make it look professional" is not an instruction an agent can follow. "Every
formula that references another sheet is green" is. Each rule here can fail a
specific check.

The few rules that are not in a published standard came from models agents
broke. A total row sat directly under a list, so sorting pulled it into the data
and every sum doubled. A cash balance was floored at zero when real cash goes
negative. Agents now build a lot of the Excel work at my company, and these are
the mistakes they make.

## Contributing

Issues are welcome, especially a workbook the skill got wrong and why.
Pull requests may be declined; the convention is deliberately fixed.

## Author

Chris Doyle - [@djfunboy](https://x.com/djfunboy)

Also by me:

- [workflow-artifact](https://github.com/djfunboy/workflow-artifact-skill) - an agent skill that turns "explain how X works" into a diagrams-first HTML document.
- [Stash](https://yourstash.ai) - screenshots, GIFs and screen recordings on Mac, with context reports for your AI workflow.
- [Dance Party](https://danceparty.ai) - AI-built dashboards on your office displays, through a native tvOS app.
- [Iron Sheet](https://ironsheet.app) - a free barbell workout log for iPhone and iPad.
- [Flipper](https://flipper.email) - a Mac mail app for Gmail and Outlook.com, with your calendar beside it.
- [Degree Daddy](https://degreedaddy.com) - cold plunge and sauna tracking, with Strava and Apple Health.
- [Remind](https://remind.ing) - Mac meeting reminders you can't ignore, with a full-screen alert and an AI briefing on who you're meeting.
- [Matrix Desktop](https://matrix.watch) - film-accurate Matrix digital rain as a Mac screensaver and live wallpaper.

## License

MIT
