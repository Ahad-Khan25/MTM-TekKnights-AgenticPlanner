# OpsPlanner AI — Single-Pass Bilingual Event & Budget Operations Engine

> Operational planning engine that ingests unstructured English and Roman Urdu coordination streams (`TXT`, `CSV`, `DOCX`, `PDF`) in **one LLM pass** and computes a validated venue, schedule, catering, and budget plan in **deterministic Python** with incremental `.state/` caching and full token cost audit traces.

---

## Architecture

```mermaid
flowchart LR
    Pack(["Multi-Format Message Stream<br/>TXT · CSV · DOCX · PDF"]) --> LLM["Single-Pass Structured<br/>LLM Extractor"]
    LLM --> State[(".state/ Incremental<br/>Delta Store")]
    State --> Solver["Deterministic Schedule, Venue,<br/>Catering & Budget Validator"]
    Solver --> Trace(["Validated Operational Plan<br/>+ Token Cost Audit Trace"])
```

---

## Quickstart

```bash
git clone https://github.com/Ahad-Khan25/MTM-TekKnights-AgenticPlanner.git
cd MTM-TekKnights-AgenticPlanner
pip install -r requirements.txt
cp .env.example .env
pytest -q
```

## License

Released under the [MIT License](./LICENSE).
