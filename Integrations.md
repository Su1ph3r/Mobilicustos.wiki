# Integrations

Mobilicustos integrates with industry-standard security tools, CI/CD platforms, and notification systems.

---

## Burp Suite

Full integration with Burp Suite Professional/Enterprise for web-layer testing of mobile application backends.

### Connection Setup

```json
POST /api/burp/connections
{
  "name": "Burp Enterprise",
  "url": "https://burp.example.com",
  "api_key": "your_burp_api_key"
}
```

### Capabilities

| Feature | Description |
|---------|-------------|
| **Connection Management** | Create, test, and manage Burp connections |
| **Active Scanning** | Trigger Burp scans against discovered API endpoints |
| **Proxy History Import** | Import captured traffic into Mobilicustos |
| **Issue Import** | Map Burp findings to Mobilicustos format |
| **Configuration Sync** | Share scan configurations |

### Workflow

1. Connect to Burp Suite instance
2. Run Mobilicustos scan to discover API endpoints
3. Export endpoints to Burp (or trigger Burp scan directly)
4. Import Burp results back into Mobilicustos
5. Unified finding view with both mobile and web-layer findings

### Export Formats

| Format | Endpoint | Use Case |
|--------|----------|----------|
| Burp XML | `GET /api/scans/{id}/export/burp` | Import into Burp Suite |
| HAR | `GET /api/scans/{id}/export/har` | HTTP Archive for any proxy tool |

---

## SIEM/SOAR

Export security findings to SIEM (Security Information and Event Management) and SOAR platforms.

### Supported Platforms

| Platform | Protocol | Description |
|----------|----------|-------------|
| **Splunk** | HEC (HTTP Event Collector) | Forward findings as events |
| **Elastic** | Elasticsearch API | Index findings for analysis |
| **Microsoft Sentinel** | Log Analytics API | Azure SIEM integration |
| **IBM QRadar** | Syslog / REST API | IBM security platform |

### Configuration

```json
POST /api/siem/configs
{
  "platform": "splunk",
  "name": "Production Splunk",
  "url": "https://splunk.example.com:8088",
  "api_key": "your_hec_token",
  "index": "mobilicustos",
  "enabled": true
}
```

### Exported Data

Each finding export includes:
- Finding title, description, severity
- OWASP MASVS/MASTG classification
- CWE ID and CVSS score
- Affected app metadata (package name, platform, version)
- Timestamp and discovery context

---

## Issue Trackers

Create and track remediation tasks in your issue tracking system.

### Supported Platforms

| Platform | Integration Type |
|----------|-----------------|
| **Jira** | REST API v3 |
| **GitHub Issues** | GitHub API |
| **GitLab Issues** | GitLab API |
| **Azure DevOps** | Work Items API |

### Configuration

```json
POST /api/issue-tracker/configs
{
  "platform": "jira",
  "name": "Security Jira",
  "url": "https://company.atlassian.net",
  "api_key": "your_jira_api_token",
  "project_key": "SEC",
  "default_issue_type": "Bug"
}
```

### Finding → Issue Mapping

When creating an issue from a finding:
- **Title**: Finding title
- **Description**: Finding description + remediation + PoC evidence
- **Priority**: Mapped from severity (Critical→P1, High→P2, Medium→P3, Low→P4)
- **Labels**: OWASP category, CWE ID, platform
- **Custom fields**: Configurable per project

---

## Webhooks

Event-driven notifications for scan completion, finding discovery, and status changes.

### Configuration

```json
POST /api/webhooks
{
  "name": "Slack Notifications",
  "url": "https://hooks.slack.com/services/...",
  "events": ["scan.completed", "finding.critical"],
  "secret": "webhook_signing_secret",
  "enabled": true
}
```

### Supported Events

| Event | Trigger |
|-------|---------|
| `scan.started` | New scan begins |
| `scan.completed` | Scan finishes successfully |
| `scan.failed` | Scan encounters an error |
| `finding.new` | New finding discovered |
| `finding.critical` | Critical severity finding |
| `finding.status_changed` | Finding status updated |
| `app.uploaded` | New app uploaded |

### Payload Format

```json
{
  "event": "scan.completed",
  "timestamp": "2025-01-15T10:30:00Z",
  "data": {
    "scan_id": "uuid",
    "app_id": "uuid",
    "app_name": "com.example.app",
    "scan_type": "static",
    "findings": {
      "critical": 2,
      "high": 5,
      "medium": 12,
      "low": 8,
      "info": 15
    }
  }
}
```

### Delivery Tracking

Monitor webhook delivery status:

```
GET /api/webhooks/{id}/deliveries
```

Returns delivery history with status codes, response times, and retry information.

---

## App Store Monitoring

Connect to Google Play and Apple App Store for automated app monitoring.

### Capabilities

| Feature | Description |
|---------|-------------|
| **App tracking** | Monitor specific apps for new versions |
| **Auto-download** | Download new versions automatically |
| **Auto-scan** | Trigger scans when new versions are detected |
| **Version comparison** | Compare findings between versions |

---

## Scheduled Scans

Automate recurring security scans using cron expressions.

### Configuration

```json
POST /api/scheduled-scans
{
  "app_id": "uuid",
  "scan_type": "static",
  "schedule": "0 2 * * 1",
  "enabled": true,
  "name": "Weekly Monday 2AM scan"
}
```

### Cron Format

```
┌───────── minute (0-59)
│ ┌───────── hour (0-23)
│ │ ┌───────── day of month (1-31)
│ │ │ ┌───────── month (1-12)
│ │ │ │ ┌───────── day of week (0-7, 0/7=Sunday)
│ │ │ │ │
* * * * *
```

Common schedules:
- `0 2 * * *` — Daily at 2 AM
- `0 2 * * 1` — Weekly on Monday at 2 AM
- `0 0 1 * *` — Monthly on the 1st at midnight

---

## Export Formats

### Available Formats

| Format | Content-Type | Use Case |
|--------|-------------|----------|
| **CSV** | `text/csv` | Spreadsheet analysis, reporting |
| **JSON** | `application/json` | Programmatic access, automation |
| **HTML** | `text/html` | Readable report for stakeholders |
| **PDF** | `application/pdf` | Executive summary, compliance |
| **SARIF** | `application/json` | CI/CD integration (GitHub, Azure DevOps) |
| **Burp XML** | `application/xml` | Burp Suite import |
| **HAR** | `application/json` | HTTP Archive for proxy tools |

### Export Endpoints

```
GET /api/exports/{app_id}/csv
GET /api/exports/{app_id}/json
GET /api/exports/{app_id}/html
GET /api/exports/{app_id}/pdf
GET /api/exports/{app_id}/sarif
GET /api/scans/{scan_id}/export/burp
GET /api/scans/{scan_id}/export/har
```

### SARIF Integration

SARIF (Static Analysis Results Interchange Format) exports enable integration with:
- **GitHub Code Scanning** — Upload via `github/codeql-action/upload-sarif`
- **Azure DevOps** — Built-in SARIF viewer
- **VS Code** — SARIF Viewer extension
- **SonarQube** — Import via plugin

---

## CI/CD Integration

### GitHub Actions Example

```yaml
name: Mobile Security Scan
on:
  push:
    paths:
      - 'android/app/build/**/*.apk'

jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - name: Upload APK
        run: |
          APP_ID=$(curl -s -F "file=@app-release.apk" \
            http://mobilicustos:8000/api/apps | jq -r '.app_id')
          echo "APP_ID=$APP_ID" >> $GITHUB_ENV

      - name: Start Scan
        run: |
          SCAN_ID=$(curl -s -X POST \
            -H "Content-Type: application/json" \
            -d '{"app_id": "${{ env.APP_ID }}", "scan_type": "static"}' \
            http://mobilicustos:8000/api/scans | jq -r '.scan_id')
          echo "SCAN_ID=$SCAN_ID" >> $GITHUB_ENV

      - name: Wait for completion
        run: |
          while true; do
            STATUS=$(curl -s http://mobilicustos:8000/api/scans/${{ env.SCAN_ID }} \
              | jq -r '.status')
            [ "$STATUS" = "completed" ] && break
            sleep 30
          done

      - name: Export SARIF
        run: |
          curl -s http://mobilicustos:8000/api/exports/${{ env.APP_ID }}/sarif \
            > results.sarif

      - name: Upload to GitHub Security
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: results.sarif
```
