# Faultline

**Offline agent fault-injection, replay, and evaluation workbench** for testing how tool-using AI agents behave under dependency failures — without calling live LLMs or external services.

<!-- Optional: replace <WORKFLOW_FILE>.yml with your actual workflow file in .github/workflows/
[![CI](https://github.com/ErfanSaraee/faultline/actions/workflows/<WORKFLOW_FILE>.yml/badge.svg)](https://github.com/ErfanSaraee/faultline/actions)
-->

`Python 3.12+` · `FastAPI` · `LangGraph` · `PostgreSQL (Async SQLAlchemy)` · `OpenTelemetry` · `React + TypeScript`

---

## Scope: What This Is (and Is Not)

Faultline is a local, offline engineering harness for inspecting failure modes, recovery overhead, and regressions in tool-using agents.

- **What it runs:** Scripted `LangGraph` (`LangGraphResearchAdapter`) and `DeterministicMockAgent` adapters executed against deterministic fixture tools (`FixtureToolHandler`) with `allow_live_external_actions=False`.
- **What it tests:** Deterministic tool-boundary fault injection (`HTTP_429_RATE_LIMIT`, `TIMEOUT`, `MALFORMED_JSON`, `EMPTY_RESPONSE`, `CONTRADICTORY_DATA`, `TOOL_UNAVAILABLE`), bounded recovery policies, assertion-based scoring, recorded-tool replay with trace diffs, and human-approved release gates.
- **What it is not:** A live production agent gateway or cloud chaos platform. Live LLM calls and external side effects are intentionally excluded so experiments remain repeatable and cost-free.

---

## Key Capabilities

| Area | Mechanism in Faultline |
| :--- | :--- |
| **Tool-Boundary Fault Injection** | Intercepts tool invocations deterministically by call index (`trigger_on_call`) without modifying agent logic. |
| **Assertion-Based Evaluation** | `EvaluationEngine` separates superficial completion (`status="completed"` with a generic fallback) from true task satisfaction using `required_substrings`, `forbidden_substrings`, `expected_tools`, `forbidden_tools`, and latency/token budgets. |
| **Bounded Recovery Policies** | Evaluates `retry`, `fallback_tool` (`fallback_tool_map`), and `retry_then_fallback` while measuring retry count, backoff latency, and token/cost overhead. |
| **Replay & Trace Diffing** | Separates **Recorded Replay** (replaying captured `ToolCallResult` queues against an updated agent version) from **Live Re-execution**, emitting step-level `StepDeviation` diffs. |
| **4-Tier Failure Diagnosis** | Strictly separates **Observed Facts**, **Rule-Based Classifications**, **Unconfirmed Model Hypotheses** (`verification_status="unconfirmed_hypothesis"`), and **Human-Confirmed Root Causes**. |
| **Human-Gated Regression & Releases** | Converts confirmed failures into `candidate` regression tests requiring human `approved` status before release gates evaluate SLA thresholds (`APPROVED` / `REJECTED`). |
| **Persistence Redaction & Tracing** | Rejects raw API keys with HTTP 422 (enforcing `UPPER_SNAKE_CASE` env-var references), recursively scrubs inline secrets (`sk-...`, `Bearer ...`), PII (emails, SSNs), and hidden CoT (`[REDACTED_COT]`) via `PayloadRedactor` before PostgreSQL storage, and emits OpenTelemetry spans/metrics. |

---

## Walkthrough & Workbench Screenshots

### 1. Fault Injection & 4-Tier Failure Diagnosis
Injecting a deterministic `HTTP_429_RATE_LIMIT` into `search_web` causes the unrecovered `LangGraph` adapter to fail (`score=0.33`), recording trace facts and the `DEPENDENCY_RATE_LIMITED` rule classification.

![Controlled Fault Injection and Failure Diagnosis](docs/assets/01-fault-injection-failure.png)

### 2. Bounded Retry Recovery & Trace Expansion
Running the same scenario with a bounded `retry` policy logs both the failed call (`Step #1`) and the successful retry (`Step #2`), passing all 6 assertions (`score=1.00`, `retries=1`).

![Bounded Retry Recovery and Trace Timeline](docs/assets/02-bounded-retry-recovery.png)

### 3. Human-Confirmed Regression Suite & Release Gate Rejection
Promoting the human-confirmed failure into the regression suite blocks the unrecovered agent configuration (`Release Verdict: REJECTED — Pass rate: 0%`).

![Release Gate Rejection Verdict](docs/assets/03-release-gate-rejected.png)

### 4. Release Gate Approval with Recovery Policy
Re-evaluating the gate with the bounded retry policy passes the regression suite (`Release Verdict: APPROVED — Pass rate: 100%`).

![Release Gate Approval Verdict](docs/assets/04-release-gate-approved.png)

---

## Architecture

```text
React + TypeScript Workbench (frontend/)
        │
        ▼
FastAPI REST API (/api/v1)
        │
        ├──► Workspace & Versioning (Projects, AgentConfigs, ScenarioDefinitions)
        │
        ├──► Execution Orchestrator (BaselineExecutionEngine)
        │        ├──► AdapterRegistry ──► LangGraphResearchAdapter (StateGraph) | DeterministicMockAgent
        │        └──► Tool Pipeline: [RecoveryToolInterceptor] ──► [FaultInjector] ──► [FixtureToolHandler]
        │
        ├──► Evaluation & Comparison (Assertions, Retry/Cost/Latency Metrics, Run Diffs)
        ├──► Replay & Diff Engine (Recorded Replay vs. Live Replay, StepDeviation)
        ├──► 4-Tier Diagnosis Engine (Facts ──► Rules ──► Unconfirmed Hypotheses ──► Human Confirmation)
        ├──► Regression Suite & Release Gate (Candidate ──► Human Approval ──► Release Verdict)
        └──► Redaction & Telemetry (PayloadRedactor + PostgreSQL + OpenTelemetry)
```

<details>
<summary><strong>End-to-End 15-Step Workflow (click to expand)</strong></summary>

1. Create a **Project** workspace isolating agents, scenarios, runs, and regression suites.
2. Register a versioned **AgentConfig** (`langgraph` or `mock` adapter).
3. Define task prompt, fixture tool responses, and explicit assertions.
4. Create a versioned **ScenarioDefinition** with fault rules and safety constraints (`allow_live_external_actions=False`, `max_steps`).
5. Execute a **Baseline Run** to capture healthy `TraceEvent` steps.
6. Run a **Fault-Injected Experiment** (`run_mode="fault_injected"`).
7. Inspect redacted step inputs, outputs, latencies, and token counts.
8. Evaluate runs against assertions, tool correctness, retries, latency, and USD cost.
9. Compare baseline vs. fault-injected runs to quantify degradation.
10. Test **Recovery Policies** (`run_mode="recovery"`) with bounded retries or `fallback_tool_map`.
11. Generate a **4-Tier Diagnosis** report and submit human root-cause confirmation.
12. Create a `candidate` regression test from the confirmed failure.
13. Review and mark the regression case `approved`.
14. Execute the regression suite against an updated agent config or recovery policy.
15. Enforce the **Release Gate** (`approved` or `rejected`) against SLA thresholds.

</details>

---

## Repository Structure

```text
faultline/
├── src/faultline/      # FastAPI app, execution/fault/recovery/eval/replay/diagnosis engines, redactor
├── tests/              # Automated test suite (46 tests via pytest-asyncio & HTTPX)
├── migrations/         # Alembic async database migrations
├── frontend/           # React 18 + TypeScript + Vite workbench UI
├── docs/assets/        # Workbench walkthrough screenshots
├── .github/workflows/  # CI pipeline (pytest, ruff, mypy)
├── Dockerfile
└── .env.example
```

---

## Quickstart

### Prerequisites
- Python `3.12+` and `uv`
- Docker (for PostgreSQL via Docker Compose) — *not required to run the isolated test suite*
- Node.js & npm (for the React workbench UI)

### 1. Clone & Configure

```bash
git clone https://github.com/ErfanSaraee/faultline.git
cd faultline
cp .env.example .env
uv sync
```

### 2. Run Verification Suite (No External Services Required)

Tests run in isolation with `aiosqlite` (46 tests), followed by `ruff` and strict `mypy`:

```bash
uv run pytest -v
uv run ruff check .
uv run mypy src tests
```

### 3. Run API & Frontend Workbench Locally

```bash
docker compose up -d postgres
uv run alembic upgrade head
uv run uvicorn faultline.api.app:app --reload --port 8000
```

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

- **Workbench UI:** `http://localhost:5173`
- **OpenAPI Docs:** `[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)`

---

## Tech Stack

- **Backend & Storage:** Python 3.12+, FastAPI, Pydantic v2, SQLAlchemy 2.x (Async), Alembic, PostgreSQL (`asyncpg`), `aiosqlite` (tests)
- **Agents & Observability:** `LangGraph` (`StateGraph`), `AgentAdapter` interface, OpenTelemetry SDK
- **Frontend:** React 18, TypeScript, Vite
- **Quality Gates:** `uv`, `pytest` (`pytest-asyncio`, `httpx`), `ruff`, `mypy --strict`, Docker Compose, GitHub Actions

---

## License

MIT — Created by **Erfan Saraee**.
