# Overview and Instructions: Headcount and People Cost Agents

Dec 29, 2026 · Kamil Kolacek

*For the FP&A, HR and Controller team that runs the agents each month. Every example uses the synthetic sample workbook for the fictional Lumina Streaming Co.*

## What it is

Three agents that read one HR and finance workbook and tell Finance and HR what is off plan in people cost, before the month's numbers reach the CFO.

| Agent | Question it answers | Output | Classification |
| --- | --- | --- | --- |
| Headcount Forecast | Where are headcount and people cost against budget, what moved since last month, and where will the year land? | Forecast memo: variance by department, headcount bridge, attrition, December and full-year forecast, sensitivities | Internal |
| Hiring Pipeline | Which open roles are late, how much budgeted cost do they carry, and where is the pipeline stuck? | Pipeline report: aging, annual cost at risk, stage mix, hiring manager load | Internal |
| Compensation Analysis | Whose pay is out of band or out of market, and did pay drive any recent departure? | Pay review memo and exceptions list, by employee ID, never by name | HR restricted |

Each agent is defined by an instruction file (`agents/<name>/AGENT.md`) and loads method files called skills (`skills/<name>/SKILL.md`). They run in Claude Code or in a Claude project. The agents only read; they never write to an HR, payroll or applicant tracking system.

## Who does what each month

| Role | Task |
| --- | --- |
| FP&A analyst | Prepares the workbook, runs the agents, checks the headcount bridge closes |
| Controller | Ties people cost to payroll, reviews the forecast memo, approves any pay action with HR |
| HR business partner | Confirms hires and departures, reviews the pay memo, owns retention follow-up |
| Hiring managers | Update dates and stages for their late requisitions |
| CFO and Chief People Officer | Decide on plan changes, requisition holds and pay exceptions |

## When to run it

Run it once the month's payroll has posted, usually on business day 2 or 3, so the forecast memo is ready for the flash review. Run Hiring Pipeline again mid-month if requisitions are moving fast.

## What to prepare

One workbook with eight sheets. The sample workbook shows the layout.

| Sheet | Contents | Source system |
| --- | --- | --- |
| README | Period, snapshot date, currency, scope | FP&A |
| Headcount_Roster | Current employees: ID, department, level, title, entity, start date, base salary, target bonus, status | HRIS |
| Prior_Roster | The same as at the end of last month | HRIS |
| Headcount_Budget | Headcount and cost, budget and actual, by department and month | Planning tool and general ledger |
| Open_Pipeline | Open requisitions: department, level, open date, target start, budgeted base, stage, hiring manager | Applicant tracking system |
| Comp_Bands | Band minimum, midpoint and maximum by department and level | HR |
| Market_Benchmarks | 25th, 50th and 75th percentile pay by role and level | Survey or market data provider |
| Attrition_Log | Departures in the last three months: date, type, reason, regrettable or not | HRIS |

Before running, check three things: people cost in the budget sheet ties to payroll, every roster row has a band for its department and level, and the prior roster holds only people employed at the end of last month.

## How to run it

```bash
# 1. Get the code and check the install
git clone https://github.com/kamilkolacek/headcount-agent.git
cd headcount-agent
pip install -r requirements.txt
python config.py            # prints the thresholds and runs a self-test

# 2. Build the sample workbook (or put your own in data/client/)
python scripts/build_headcount_dataset.py
#    The script saves to the path on its last line; move the file to
#    data/synthetic/lumina_headcount_dataset.xlsx

# 3. Start Claude Code in the repository
claude
```

Then ask for each agent in turn:

```
Read CLAUDE.md, then run the Headcount Forecast Agent against the synthetic
dataset for November 2026. Produce the variance report and forecast memo.
Write outputs to outputs/2026-11/headcount-forecast/

Run the Hiring Pipeline Agent against the synthetic dataset, November 2026.
Flag all late roles, compute budget exposure, and write the pipeline status
report to outputs/2026-11/hiring-pipeline/

Run the Compensation Analysis Agent against the synthetic dataset,
November 2026. Produce the comp review memo and exceptions list.
Write to outputs/2026-11/compensation-analysis/
Note: outputs are HR-restricted.
```

To run one in a Claude project instead, paste its `AGENT.md` into the project instructions, add its skills and upload the workbook to the project's files. Keep the Compensation Analysis project shared with HR and the Controller only.

## What it found in the sample

| Finding | Agent | Sample result |
| --- | --- | --- |
| Department over plan | Headcount Forecast | Engineering 30 against 25; +$220,000 a month (+15.7%); FY2026 +$860,000 |
| Attrition spike | Headcount Forecast | Content lost 3 of 11 in November: 31.6% of average headcount against a 2% trigger |
| Full-year outlook | Headcount Forecast | $51.27M against a $51.0M budget, +$270,000 |
| Late requisitions | Hiring Pipeline | 4 of 15 past 30 days; the 3 in Engineering carry $717,500 a year fully loaded |
| Missing commission plan | Hiring Pipeline | The late Account Executive role is at offer stage with no plan assigned |
| Out-of-band pay | Compensation Analysis | 3 of 77: 2 above band in Marketing L3, 1 below band in G&A L2; none outside market range |
| Band gap | Compensation Analysis | No band for Sales Development Reps |

## Thresholds

All triggers live in `config/thresholds.yaml`. Change them there, with the FP&A lead's approval.

| Trigger | Sample value | Used by |
| --- | --- | --- |
| People cost variance | Over $50,000 and over 5% of budget, monthly, by department | Headcount Forecast |
| Out-of-band pay | Compa-ratio below 0.85 or above 1.15 | Compensation Analysis |
| Late requisition | More than 30 days past target start | Hiring Pipeline |
| Attrition | More than 2% of average department headcount in a month | Headcount Forecast |
| Fully loaded cost | Base salary times 1.25 (taxes, benefits and equity) | All three |

A department is Investigate when it breaches both cost triggers, Note when it breaches one, Watch when it is under both but over budget a second month running, and Clean otherwise.

## How to review

1. **Tie out first.** Confirm November people cost in the workbook equals payroll, and that the headcount bridge closes for every department. Stop if either fails.
2. **Check each Investigate item against its source sheet.** Every finding names the sheet it came from.
3. **Challenge the forecast.** December is held at the November run rate; adjust for any start date you know.
4. **Read the pay memo in HR only.** Confirm each out-of-band salary, and record whether above-band pay has a documented reason.
5. **Sign the output.** Put your name in the reviewer field of the metadata block before the memo leaves Finance or HR.

## Setting it up for a new client

- Replace the Lumina department codes, levels and entities in `CLAUDE.md` and `config.py`.
- Set the loading factor from the client's own payroll tax and benefits cost.
- Recalibrate the four thresholds to the client's size; $50,000 is a mid-size company's trigger.
- Make the repository private and keep client data in `data/client/`, which is never committed.
- Map the eight sheets to the client's HRIS, planning and applicant tracking exports. Direct connectors are a later phase.

## Limits

- **The model does the arithmetic.** There is no calculation code or test suite yet, so every figure needs a reviewer's check until one is built.
- **The sample data is not a blind test.** Its notes columns describe the seeded findings, so the reference outputs show the method, not accuracy.
- **The sample cost lines do not reconcile to the roster.** The 77 salaries at the 1.25 loading come to $1.68M a month against $4.28M recorded. These documents use the recorded figures.
- **Base salary only for pay.** Bonus, commission and equity are out of scope for the pay review.
- **Not a decision system.** It does not approve hires, set pay or change a plan. Every action goes to a person.
