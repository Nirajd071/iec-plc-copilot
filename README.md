<div align="center">

# 🤖 iec-plc-copilot

**IEC 61131-3 Multi-Agent PLC Code Generation, SIL Validation, Simulation & Self-Healing Platform**

[![Case Study](https://img.shields.io/badge/Portfolio-Case%20Study-10B981?style=for-the-badge&logo=githubpages&logoColor=white)](https://nirajd071.github.io/projects/iec-plc-copilot/)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](pyproject.toml)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104-009688?style=for-the-badge&logo=fastapi&logoColor=white)](main.py)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=0B1220)](frontend/package.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.3-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](frontend/tsconfig.json)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](docker-compose.yml)
[![License](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](pyproject.toml)

<p>
  <a href="#highlights">Highlights</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#agents">Agents</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#api-endpoints">API Surface</a> •
  <a href="#configuration">Configuration</a> •
  <a href="#repository-structure">Structure</a>
</p>

</div>

> [!IMPORTANT]
> **Full-Stack Industrial AI Platform:** Combines a **7-agent FastAPI orchestration backend** (`main.py`, `core/orchestrator.py`, `core/self_healing.py`) backed by **ChromaDB RAG** and **SQLAlchemy** (`13` relational models) with a **React 18 + Material UI + Monaco Editor** frontend (`frontend/`) and an **8-service Docker Compose stack** (`postgres`, `redis`, `backend`, `frontend`, `chroma`, `prometheus`, `grafana`, `mosquitto`).

<a id="highlights"></a>

## ✨ Core Capabilities

<table>
  <tr>
    <td width="25%" align="center" valign="top">
      <br />
      <b>🧠 RAG Knowledge Retrieval</b>
      <br /><br />
      Indexes IEC 61131-3 references, Structured Text syntax, and SIL safety rules into <b>ChromaDB</b> using <code>sentence-transformers/all-MiniLM-L6-v2</code> embeddings.
      <br /><br />
    </td>
    <td width="25%" align="center" valign="top">
      <br />
      <b>⚙️ Multi-Agent Synthesis</b>
      <br /><br />
      Decomposes motor control, analog scaling, sequence control, and safety specs into plans and <code>PROGRAM</code> / <code>FUNCTION_BLOCK</code> / <code>FUNCTION</code> code.
      <br /><br />
    </td>
    <td width="25%" align="center" valign="top">
      <br />
      <b>🛡️ 5-Layer Validation &amp; Sim</b>
      <br /><br />
      Checks Syntax, Semantics, Safety (SIL 1-4), Performance, and IEC compliance, then runs virtual I/O and fault-injection simulations.
      <br /><br />
    </td>
    <td width="25%" align="center" valign="top">
      <br />
      <b>🩹 Self-Healing &amp; Cockpit</b>
      <br /><br />
      Automated <code>DebuggerAgent</code> recovery, canary deployment policies, real-time WebSocket telemetry, and a Monaco-powered React 18 UI.
      <br /><br />
    </td>
  </tr>
</table>

<a id="architecture"></a>

## 🏗️ System Architecture & Workflow

```mermaid
flowchart LR
    UI["React 18 + MUI + Monaco UI (frontend/)"] --> API["FastAPI Gateway and WS (/ws) (:8000)"]
    API --> ORCH["WorkflowOrchestrator (core/orchestrator.py)"]
    ORCH --> RET["1. RetrievalAgent (ChromaDB RAG)"]
    RET --> PLAN["2. PlannerAgent (TaskPlan)"]
    PLAN --> GEN["3. GeneratorAgent (IEC 61131-3 ST)"]
    GEN --> VAL["4. ValidatorAgent (5-Layer SIL Check)"]
    VAL --> SIM["5. SimulatorAgent (Virtual Scenarios)"]

    VAL -. "On Failure" .-> DBG["DebuggerAgent (Auto-Fixes)"]
    DBG -. "Retry Step" .-> ORCH

    HEAL["SelfHealingOrchestrator (Recovery and Canary Policies)"] --> MON["MonitorAgent (AlertRules)"]
    HEAL --> DBG
    ORCH --> DB[("PostgreSQL (SQLAlchemy) and Redis")]
    RET --> CHROMA[("ChromaDB Vector Store")]
```

<a id="agents"></a>

## 🤖 Multi-Agent Roster

| Agent Class | Role (`AgentRole`) | Module | Responsibilities & Templates |
| :--- | :--- | :--- | :--- |
| `RetrievalAgent` | `retrieval` | [`agents/retrieval_agent.py`](agents/retrieval_agent.py) | Queries `PLCKnowledgeBase` and `RAGRetriever` for IEC 61131-3 specs, ST syntax, and SIL guidelines |
| `PlannerAgent` | `planner` | [`agents/planner_agent.py`](agents/planner_agent.py) | Builds structured `TaskPlan` steps across `motor_control`, `analog_processing`, `sequence_control`, and `safety_function` templates |
| `GeneratorAgent` | `generator` | [`agents/generator_agent.py`](agents/generator_agent.py) | Generates `PROGRAM`, `FUNCTION_BLOCK`, and `FUNCTION` units across `PLCLanguage` (`st`, `ld`, `fbd`, `il`, `sfc`) |
| `ValidatorAgent` | `validator` | [`agents/validator_agent.py`](agents/validator_agent.py) | Validates `SYNTAX`, `SEMANTIC`, `SAFETY` (SIL 1–4), `PERFORMANCE`, and `COMPLIANCE` including standard FBs (`TON`, `TOF`, `CTU`, `SR`, `RS`) |
| `DebuggerAgent` | `debugger` | [`agents/debugger_agent.py`](agents/debugger_agent.py) | Applies regex repairs (missing `;`, parentheses, boolean simplification, case normalization) and injects `emergency_stop`, `safety_ok`, `system_fault` |
| `SimulatorAgent` | `simulator` | [`agents/simulator_agent.py`](agents/simulator_agent.py) | Executes virtual runs across 4 environments (`basic`, `motor_control`, `process_control`, `safety_system`) and 5 scenarios (`normal_operation`, `startup_sequence`, `emergency_stop`, `fault_injection`, `stress_test`) |
| `MonitorAgent` | `monitor` | [`agents/monitor_agent.py`](agents/monitor_agent.py) | Evaluates runtime telemetry against 6 `AlertRule` definitions (`high_cycle_time`, `critical_cycle_time`, `memory_usage_high`, `error_rate_high`, `communication_timeout`, `safety_system_fault`) |

<a id="quick-start"></a>

## ⚡ Quick Start

### Option A — Local Development (Backend + Frontend)

**Prerequisites:** Python `3.11+`, Node.js `18+`, PostgreSQL `15` (or SQLite URL via `DATABASE_URL`), and Redis (for caching/queuing).

```bash
# 1. Clone the repository
git clone https://github.com/Nirajd071/iec-plc-copilot.git
cd iec-plc-copilot

# 2. Create and activate a Python 3.11 virtual environment
python3.11 -m venv .venv
source .venv/bin/activate

# 3. Install Python dependencies (or install editable package with dev tools)
pip install -r requirements.txt
# Optional dev tools: pip install -e ".[dev]"

# 4. Configure environment variables
cp .env.example .env
# Edit .env with DATABASE_URL, OPENAI_API_KEY / ANTHROPIC_API_KEY, and secret keys

# 5. Start the FastAPI backend (:8000)
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

In a second terminal, launch the React 18 frontend cockpit (configured in [`frontend/package.json`](frontend/package.json) to proxy API calls to `http://localhost:8000`):

```bash
cd frontend
npm install
npm start
```

- **Frontend UI:** `http://localhost:3000` (Routes: `/` Dashboard, `/editor` Monaco Code Editor, `/projects` Project Manager, `/monitor` System Monitor)
- **Backend API & Docs:** `http://localhost:8000` (`http://localhost:8000/docs` Swagger UI, `http://localhost:8000/health`)

### Option B — Docker Compose Stack

[`docker-compose.yml`](docker-compose.yml) defines an 8-container topology on `plc-network`: `postgres` (`:5432`), `redis` (`:6379`), `backend` (`:8000`), `frontend` (`:3000` via Nginx), `chroma` (`:8001`), `prometheus` (`:9090`), `grafana` (`:3001`), and `mosquitto` (`:1883`, `:9001`).

```bash
cp .env.example .env
docker compose up -d --build
```

> [!NOTE]
> **Repository Config Notes:**
> - [`docker-compose.yml`](docker-compose.yml) mounts optional config files (`./database/init.sql`, `./monitoring/prometheus.yml`, `./monitoring/mosquitto.conf`, `./monitoring/grafana/*`) that should be provided locally before launching the full monitoring/MQTT profile, or run just the core services (`docker compose up -d postgres redis chroma backend frontend`) if you only need the app stack.
> - [`main.py`](main.py) passes `settings.ALLOWED_ORIGINS` into `CORSMiddleware`; make sure `ALLOWED_ORIGINS` is defined in `core/config.py` or your settings override before booting `main:app` in strict environments.

<a id="api-endpoints"></a>

## 🔌 FastAPI & WebSocket Surface (`main.py`)

| Method | Path | Handler | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | `health_check` | Lightweight liveness probe for container healthchecks |
| `GET` | `/api/system/health` | `get_system_health` | Aggregates agent & recovery health from `SelfHealingOrchestrator` |
| `POST` | `/api/code/generate` | `generate_code` | Executes the 5-step multi-agent workflow from `UserRequirements` |
| `POST` | `/api/code/validate` | `validate_code` | Dispatches `validate_code` directly to `ValidatorAgent` |
| `POST` | `/api/code/simulate` | `simulate_code` | Dispatches `simulate_code` directly to `SimulatorAgent` |
| `GET` | `/api/projects` | `get_projects` | Lists PLC projects |
| `GET` | `/api/projects/recent` | `get_recent_projects` | Returns the latest 5 projects for the dashboard |
| `GET` | `/api/workflows/stats` | `get_workflow_stats` | Returns total, successful, running, and failed workflow counts |
| `GET` | `/api/monitor/telemetry` | `get_telemetry_data` | Returns CPU, memory, and PLC cycle-time series (`time_range`) |
| `GET` | `/api/monitor/alerts` | `get_alerts` | Lists active runtime alerts |
| `GET` | `/api/agents` | `get_agents` | Reports registered agent status, heartbeats, and success rates |
| `WS` | `/ws` | `websocket_endpoint` | Bidirectional WebSocket channel with `broadcast_message()` fan-out |

<a id="configuration"></a>

## 🔬 Deep Dive, Testing & Configuration

<details>
<summary><b>🩹 Self-Healing Recovery &amp; Canary Deployment Policies (core/self_healing.py)</b></summary>

`SelfHealingOrchestrator` pairs `MonitorAgent` and `DebuggerAgent` with four automated recovery policies and two staged deployment pipelines:

- **Recovery Policies (`RecoveryPolicy`):**
  - `agent_failure_recovery`: Triggers on `agent_timeout`, `agent_error`, `agent_crash` → `RESTART_AGENT` (max 3 attempts, 60s cooldown)
  - `validation_failure_recovery`: Triggers on `validation_failed`, `syntax_error` → `PATCH_DEPLOYMENT` (max 2 attempts, 30s cooldown)
  - `critical_system_failure`: Triggers on `safety_fault`, `critical_error`, `system_crash` → `ROLLBACK_CODE` + `FAILOVER` (requires manual approval, 300s cooldown)
  - `performance_degradation`: Triggers on `high_cycle_time`, `memory_leak`, `cpu_overload` → `SCALE_RESOURCES` + `RESTART_AGENT` (max 2 attempts, 120s cooldown)
- **Deployment Policies (`DeploymentPolicy`):**
  - `standard_deployment`: `DEVELOPMENT` (5m) → `STAGING` (30m) → `PRODUCTION` (`auto_promote=True`, error rate `<= 0.01`, cycle time `<= 100ms`)
  - `safety_critical_deployment`: `DEVELOPMENT` (10m) → `STAGING` (1h) → `CANARY` (2h) → `PRODUCTION` (`auto_promote=False`, error rate `<= 0.001`, cycle time `<= 50ms`)

</details>

<details>
<summary><b>🗄️ Database Schema &amp; RAG Knowledge Base</b></summary>

**PostgreSQL / SQLAlchemy Models ([`database/models.py`](database/models.py)):** `Project`, `Requirement`, `TaskPlan`, `CodeVersion`, `ValidationResult`, `SimulationResult`, `WorkflowExecution`, `AgentTask`, `KnowledgeDocument`, `TelemetryData`, `DeploymentRecord`, `AuditLog`, and `SystemConfiguration` (managed via `DatabaseManager` and repository classes in [`database/repositories.py`](database/repositories.py)).

**ChromaDB RAG Pipeline ([`knowledge/rag_system.py`](knowledge/rag_system.py)):** Uses `HuggingFaceEmbeddings` (`sentence-transformers/all-MiniLM-L6-v2` on CPU) and `RecursiveCharacterTextSplitter` (`chunk_size=1000`, `chunk_overlap=200`) persisted under `knowledge/vectorstore` (`plc_knowledge` collection), auto-seeding sample IEC 61131-3 and Structured Text docs when `knowledge/data` is empty.

</details>

<details>
<summary><b>⚙️ Environment Variables Reference (.env.example &amp; core/config.py)</b></summary>

| Variable | Default / Example | Purpose |
| :--- | :--- | :--- |
| `OPENAI_API_KEY` | — | OpenAI API key for LangChain / LLM agents |
| `ANTHROPIC_API_KEY` | — | Anthropic API key for Claude-backed agent execution |
| `DATABASE_URL` | `postgresql://localhost:5432/plc_system` | SQLAlchemy relational database URL |
| `REDIS_URL` | `redis://localhost:6379` | Redis URL for caching and message queuing |
| `API_HOST` | `0.0.0.0` | FastAPI bind host (`core/config.py`) |
| `API_PORT` | `8000` | FastAPI HTTP port (`core/config.py`) |
| `LANGCHAIN_TRACING_V2` | `true` | Enables LangSmith tracing |
| `LANGCHAIN_API_KEY` | — | LangSmith API key |
| `LANGCHAIN_PROJECT` | `plc-agent-system` | LangSmith project name |
| `PROMETHEUS_PORT` | `9090` (`8000` in `.env.example`) | Prometheus metrics port |
| `MQTT_BROKER_HOST` | `localhost` | Eclipse Mosquitto broker host for PLC messaging |
| `MQTT_BROKER_PORT` | `1883` | MQTT broker port |
| `KAFKA_BOOTSTRAP_SERVERS` | `localhost:9092` | Kafka broker address for telemetry streaming |
| `JWT_SECRET_KEY` | `dev-secret-key` | JWT token signing secret |
| `API_SECRET_KEY` | `dev-api-secret` | API signing secret |
| `SECRET_KEY` | — | General backend secret passed by `docker-compose.yml` |
| `MAX_AGENT_ITERATIONS` | `10` | Maximum agent reasoning iterations (`core/config.py`) |
| `AGENT_TIMEOUT` | `300` | Per-agent execution timeout in seconds (`core/config.py`) |
| `DEBUG` | `false` (`true` in `.env.example`) | Enables SQL query logging & Uvicorn reload |
| `LOG_LEVEL` | `INFO` | Python logging verbosity |
| `ENVIRONMENT` | `development` | Runtime environment identifier |
| `REACT_APP_API_URL` | `http://localhost:8000` | Frontend Axios & WebSocket target URL (`frontend/src/services/api.ts`) |

</details>

<details>
<summary><b>🧪 Testing, Linting &amp; CI/CD Checks (.github/workflows/ci.yml)</b></summary>

```bash
# Backend checks
flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
mypy agents/ core/ models/ database/ --ignore-missing-imports
black --check --diff .
pytest tests/ -v --cov=. --cov-report=term-missing

# Frontend checks
cd frontend
npm run lint
npm run type-check
CI=true npm test -- --watchAll=false --passWithNoTests
npm run build
```

GitHub Actions workflows in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) also define Trivy filesystem scanning, Bandit static security checks, multi-stage Docker Hub builds, and staged deploy pipelines ([`release.yml`](.github/workflows/release.yml), [`security.yml`](.github/workflows/security.yml)).

</details>

<a id="repository-structure"></a>

## 📁 Repository Structure

<details>
<summary><b>🗂️ Expand Full Directory Tree</b></summary>

```text
iec-plc-copilot/
├── .env.example                 # Environment variable template
├── .eslintrc.js                 # ESLint configuration
├── .github/
│   ├── ISSUE_TEMPLATE/          # Bug report and feature request templates
│   └── workflows/               # ci.yml, release.yml, security.yml
├── Dockerfile                   # Python 3.11-slim FastAPI backend image (:8000)
├── docker-compose.yml           # 8-service stack (postgres, redis, backend, frontend, chroma, prometheus, grafana, mosquitto)
├── main.py                      # FastAPI application, lifespan setup, REST + WS routes
├── pyproject.toml               # PEP 621 project metadata, dependencies, black/mypy/pytest config
├── requirements.txt             # Pinned Python runtime & test dependencies
├── setup.py                     # Setuptools packaging configuration
├── agents/
│   ├── base_agent.py            # BaseAgent and LLMAgent abstractions
│   ├── retrieval_agent.py       # RAG knowledge retrieval agent
│   ├── planner_agent.py         # Task decomposition & planning agent
│   ├── generator_agent.py       # IEC 61131-3 ST code generator agent
│   ├── validator_agent.py       # 5-layer syntax/semantic/SIL validator agent
│   ├── debugger_agent.py        # Regex + safety auto-fix debugger agent
│   ├── simulator_agent.py       # Virtual I/O and fault-injection simulator agent
│   └── monitor_agent.py         # Telemetry threshold & alert rule monitor agent
├── core/
│   ├── config.py                # Pydantic BaseSettings configuration
│   ├── orchestrator.py          # 5-step WorkflowOrchestrator with Debugger fallback
│   └── self_healing.py          # SelfHealingOrchestrator, RecoveryPolicy, DeploymentPolicy
├── database/
│   ├── connection.py            # SQLAlchemy DatabaseManager with QueuePool
│   ├── models.py                # 13 SQLAlchemy ORM models
│   └── repositories.py          # Repository CRUD abstractions
├── knowledge/
│   └── rag_system.py            # ChromaDB + HuggingFace all-MiniLM-L6-v2 RAG system
├── models/
│   └── schemas.py               # Pydantic schemas and enums (AgentRole, PLCLanguage, etc.)
├── tests/
│   └── test_basic.py            # Pytest unit tests
└── frontend/
    ├── Dockerfile               # Node 18 build -> Nginx Alpine static server (:80)
    ├── nginx.conf               # SPA routing + /api/ and /ws reverse proxy
    ├── package.json             # React 18, MUI 5, Monaco Editor, Recharts, CRA scripts
    ├── tsconfig.json            # TypeScript compiler configuration
    ├── public/index.html        # CRA HTML template
    └── src/
        ├── App.tsx              # React Router routes (/, /editor, /projects, /monitor)
        ├── index.tsx            # Application bootstrap
        ├── components/          # CodeViewer.tsx, Navbar.tsx, WorkflowViewer.tsx
        ├── hooks/               # useWebSocket.ts
        ├── pages/               # Dashboard.tsx, CodeEditor.tsx, ProjectManager.tsx, SystemMonitor.tsx
        └── services/api.ts      # Axios REST client and WebSocket helper
```

</details>

---

<div align="center">

Built with **FastAPI**, **LangChain / LangGraph**, **ChromaDB**, and **React 18** • Licensed under [MIT](pyproject.toml)

</div>
