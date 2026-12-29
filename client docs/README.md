# Client docs

Six pieces for taking the headcount and people cost agents to a client, a CFO or a board. Each comes as a PDF to send; the memos and the guide also have a Markdown copy that reads on GitHub, and the two decks come as editable PowerPoint in Arial.

| # | Document | For | Files |
|---|---|---|---|
| 1 | Executive memo | A CFO and Chief People Officer: November headcount and people cost against plan, the FY2026 outlook, the pipeline, attrition and pay, and the decisions needed | [Markdown](01-executive-memo.md) · [PDF](01-executive-memo.pdf) |
| 2 | Controls and risk memo | HR, the Controller and internal audit: where the agents sit, control matrix, segregation of duties, data tiers, AI risks, gaps to close before a pilot | [Markdown](02-controls-and-risk-memo.md) · [PDF](02-controls-and-risk-memo.pdf) |
| 3 | Board presentation, 9 slides | A board: summary, departments, Engineering, FY2026 outlook, pipeline, attrition, pay counts and decisions | [PowerPoint](03-board-presentation.pptx) · [PDF](03-board-presentation.pdf) |
| 4 | People cost dashboard, 2 pages | A one-glance view: headline figures, department calls, FY2026 by department, monthly cost, Engineering against plan, requisition aging, bridge, attrition and pay | [PDF](04-people-cost-dashboard.pdf) |
| 5 | Client pitch deck, 11 slides | A first meeting with a prospective client: problem, what the agents find, how it works, privacy, what is fixed first, a 4-week pilot and pass marks | [PowerPoint](05-client-pitch-deck.pptx) · [PDF](05-client-pitch-deck.pdf) |
| 6 | Overview and instructions | The FP&A, HR and Controller team that runs it each month: inputs, how to run, outputs, thresholds, how to review and limits | [Markdown](06-overview-and-instructions.md) · [PDF](06-overview-and-instructions.pdf) |

Documents 1, 3 and 4 are written as if for the fictional Lumina Streaming Co. at Nov 30, 2026. Every figure was recomputed from the sample workbook that [`scripts/build_headcount_dataset.py`](../scripts/build_headcount_dataset.py) builds, using the methods in the agent and skill files and the thresholds in [`config/thresholds.yaml`](../config/thresholds.yaml). The agents have no calculation code of their own, so the figures are the method applied to the sample, not a saved agent run.

Where the recomputed figures differ from the reference outputs in [`outputs/`](../outputs/) or from the notes in the workbook, these documents use the recomputed ones:

- **Jan to Nov actual cost** totals $46,995,000; the reference forecast memo's table shows $47,995,000, though its full-year total of $51,270,000 matches.
- **Content attrition** is 31.6% of average headcount for November; the workbook notes cite 36% annualised.
- **REQ-102** is 60 days past its Oct 1 target at Nov 30; the workbook stores 61.
- **Sensitivities** price one month at each department's November cost per person, so they differ slightly from the reference memo's.
- **Marketing** is over budget for the first time in November, not the second, so it is Clean and on watch.
- **The below-band G&A salary** is above the market 25th percentile and below the median, not below the 25th percentile.

The sample's cost lines do not reconcile to its roster: 77 salaries at the 1.25 loading factor come to $1.68M a month against $4.28M recorded. These documents use the recorded figures and say so. The board deck and dashboard show pay exceptions as counts only, in line with the repository's privacy rules.

Targets and names in [brackets] in the controls memo, the board deck's decision dates and the pitch deck are placeholders to fill in per client.

Nothing here is legal, employment-law or pay advice. The company, its employees and its plans are made up, and no firm has reviewed or endorsed these documents.
