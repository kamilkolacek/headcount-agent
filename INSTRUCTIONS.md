# Instructions: Headcount & People Cost Agent System

## Prerequisites

- Python 3.10+
- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- Git

All data in this repo is synthetic. No real company or personal data is needed.

## Setup and run

```bash
git clone https://github.com/kamilkolacek/headcount-agent.git
cd headcount-agent
pip install -r requirements.txt
python config.py   # verify the install
claude
```

The three agents (Headcount Forecast, Hiring Pipeline, Compensation Analysis) are listed as pending in `README.md`, so expect scaffolding and skills rather than a finished pipeline. Thresholds are in `config/thresholds.yaml`.


## Troubleshooting

- Read `README.md` for the architecture and sample outputs, and `CLAUDE.md` for the rules Claude Code follows in this repo.
- Read `HUMAN_IN_THE_LOOP.md` before connecting this agent to real data or external systems.

## License

MIT. See `LICENSE`.
