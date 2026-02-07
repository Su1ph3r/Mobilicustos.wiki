# Infrastructure

Mobilicustos runs as a Docker Compose stack with 6 services, persistent volumes, and support for spawning on-demand analyzer containers.

---

## Docker Compose Services

```yaml
services:
  postgres:       # PostgreSQL 15.6-alpine (port 5432)
  neo4j:          # Neo4j 5.26-community (ports 7474, 7687)
  redis:          # Redis 7.4-alpine (port 6379)
  api:            # FastAPI backend (port 8000)
  frontend:       # Vue.js + Nginx (port 3000)
  report-processor: # Finding normalization service
```

### Service Details

| Service | Image | Port(s) | Health Check |
|---------|-------|---------|-------------|
| **postgres** | `postgres:15.6-alpine` | 5432 | `pg_isready` every 10s |
| **neo4j** | `neo4j:5.26-community` | 7474, 7687 | `neo4j status` every 10s |
| **redis** | `redis:7.4-alpine` | 6379 | `redis-cli ping` every 10s |
| **api** | Custom (Python 3.11-slim) | 8000 | — |
| **frontend** | Custom (Node → Nginx) | 3000 (→80) | — |
| **report-processor** | Custom (Python 3.11-slim) | — | — |

### Dependency Chain

```
postgres ─┬─▶ api ──▶ frontend
neo4j ────┤
redis ────┘
postgres ──▶ report-processor
```

All infrastructure services must be healthy before the API starts.

---

## Volumes

| Volume | Mount Point | Purpose |
|--------|-------------|---------|
| `postgres_data` | `/var/lib/postgresql/data` | PostgreSQL database files |
| `neo4j_data` | `/data` | Neo4j graph database |
| `redis_data` | `/data` | Redis persistence |
| `./api` | `/app/api:ro` | API source code (read-only) |
| `./uploads` | `/app/uploads` | Uploaded APK/IPA files |
| `./reports` | `/app/reports` | Generated analysis reports |
| `/tmp/mobilicustos_analyzer` | `/tmp/mobilicustos_analyzer` | Shared temp for analyzer containers |
| Docker socket | `/var/run/docker.sock` | Sibling container spawning |

---

## Dockerfiles

### API Dockerfile (`api/Dockerfile`)

**Base:** `python:3.11-slim`

**System packages:**
- `build-essential`, `libmagic1`, `libpq-dev` — Build tools and libraries
- `default-jdk-headless` — Required for apktool and Android SDK
- `curl`, `unzip`, `xz-utils` — Download and extraction tools

**Installed tools:**
| Tool | Version | Purpose |
|------|---------|---------|
| **apktool** | 2.9.3 | APK decompilation |
| **Android SDK** | Build tools 34.0.0 | zipalign, apksigner |
| **Docker CLI** | Latest | Spawn analyzer containers |
| **ADB** | Latest | Android device management |
| **Drozer agent** | Latest | Android security testing |

**Python packages (23):**
- FastAPI, Uvicorn, SQLAlchemy, asyncpg, Pydantic
- Frida (16.x), Drozer, Objection, Semgrep
- LIEF, Androguard, cryptography, python-magic
- Neo4j driver, Redis, httpx, Docker SDK
- fpdf2, croniter, aiofiles

**Entry point:** `uvicorn api.main:app --host 0.0.0.0 --port 8000`

### Frontend Dockerfile (`frontend/Dockerfile`)

**Multi-stage build:**

1. **Build stage** (Node 20-alpine)
   - `npm ci` — Install dependencies
   - `npm run build` — TypeScript check + Vite production build

2. **Production stage** (nginx:alpine)
   - Copy built files to `/usr/share/nginx/html`
   - Custom `nginx.conf` for SPA routing and API proxy

### Nginx Configuration

```nginx
server {
    listen 80;
    client_max_body_size 1g;    # 1GB upload limit
    gzip on;

    location /api {
        proxy_pass http://api:8000;
        proxy_read_timeout 300s;  # Long timeout for uploads
    }

    location / {
        root /usr/share/nginx/html;
        try_files $uri $uri/ /index.html;  # SPA fallback
    }
}
```

### Report Processor Dockerfile (`report-processor/Dockerfile`)

**Base:** `python:3.11-slim`  
**Dependencies:** psycopg2-binary, SQLAlchemy, Pydantic, PyYAML  
**Entry point:** `python -m src.processor`

### Blutter Dockerfile (`tools/blutter/Dockerfile`)

**Base:** `python:3.11-slim`  
**Purpose:** Flutter/Dart AOT decompilation  
**System packages:** git, cmake, ninja-build, libicu-dev, libcapstone-dev  
**Pre-downloaded Dart SDKs:** 3.3.0, 3.2.0, 3.1.0, 3.0.0, 2.19.0, 2.18.0, 2.17.0

---

## Networking

All services connect via the `mobilicustos` bridge network.

### Internal DNS

| Hostname | Service |
|----------|---------|
| `postgres` | PostgreSQL |
| `neo4j` | Neo4j |
| `redis` | Redis |
| `api` | FastAPI backend |

### External Access

| URL | Service |
|-----|---------|
| `http://localhost:3000` | Frontend (Nginx) |
| `http://localhost:8000` | API (direct) |
| `http://localhost:7474` | Neo4j Browser |
| `http://localhost:5432` | PostgreSQL (for tools) |
| `http://localhost:6379` | Redis (for tools) |

### Device Connectivity

The API connects to host-attached devices via `host.docker.internal`:

- **ADB:** `tcp:host.docker.internal:5037` — Connects to ADB server on host
- **Frida:** `host.docker.internal:27042` — TCP tunnel via `adb forward`

Setup on the host:
```bash
# Start ADB server
adb start-server

# Forward Frida port
adb forward tcp:27042 tcp:27042

# Verify device is visible
adb devices
```

---

## Sibling Container Architecture

The API spawns tool containers via the Docker socket:

```
┌─────────────────────────────────────────┐
│              Host Docker                │
│                                         │
│  ┌──────────┐    ┌──────────────┐       │
│  │   API     │───▶│ Docker Socket│       │
│  │ Container │    └──────┬───────┘       │
│  └──────────┘           │               │
│       │                 │ spawns        │
│       │                 ▼               │
│       │    ┌───────────────────┐        │
│       │    │ Blutter Container │        │
│       │    │ (flutter analysis)│        │
│       │    └───────────────────┘        │
│       │                                 │
│       │    ┌───────────────────┐        │
│       │    │ jadx Container    │        │
│       │    │ (java decompile)  │        │
│       │    └───────────────────┘        │
│       │                                 │
│  /tmp/mobilicustos_analyzer (shared)    │
│       └────────── shared volume ────────┤
└─────────────────────────────────────────┘
```

**Docker Executor** (`api/services/docker_executor.py`):
- Spawns containers on the **same Docker daemon** (sibling, not nested)
- Shares files via `/tmp/mobilicustos_analyzer` (same path on host and in containers)
- Enforces resource limits:
  - Default memory: 4 GB
  - Default timeout: 3600 seconds
- Auto-removes containers after completion
- Streams container logs for progress reporting

---

## Scripts

### start-and-seed.sh

Quick start with sample data:
```bash
./scripts/start-and-seed.sh
```

### cleanup.sh

Comprehensive cleanup with granular options:

| Flag | Action |
|------|--------|
| `--all` | Remove everything |
| `--containers` | Stop and remove containers |
| `--images` | Remove Docker images |
| `--volumes` | Remove volumes + clean uploads/reports |
| `--db` | Reset PostgreSQL, flush Redis, clear Neo4j |
| `--networks` | Remove Docker networks |
| `--force` | Skip confirmation prompts |

---

## Production Considerations

### Security
- Change all default passwords in `.env`
- Restrict CORS origins (currently allows all for development)
- Configure JWT secret key
- Limit Docker socket access
- Use TLS for Neo4j bolt connections

### Performance
- Increase PostgreSQL `shared_buffers` and `work_mem`
- Configure Redis `maxmemory` and eviction policy
- Set appropriate Docker memory limits for analyzer containers
- Consider adding a reverse proxy with rate limiting

### Monitoring
- PostgreSQL: `pg_stat_statements` for query analysis
- Neo4j: Built-in metrics at `http://localhost:7474`
- Redis: `INFO` command for memory and connection stats
- API: FastAPI's built-in `/docs` for endpoint testing

### Backup
```bash
# PostgreSQL backup
docker exec mobilicustos-postgres pg_dump -U mobilicustos mobilicustos > backup.sql

# Neo4j backup
docker exec mobilicustos-neo4j neo4j-admin database dump neo4j > neo4j-backup.dump

# Redis backup
docker exec mobilicustos-redis redis-cli BGSAVE
docker cp mobilicustos-redis:/data/dump.rdb ./redis-backup.rdb
```
