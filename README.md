# CrewAI Agents

Four small multi-agent projects built with [CrewAI](https://docs.crewai.com). Each folder is independent, with its own dependencies, agent and task definitions, and lockfile.

| Project | What it does | Agents | Process |
|---|---|---|---|
| [`researcher`](./researcher) | Researches a topic (default: AI LLMs) and writes a report | Researcher, reporting analyst | Sequential |
| [`debate`](./debate) | Argues for and against a motion, then judges the winner | Debater, judge | Sequential |
| [`financial_researcher`](./financial_researcher) | Searches the web and writes a report on a company | Researcher, analyst | Sequential |
| [`stock_picker`](./stock_picker) | Finds trending Indian companies, researches them, picks one and sends a push notification | Manager, company finder, financial researcher, stock picker | Hierarchical, with memory |

All agents use `openai/gpt-5.4-mini`.

## Requirements

- Python 3.10 to 3.13
- [uv](https://docs.astral.sh/uv/)
- API keys, depending on the project:

| Variable | Needed by |
|---|---|
| `OPENAI_API_KEY` | All projects |
| `SERPER_API_KEY` ([serper.dev](https://serper.dev)) | `financial_researcher`, `stock_picker` |
| `PUSHOVER_USER`, `PUSHOVER_TOKEN` ([pushover.net](https://pushover.net)) | `stock_picker` |

## Setup and usage

```bash
git clone https://github.com/mank-423/crewai-agents.git
cd crewai-agents/debate   # or any other project folder
uv sync
```

Create a `.env` file inside that project folder:

```env
OPENAI_API_KEY=your-key
SERPER_API_KEY=your-key
PUSHOVER_USER=your-user-key
PUSHOVER_TOKEN=your-app-token
```

Include only the keys the project needs. Then run it from the same folder:

```bash
uv run run_crew
```

## Inputs and outputs

| Project | Input | Output |
|---|---|---|
| `researcher` | `topic` in `main.py` | `report.md` |
| `debate` | Motion, typed when prompted | `output/propose.md`, `output/oppose.md`, `output/decide.md` |
| `financial_researcher` | Company name, typed when prompted | `output/report.md` |
| `stock_picker` | `sector` in `main.py` (default: Technology) | `output/trending_companies.json`, `output/research_report.json`, `output/decision.md` |

Each run overwrites the previous output files. The committed outputs serve as examples.

## Project layout

```
<project>/
├── src/<project>/
│   ├── config/
│   │   ├── agents.yaml   # roles, goals, backstories, models
│   │   └── tasks.yaml    # task descriptions and expected outputs
│   ├── tools/            # custom tools (not in every crew's use)
│   ├── crew.py           # wires agents and tasks together
│   └── main.py           # entry point and inputs
└── pyproject.toml
```

To change behaviour, start with the two YAML files.

## Notes

- `stock_picker` has CrewAI tracing enabled. Set `tracing=False` in `crew.py` if you don't want run data traced.
- The `train`, `test` and `run_with_trigger` commands still use template inputs (`topic`, `current_year`). Update them in `main.py` before using them with `debate`, `financial_researcher` or `stock_picker`.

## Disclaimer

The financial reports and stock picks are AI-generated and for learning purposes only. They are not investment advice.
