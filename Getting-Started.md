# Getting Started

This guide walks you through installing Mobilicustos, running your first scan, and understanding the results.

---

## Prerequisites

| Requirement | Minimum Version | Purpose |
|-------------|----------------|---------|
| **Docker** | 20.10+ | Container runtime |
| **Docker Compose** | 2.0+ | Service orchestration |
| **Git** | 2.30+ | Clone the repository |
| **8 GB RAM** | 16 GB recommended | Analyzer containers need memory |
| **20 GB Disk** | 50 GB recommended | Docker images + app storage |

### Optional (for Dynamic Analysis)

| Requirement | Purpose |
|-------------|---------|
| **Android device/emulator** | Runtime analysis target |
| **ADB** (on host) | Device communication |
| **Frida server** (on device) | Dynamic instrumentation |
| **Corellium account** | Cloud-based iOS device testing |

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Su1ph3r/Mobilicustos.git
cd Mobilicustos
```

### 2. Configure Environment

```bash
cp .env.example .env
```

Edit `.env` to customize credentials:

```env
# Database credentials (change for production)
POSTGRES_PASSWORD=your_secure_password
NEO4J_PASSWORD=your_secure_password

# API security
SECRET_KEY=generate_a_random_64_char_string

# Optional: Device access
ADB_HOST=host.docker.internal
CORELLIUM_API_KEY=your_api_key
```

### 3. Start All Services

```bash
docker compose up -d --build
```

This builds and starts 6 containers:
- `mobilicustos-postgres` — PostgreSQL 15.6 (port 5432)
- `mobilicustos-neo4j` — Neo4j 5.26 (ports 7474, 7687)
- `mobilicustos-redis` — Redis 7.4 (port 6379)
- `mobilicustos-api` — FastAPI backend (port 8000)
- `mobilicustos-frontend` — Vue.js + Nginx (port 3000)
- `mobilicustos-report-processor` — Finding normalizer

### 4. Verify Health

```bash
# Check all containers are running
docker compose ps

# Verify API health
curl http://localhost:8000/health
```

Expected response:
```json
{
  "status": "healthy",
  "services": {
    "database": "connected",
    "neo4j": "connected",
    "redis": "connected"
  }
}
```

### 5. Access the UI

Open **http://localhost:3000** in your browser.

---

## Quick Start Script

For a faster setup with test data:

```bash
./scripts/start-and-seed.sh
```

This script starts Docker Compose, waits for PostgreSQL to be ready, and seeds sample findings for testing the UI.

---

## Your First Scan

### Step 1: Upload an Application

1. Navigate to **Apps** in the sidebar
2. Click **Upload App**
3. Select an APK or IPA file (up to 500 MB for APK, 1 GB for IPA)
4. The platform automatically:
   - Extracts package metadata (name, version, permissions)
   - Detects the framework (Flutter, React Native, or Native)
   - Computes file hash (SHA-256)

### Step 2: Start a Scan

1. On the app detail page, click **New Scan**
2. Select scan type:
   - **Static** — Analyzes the binary without running it (fastest)
   - **Dynamic** — Runtime analysis with Frida hooks (requires connected device)
   - **Full** — Both static and dynamic analysis
3. Click **Start Scan**

### Step 3: Monitor Progress

The scan detail page shows real-time progress:
- Each analyzer status (pending, running, completed, failed)
- Finding count as they are discovered
- Estimated time remaining

### Step 4: Review Findings

Once complete, navigate to **Findings** to see results:
- **Severity filtering**: Critical, High, Medium, Low, Info
- **Category filtering**: Network Security, Data Protection, Cryptography, etc.
- **OWASP mapping**: MASVS category and MASTG test case
- **PoC evidence**: Verification commands, code snippets, and Frida scripts

### Step 5: Export Results

Export findings in multiple formats:
- **PDF** — Executive summary report
- **SARIF** — For CI/CD integration
- **CSV/JSON** — Raw data for custom analysis
- **Burp XML / HAR** — For penetration testers

---

## Useful Commands

### Service Management

```bash
# Start all services
docker compose up -d

# Stop all services
docker compose down

# Rebuild after code changes
docker compose up -d --build api

# View API logs
docker compose logs -f api

# View all logs
docker compose logs -f
```

### Database Operations

```bash
# Purge all findings and scans
docker exec mobilicustos-postgres psql -U mobilicustos -d mobilicustos \
  -c "DELETE FROM findings; DELETE FROM scans;"

# Full database reset
docker compose down -v  # Removes volumes
docker compose up -d    # Recreates from init.sql
```

### Cleanup

```bash
# Remove everything (containers, images, volumes)
./scripts/cleanup.sh --all

# Remove just containers and volumes
./scripts/cleanup.sh --containers --volumes

# Database-only reset (keep containers)
./scripts/cleanup.sh --db
```

---

## Troubleshooting

### Container won't start

```bash
# Check container logs
docker compose logs <service-name>

# Verify port availability
lsof -i :3000  # Frontend
lsof -i :8000  # API
lsof -i :5432  # PostgreSQL
```

### Database connection errors

```bash
# Verify PostgreSQL is healthy
docker exec mobilicustos-postgres pg_isready -U mobilicustos

# Check tables were created
docker exec mobilicustos-postgres psql -U mobilicustos -d mobilicustos \
  -c "SELECT count(*) FROM information_schema.tables WHERE table_schema='public';"
```

### Scan stuck at 0%

- Ensure the uploaded file is a valid APK/IPA (not a renamed ZIP)
- Check API logs: `docker compose logs -f api`
- Verify Docker socket is mounted: `docker exec mobilicustos-api docker ps`

### Dynamic analysis not working

- Ensure ADB server is running on the host: `adb devices`
- Verify Frida server is running on device: `frida-ps -U`
- Set up ADB forwarding: `adb forward tcp:27042 tcp:27042`

---

## Next Steps

- [[Analyzer Catalog]] — Learn what each analyzer checks
- [[API Reference]] — Integrate with your CI/CD pipeline
- [[Security Testing Guide]] — Full penetration testing workflows
- [[Configuration Reference]] — Tune performance and security settings
