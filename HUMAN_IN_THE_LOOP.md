# Human-in-the-Loop Policy: Headcount & People Cost Agent

## Purpose

This document says where a person must review or approve work in Headcount & People Cost Agent, and what the agent must never do on its own.

## Scope

The three planned agents: Headcount Forecast, Hiring Pipeline and Compensation Analysis.

## Decision authority

| Decision | Agent alone? | Human required |
|---|---|---|
| Produce forecasts and variance analysis | Yes | Finance reviews before use |
| Flag compensation outliers | Yes, as a flag only | HR / Finance decides |
| Change a hiring plan or headcount target | No | CFO / CHRO |
| Adjust any individual's pay or status | No | HR leadership |
| Change thresholds | No | FP&A lead |

## What the agent must never do autonomously

1. Make or recommend a decision about an individual employee without human review.
2. Change compensation, headcount or hiring plans in any system.
3. Share compensation data outside the approved audience.
4. Treat a forecast as a budget commitment.

## Human review checkpoints

- [ ] Before any output leaves the repo
- [ ] Before any comp-outlier flag is acted on
- [ ] After any threshold change

## Data note

All data in this repo is synthetic. Before pointing this agent at real data, review `SECURITY.md` or `PRIVACY.md` where present, and confirm who owns approval for each decision above.

## Review

Review this policy whenever the agent gains a new capability, connects to an external system, or is scheduled to run unattended.
