# Ledgerline

A working prototype of an AI financial analytics tool built around one rule: **the AI never does the math.**

**Live demo:** https://jordanaryaleksana.github.io/ledgerline/

## What it shows

- **Analytics engine.** Monthly revenue, cost of goods and expenses go in; gross margin, operating margin, growth and marketing share come out. Each formula is covered by tests that run in the browser when the page loads.
- **AI analysis with number checks.** The AI summary, insights and recommendations cite the engine metric behind every figure. A verifier compares each number in the text with the engine and holds the whole response if anything does not match. Turn on *Simulate an AI mistake* to see it catch a wrong figure.
- **Ask the data.** Questions map to a fixed set of tested queries instead of free-form SQL.
- **Bring your own CSV.** Upload a file with `month,revenue,cogs,payroll,marketing,rent` columns; rows are validated and every figure is recomputed.

## Production design

| Step | Prototype (this repo) | Production |
|---|---|---|
| Ingest and validate | JavaScript in the browser | Python, CSV/Excel/API connectors |
| Analytics engine | JavaScript, in-browser tests | Python + Pandas, pytest |
| Storage | none | PostgreSQL / Supabase |
| AI explanation | saved output for the sample data | Claude or OpenAI returning structured JSON with citations |
| Number verifier | JavaScript | Python, runs before any response is returned |
| API | none | FastAPI with typed schemas |

## Data

Larkspur Home Goods is a fictional company. All figures are sample data.

## Author

Jordan Arya Leksana, full-stack developer: [jordanlabs.my.id](https://jordanlabs.my.id)
