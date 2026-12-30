# Headcount & People Cost Agent System

Three-agent AI system for headcount planning, compensation analysis, and
people cost forecasting. Built on Anthropic Claude as a consulting portfolio
piece for CFOs, CHROs, and FP&A leaders.

Compensation typically represents 60–70% of a company's operating cost base
and is the hardest line item to forecast accurately. This system surfaces
variances, flags pipeline risk, and identifies comp outliers before they
become budget problems.

## Watch it run

- **[Headcount Agent Narrated Video.mp4](media/Headcount%20Agent%20Narrated%20Video.mp4)** (narrated, 2 min 25 s) walks through one November 2026 run on the sample data in seven steps: the roster against the headcount budget, the October to November bridge, department cost against the thresholds file, Content attrition, open roles past their target start, pay against band midpoints, and the full-year forecast held for review. The screens are generic mock-ups of the sample data, with subtitles and a quiet music bed. The voice is Kokoro "Michael" (open source, Apache 2.0). Pay findings show role, level and compa-ratio only.
- **[Headcount Agent Step-by-Step Video.mp4](media/Headcount%20Agent%20Step-by-Step%20Video.mp4)** is a 72-second time-lapse of the same run, with music and no narration. A green cursor opens each source in turn (people system, budget workbook, recruiting tracker, HR data warehouse), then the agent builds the headcount bridge, applies `config/thresholds.yaml` and holds its drafts for approval. The source screens are generic mock-ups built from the sample data, and employee IDs and pay stay off screen.

## Agents

| Agent | Status |
|---|---|
| Headcount Forecast | Pending |
| Hiring Pipeline | Pending |
| Compensation Analysis | Pending |

## Quick start

```bash
cd headcount-agent
claude
```

## Client docs

[`client docs/`](client%20docs/) holds consulting materials built from the sample workbook, each as a PDF: an executive memo to the CFO and Chief People Officer, a controls and risk memo, a board presentation, a two-page people cost dashboard, a client pitch deck with a 4-week pilot, and an overview and instructions guide. The decks are also editable PowerPoint.

## Related

Part of a suite of Finance / FP&A agent systems. See also:
- [close-system](https://github.com/kamilkolacek/close-system) — month-end close automation
