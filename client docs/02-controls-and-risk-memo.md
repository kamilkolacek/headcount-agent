# Controls and Risk Memo: Headcount and People Cost Agents

Dec 29, 2026 · Kamil Kolacek

**To:** [Client Name] Chief People Officer, Controller and Internal Audit
**From:** Kamil Kolacek
**Re:** Control design of the three headcount and people cost agents ahead of a pilot

*This memo assesses control design only, on synthetic sample data for the fictional Lumina Streaming Co. It is not an audit opinion, legal advice or employment-law advice.*

The system is three read-only agents that report on headcount and people cost: Headcount Forecast, Hiring Pipeline and Compensation Analysis. They read an HR and finance workbook, flag what is off plan and route each finding to a named owner. They cannot change a budget, a requisition, a salary or any record in an HR system, and every proposed action waits for a person. The design is sound for a reviewer's tool. Its three main weaknesses are that the arithmetic is done by the model rather than by code, that the privacy rules are written as instructions rather than enforced by the system, and that the sample data labels its own answers, so the reference outputs are not yet evidence of accuracy. All three should be fixed before real employee data is used.

## Where the agents sit in the monthly cycle

| Step | Who | What happens | Output and classification |
| --- | --- | --- | --- |
| 1. Data export | HRIS and FP&A owners | Roster, prior-month roster, budget, open requisitions, pay bands, market benchmarks and departures exported into one workbook | Source workbook, restricted |
| 2. Headcount Forecast | Claude, following its agent and skill files | Headcount and cost against budget, month-on-month bridge, attrition, December and full-year forecast, sensitivities | Forecast memo, internal |
| 3. Hiring Pipeline | Claude | Days past target start for each requisition, aging buckets, annual cost at risk, stage mix, hiring manager load | Pipeline report, internal |
| 4. Compensation Analysis | Claude | Compa-ratio to band midpoint, market check, departures that cited pay, grouped by department and level | Pay review memo, HR restricted |
| 5. Review | FP&A lead, Controller, HR | Read each finding, confirm or reject it, record the reviewer | Reviewer named in the output metadata |
| 6. Action | CFO, Chief People Officer, hiring managers | Decide on plans, requisitions and pay, in their own systems | Outside the agents |

The agents are independent and can run in any order. None calls another, and none writes back to a source.

## Control matrix

| Objective | Risk | Control in the agents | Control the client adds | Evidence |
| --- | --- | --- | --- | --- |
| Cost figures are complete and accurate | Ledger cost lines and the roster disagree | Variance read from the budget workbook; fully loaded rate fixed at 1.25 in config | Monthly tie-out of people cost to payroll before release | Signed tie-out |
| Headcount moves are explained | A hire or departure is missed | Bridge of prior headcount plus hires less departures; a bridge that does not close is flagged as a data issue | HR confirms the bridge each month | Bridge table in the forecast memo |
| Thresholds are applied the same way every month | Ad hoc judgment on what is material | All triggers in one file: $50,000 and 5% for cost, 15% from midpoint for pay, 30 days for requisitions, 2% monthly attrition | FP&A lead approves any threshold change | File history |
| Calculations are right | The model makes an arithmetic error | Method written step by step in the skill files | Deterministic calculation code and tests (see gaps) | Test results |
| Pay data stays restricted | Salaries or names reach managers or the board | Pay outputs restricted to HR and the Controller; dollar salaries and names barred from shared outputs | Access controls on the folders and the Claude projects | Access review |
| Nothing changes without approval | An agent acts on a finding | Agents are read-only and route every action to a named owner | Only HR, FP&A and hiring managers change their systems | Read-only service accounts |
| Findings are reviewed | Output used before anyone checks it | Every output carries a metadata block with an empty reviewer field | Reviewer name required before release | Completed reviewer field |

## Segregation of duties

- **The agents propose and people decide.** No agent changes a plan, a requisition or a salary, and no agent approves its own finding.
- **Pay decisions need two people.** A proposed pay action needs HR sign-off and Controller approval.
- **Plan changes stay with the plan owners.** Headcount targets belong to the CFO and Chief People Officer, requisitions to hiring managers and HR, and thresholds to the FP&A lead.
- **The analyst who runs the agents should not be the reviewer.** In a small team, the Controller reviews the forecast and HR reviews the pay memo.

## Data handling

| Tier | Contents | Who may see it |
| --- | --- | --- |
| Public | Department headcount, org structure, job titles | Anyone in the company |
| Internal | Department cost variance, budget against actual, attrition rates, requisition status | CFO, Controller, FP&A, Chief People Officer; hiring managers for their own departments |
| Restricted | Individual salaries, compa-ratios, band exceptions, departure reasons, individual departure records | HR and the Controller only |

- **Real data never goes in the repository.** The client data folder is excluded from version control, and the repository must be private before a client deployment.
- **Pay outputs are restricted by default.** They identify people by employee ID only, never by name, and names are joined back only in the HR system.
- **Shared outputs aggregate to department and level.** The board materials in this folder go further and show only counts of out-of-band salaries.
- **Model data use.** Restricted data is sent to the Claude model when the Compensation Analysis agent runs. The client's legal and IT teams should confirm their data processing terms and residency needs first.

## AI-specific risks

| Risk | Where it shows up | Mitigation |
| --- | --- | --- |
| Arithmetic error | Every figure is computed by the model from written instructions | Move calculation to tested code; the model explains and routes only |
| Answer leakage | The sample workbook's notes columns state each seeded finding | Remove labels and precomputed fields before any accuracy test |
| Privacy by instruction only | The no-names and no-salaries rules are prompt text | Code-level checks on every shared output; named access lists |
| Small groups identify people | A department and level group of one or two people reveals an individual's pay position | Suppress any group under five people outside HR |
| Prompt injection | Free text in requisition or departure notes | Treat notes as data, never as instructions; the security policy covers this |
| Overconfidence | A finding stated as fact when the data is thin | Each finding carries its source sheet; reviewer confirms before release |

## Gaps and remediation

These come from reading the repository and recomputing every figure from its sample workbook.

| # | Gap | Severity | Remediation before a pilot |
| --- | --- | --- | --- |
| 1 | No calculation code or tests; the model does the arithmetic | High | Build a calculation layer for variance, bridge, attrition, aging, exposure and compa-ratio, with tests against an answer key |
| 2 | Sample cost lines do not reconcile to the roster: 77 salaries at 1.25 give $1.68M a month against $4.28M recorded | High | Add a payroll-to-ledger tie-out that stops the run when it fails |
| 3 | Source data labels its own findings, so the reference outputs in the repository are not a blind test | High | Strip notes, band status and days-past-target columns; test on a client's own closed month |
| 4 | The reference attrition memo in the outputs folder shows employee IDs next to dollar salaries, and no restricted output carries the restricted file-name suffix the privacy policy requires | Medium | Enforce the suffix and a salary-pattern check in code before any file is written |
| 5 | The headcount forecast memo, an internal document, lists employee IDs and departure reasons, which the privacy policy classes as restricted | Medium | Keep individual rows in HR workpapers; shared memos aggregate |
| 6 | No minimum group size for pay findings | Medium | Suppress groups under five outside HR |
| 7 | All three agents load a `finance-conventions` skill that is not in the repository | Low | Add the skill or remove the reference |
| 8 | The sample workbook is not committed, and its builder saves to a fixed path outside the repository | Low | Write the workbook to `data/synthetic/` and correct the script name in `CLAUDE.md` |
| 9 | Sample data inconsistencies: the prior roster includes a November 1 hire (80 rows for 79 people); one requisition stores 61 days past target where the dates give 60; the workbook notes cite 36% annualised attrition where the method gives 31.6% a month | Low | Correct the builder; the client docs use the recomputed figures |
| 10 | No approval log; the reviewer field is left empty | Medium | Record reviewer, date and decision for every finding |

## Recommendation

Proceed to a four-week pilot on one closed month of the client's own data, on the condition that gaps 1 to 3 are closed first. Gaps 4 to 6 must be closed before any pay output is shared beyond HR. The pilot passes only if every figure ties to the client's own close, the headcount bridge closes for every department and no shared output contains a name, a salary or a group smaller than [five] people.
