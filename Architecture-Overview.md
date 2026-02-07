# Architecture Overview

Mobilicustos follows a microservices architecture orchestrated via Docker Compose. The platform separates concerns into distinct services: an API backend for business logic, a Vue.js frontend for the UI, a report processor for finding normalization, and on-demand analyzer containers for heavy computation.

---

## System Architecture

```
                                    ┌────────────────────────────────────┐
                                    │           Host Machine             │
                                    │                                    │
┌──────────┐   HTTP    ┌───────────┤──────────────────────────────────┐ │
│  Browser  │─────────▶│  Nginx    │        Docker Network            │ │
│           │  :3000   │  (frontend│   ┌─────────────────────────┐   │ │
└──────────┘           │  container)   │      FastAPI API        │   │ │
                       │  ─────────┤──▶│    (api container)      │   │ │
                       │  /api proxy   │    Port 8000            │   │ │
                       └───────────┤   └────────┬────────────────┘   │ │
                                   │            │                    │ │
                                   │   ┌────────▼────────┐          │ │
                                   │   │ Scan Orchestrator│          │ │
                                   │   │  ├─ Static       │          │ │
                                   │   │  ├─ Dynamic      │          │ │
                                   │   │  └─ Full         │          │ │
                                   │   └────────┬────────┘          │ │
                                   │            │                    │ │
                                   │   ┌────────▼────────┐          │ │
                                   │   │ Docker Executor  │──────────┤─┤──▶ Sibling
                                   │   │ (spawns tools)   │          │ │    Containers
                                   │   └─────────────────┘          │ │    (Blutter, jadx)
                                   │                                 │ │
                                   │   ┌──────────┐ ┌──────────┐    │ │
                                   │   │PostgreSQL│ │  Neo4j   │    │ │
                                   │   │  :5432   │ │ :7474    │    │ │
                                   │   │          │ │ :7687    │    │ │
                                   │   └──────────┘ └──────────┘    │ │
                                   │                                 │ │
                                   │   ┌──────────┐ ┌────────────┐  │ │
                                   │   │  Redis   │ │  Report    │  │ │
                                   │   │  :6379   │ │ Processor  │  │ │
                                   │   └──────────┘ └────────────┘  │ │
                                   └─────────────────────────────────┘ │
                                    │                                    │
                                    │  ┌──────────────┐  ┌───────────┐  │
                                    │  │ USB Devices   │  │ Corellium │  │
                                    │  │ (ADB/Frida)   │  │ (Cloud)   │  │
                                    │  └──────────────┘  └───────────┘  │
                                    └────────────────────────────────────┘
```

---

## Service Descriptions

### API Service (`mobilicustos-api`)

The core backend built with **FastAPI** (Python 3.11). Handles all business logic including:

- **31 Router modules** covering apps, scans, findings, devices, dynamic analysis, integrations, and admin
- **Scan Orchestrator** — Coordinates analyzer execution based on scan type (static/dynamic/full)
- **Docker Executor** — Spawns sibling containers for resource-intensive tools (Blutter, jadx)
- **28+ Analyzers** — Security analysis engines inheriting from `BaseAnalyzer`
- **Attack Path Engine** — Builds and queries Neo4j graphs for exploitability analysis
- **Finding Registry** — Singleton registry of pre-defined finding templates (YAML-based)

### Frontend Service (`mobilicustos-frontend`)

A **Vue 3 SPA** built with Vite, served by Nginx in production:

- **20 views** covering all platform features
- **Pinia stores** for state management (apps, scans, findings, devices)
- **PrimeVue 4** component library with Aura theme
- Nginx reverse-proxies `/api` requests to the API container

### Report Processor (`mobilicustos-report-processor`)

Long-running Python service that normalizes analyzer outputs:

- Watches the `reports/` directory for new analyzer JSON/YAML outputs
- Normalizes severity levels, generates deterministic finding IDs
- Maps findings to OWASP MASVS/MASTG categories
- Enriches remediation with platform-specific guidance
- Upserts normalized findings to PostgreSQL

### PostgreSQL (`mobilicustos-postgres`)

Primary relational database with 87 tables and 158 indexes:

- Core entities: `mobile_apps`, `scans`, `findings`, `secrets`, `devices`
- Dynamic analysis: `network_captures`, `runtime_events`, `fuzzing_sessions`
- Integrations: `burp_connections`, `siem_configs`, `issue_tracker_configs`
- Team management: `teams`, `workspaces`, `audit_log`
- Materialized views for dashboard aggregations

### Neo4j (`mobilicustos-neo4j`)

Graph database for attack path analysis:

- **Nodes**: Security findings (entry points, privilege escalation, data access)
- **Edges**: Exploitation relationships between findings
- **APOC plugin** for advanced path-finding algorithms
- Used by the Attack Path engine to compute shortest/critical paths to sensitive assets

### Redis (`mobilicustos-redis`)

Caching and message broker:

- Analyzer result caching
- Task queue infrastructure
- Real-time scan progress (pub/sub)

---

## Data Flow

### Scan Execution Flow

```
1. User uploads APK/IPA
   └─▶ POST /api/apps (file stored in uploads/)
       └─▶ Framework detection (Flutter, React Native, Native)

2. User triggers scan
   └─▶ POST /api/scans {app_id, scan_type}
       └─▶ Scan record created (status: pending)
           └─▶ BackgroundTask → ScanOrchestrator.run_scan()

3. Orchestrator selects analyzers
   ├─▶ Platform analyzers (android/ios)
   ├─▶ Cross-platform analyzers (if framework detected)
   └─▶ Dynamic analyzers (if scan_type is dynamic/full)

4. Each analyzer runs
   ├─▶ Extract app to temp directory
   ├─▶ Perform analysis (may spawn Docker containers)
   ├─▶ Return list[Finding] with PoC evidence
   └─▶ Clean up temp directory

5. Findings persisted
   ├─▶ PostgreSQL (findings table with OWASP/CWE mapping)
   ├─▶ Neo4j (attack path graph updated)
   └─▶ Scan status updated (completed/failed)

6. Report processor normalizes
   └─▶ Enriches remediation, calculates risk scores
```

### Request/Response Flow

```
Browser → Nginx (port 3000)
  ├─▶ Static assets → Serve from /usr/share/nginx/html
  └─▶ /api/* → Proxy to api:8000
       └─▶ FastAPI router → Service layer → Database
            └─▶ JSON response → Pinia store → Vue reactivity → UI update
```

---

## Key Design Patterns

### Analyzer Contract

All analyzers implement a uniform interface:

```python
class MyAnalyzer(BaseAnalyzer):
    name = "my_analyzer"
    description = "What this analyzer does"

    async def analyze(self, app: MobileApp) -> list[Finding]:
        findings = []
        # ... analysis logic ...
        findings.append(self.create_finding(
            app=app,
            title="Issue Found",
            severity="high",
            category="Network Security",
            description="Detailed description...",
            remediation="How to fix...",
        ))
        return findings
```

### Self-Extracting Pattern

```python
async def analyze(self, app: MobileApp) -> list[Finding]:
    temp_dir = tempfile.mkdtemp()
    try:
        with zipfile.ZipFile(app.file_path) as zf:
            zf.extractall(temp_dir)
        # ... analyze extracted files ...
    finally:
        shutil.rmtree(temp_dir, ignore_errors=True)
```

### Finding Deduplication

Findings use deterministic `canonical_id` (SHA256 hash of category + title + app_id + platform) to enable cross-tool deduplication. Multiple analyzers detecting the same issue are consolidated into a single finding with `tool_sources[]`.

### Sibling Container Execution

The API container spawns sibling (not nested) Docker containers via the mounted Docker socket. This enables isolated execution of resource-intensive tools like Blutter and jadx with configurable memory limits and timeouts.

---

## Directory Structure

```
mobilicustos/
├── api/                          # FastAPI backend
│   ├── Dockerfile                # API container build
│   ├── main.py                   # Application entry point (31 routers)
│   ├── config.py                 # Pydantic settings
│   ├── database.py               # SQLAlchemy session factory
│   ├── requirements.txt          # Python dependencies
│   ├── models/
│   │   ├── database.py           # ORM models
│   │   └── schemas.py            # Pydantic schemas
│   ├── routers/                  # 31 API router modules
│   ├── services/
│   │   ├── scan_orchestrator.py  # Scan execution
│   │   ├── docker_executor.py    # Container management
│   │   ├── framework_detector.py # Framework detection
│   │   ├── analyzers/            # 28+ security analyzers
│   │   │   ├── base_analyzer.py  # Base contract
│   │   │   └── ...
│   │   └── attack_paths/         # Neo4j engine
│   └── data/
│       ├── known_findings/       # Finding templates
│       └── frida_scripts/        # Built-in scripts
├── frontend/                     # Vue.js SPA
│   ├── Dockerfile                # Multi-stage (Node → Nginx)
│   ├── nginx.conf
│   └── src/
│       ├── router/index.ts       # 20 routes
│       ├── stores/               # Pinia stores
│       ├── services/api.ts       # 17 API modules
│       ├── views/                # 20 page components
│       ├── components/           # 10 reusable components
│       └── composables/          # Keyboard shortcuts, etc.
├── report-processor/             # Finding normalizer
├── tools/blutter/Dockerfile      # Flutter decompiler
├── scripts/                      # Utilities
├── docker-compose.yml            # Orchestration
├── init.sql                      # Database schema
└── .env.example                  # Config template
```
