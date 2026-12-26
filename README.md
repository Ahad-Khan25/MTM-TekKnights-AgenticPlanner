# OpsPlanner AI — Single-Pass Bilingual Event & Budget Operations Engine

> Operational planning engine that ingests unstructured English and Roman Urdu coordination streams (`TXT`, `CSV`, `DOCX`, `PDF`) in **one LLM pass** and computes a validated venue, schedule, catering, staffing, and budget plan in **deterministic Python** with incremental `.state/` delta caching, transactional rollback on invalid updates, and full API token audit traces.

---

## Architecture

```mermaid
flowchart LR
    Pack(["Multi-Format Message Stream<br/>TXT · CSV · DOCX · PDF"]) --> Hash["store.new_text()<br/>Line Hash Delta Filter"]
    Hash --> LLM["reader.py (1 LLM Call)<br/>Roman Urdu + English Fact Extractor"]
    LLM --> Store[("store.py<br/>Sender-Authority & Latest-Date Store")]
    Store --> Planner["planner.py<br/>Dependency-Graph Deterministic Solver"]
    Planner --> Validator{"validator.py<br/>6 Invariant Checks + Rollback"}
    Validator -->|PASS| Report(["out/plan.json · trace.txt<br/>Interactive report.html"])
    Validator -->|FAIL| Reject(["Transactional Rollback<br/>Previous Valid Plan Restored"])
```

---

## Key Engineering Highlights

- **Strict Separation of Language vs. Arithmetic:** Exactly **one temperature-0 LLM call** (`reader.py`) extracts structured fact tuples (`kind, key, value, unit, scope, authority`) and constraint rules (`{area, field, op, value}`) from noisy English and Roman Urdu threads. All scheduling, capacity buffering, catering headcount reconciliation, and tax/reserve arithmetic run in deterministic Python (`planner.py`).
- **Incremental Content-Hash State & Partial Recomputation:** `store.py` tracks seen lines in `.state/state.json`, enforces sender-role authority (e.g., a caterer can update per-box meal pricing but cannot mutate total organizational budget or headcount), resolves conflicting updates via latest-timestamp precedence, and triggers `planner.py`'s `DEPS` graph so only affected domains recompute.
- **Transactional Validation & Rollback (`validator.py`):** Every update is applied against a state snapshot and checked across six independent invariants (headcount reconciliation, budget ceiling, venue capacity/hours, schedule window constraints, staffing ratios, and custom message rules). Updates that violate an invariant are rejected automatically without corrupting the active plan.
- **Provider-Agnostic & Audited (`llm.py`, `report.py`):** Supports OpenAI-compatible endpoints (Groq, OpenRouter, OpenAI), Anthropic, and local Ollama (`http://localhost:11434`), recording exact prompt/completion token counts from API responses into `out/trace.txt` and `out/report.html`.

---

## Project Structure

```text
MTM-TekKnights-AgenticPlanner/
├── main.py             # Single CLI orchestrator (initial ingestion + incremental delta updates)
├── llm.py              # Provider abstraction (OpenAI-compatible / Groq / Anthropic / Ollama)
├── reader.py           # Temperature-0 JSON fact & constraint extractor (English + Roman Urdu)
├── store.py            # Line-hash delta filter, sender-role authority & fact store (.state/)
├── planner.py          # Dependency-graph deterministic solver (venue, schedule, food, staffing, budget)
├── validator.py        # Six invariant checks + dynamic message-rule verifier + rollback guard
├── report.py           # Audit trace generator & local HTTP dashboard server (localhost:8000)
├── data/               # Sample multi-message coordination streams
├── tests/fixtures/     # Incremental update & invalid-update rejection scenarios
├── Dockerfile          # Production container image
└── render.yaml         # Cloud deployment blueprint
```

---

## Environment Configuration (`.env`)

Copy `.env.example` to `.env`:

| Variable | Default | Purpose |
|---|---|---|
| `LLM_PROVIDER` | `openai` | `openai` (OpenAI / Groq / OpenRouter), `anthropic`, or `ollama` |
| `LLM_MODEL` | `openai/gpt-oss-20b` | Model identifier for structured fact extraction |
| `LLM_REASONING_EFFORT` | `low` | Keeps token latency minimal on reasoning-capable models |
| `LLM_BASE_URL` | Provider default | Custom base URL (e.g. `http://localhost:11434` for local Ollama) |
| `LLM_API_KEY` | — | API credential (also falls back to `GROQ_API_KEY`, `OPENAI_API_KEY`, or `ANTHROPIC_API_KEY`) |

---

## Quickstart

```bash
git clone https://github.com/Ahad-Khan25/MTM-TekKnights-AgenticPlanner.git
cd MTM-TekKnights-AgenticPlanner
pip install -r requirements.txt
cp .env.example .env

# 1. Initial full-stream ingestion & deterministic plan synthesis
python main.py data/sample_pack.txt

# 2. Incremental budget delta update (recomputes only affected [budget] subgraph)
python main.py tests/fixtures/practice_change.txt

# 3. Invalid constraint test (automatically rejected & rolled back by validator.py)
python main.py tests/fixtures/practice_wrong.txt

# 4. Serve interactive Plan / Token Trace / Messages web dashboard on http://localhost:8000
python report.py
```

See [ARCHITECTURE.md](./ARCHITECTURE.md) for component-level design decisions and failure-mode analysis.

---

## License

Released under the [MIT License](./LICENSE).
