# Database Schema

Mobilicustos uses three database systems: PostgreSQL for relational data, Neo4j for attack path graphs, and Redis for caching.

---

## PostgreSQL

**Version:** 15.6-alpine  
**Extensions:** `uuid-ossp` (UUID generation), `pg_trgm` (trigram text search)  
**Schema:** Defined in `init.sql` — 87 tables, 158 indexes, 3 views

---

## Core Entity Relationships

```
MobileApp (1) ──────── (N) Scan
    │                       │
    │                       └── (N) Finding
    │
    ├── (N) Secret
    ├── (N) MLModel
    ├── (N) Dependency
    ├── (N) PrivacyTracker
    └── (N) APIEndpoint

Device (standalone)
FridaScript (standalone)
BypassResult ──── MobileApp + Device
AttackPath ──── MobileApp (+ Neo4j reference)
```

---

## Core Tables

### mobile_apps

The root entity for all analysis data.

| Column | Type | Description |
|--------|------|-------------|
| `app_id` | `VARCHAR(256)` PK | Unique application identifier |
| `package_name` | `VARCHAR(512)` | Package name (e.g., com.example.app) |
| `app_name` | `VARCHAR(512)` | Display name |
| `version_name` | `VARCHAR(64)` | Version string (e.g., "1.2.3") |
| `version_code` | `INTEGER` | Numeric version code |
| `platform` | `VARCHAR(16)` | "android" or "ios" |
| `file_path` | `VARCHAR(1024)` | Path to uploaded APK/IPA |
| `file_hash_sha256` | `VARCHAR(64)` | SHA-256 hash of the binary |
| `file_size_bytes` | `INTEGER` | File size |
| `framework` | `VARCHAR(64)` | Detected framework (native/flutter/react_native/etc.) |
| `framework_version` | `VARCHAR(64)` | Framework version if detected |
| `framework_details` | `JSONB` | Framework-specific metadata |
| `signing_info` | `JSONB` | Certificate/signing information |
| `min_sdk_version` | `INTEGER` | Android minSdkVersion |
| `target_sdk_version` | `INTEGER` | Android targetSdkVersion |
| `min_ios_version` | `VARCHAR(16)` | iOS minimum deployment target |
| `status` | `VARCHAR(32)` | pending, analyzing, completed, failed |
| `upload_date` | `TIMESTAMP` | When the app was uploaded |
| `last_analyzed` | `TIMESTAMP` | Last scan completion time |
| `app_metadata` | `JSONB` | Additional metadata |

### scans

Records of security analysis runs.

| Column | Type | Description |
|--------|------|-------------|
| `scan_id` | `UUID` PK | Unique scan identifier |
| `app_id` | `VARCHAR(256)` FK | Associated application |
| `scan_type` | `VARCHAR(16)` | static, dynamic, full |
| `status` | `VARCHAR(32)` | pending, running, completed, failed, cancelled |
| `progress` | `INTEGER` | Completion percentage (0-100) |
| `findings_summary` | `JSONB` | Aggregated counts by severity |
| `analyzer_results` | `JSONB` | Per-analyzer status and duration |
| `started_at` | `TIMESTAMP` | Scan start time |
| `completed_at` | `TIMESTAMP` | Scan completion time |
| `error_message` | `TEXT` | Error details if failed |
| `created_at` | `TIMESTAMP` | Record creation time |

### findings

Security vulnerabilities discovered by analyzers.

| Column | Type | Description |
|--------|------|-------------|
| `finding_id` | `UUID` PK | Unique finding identifier |
| `canonical_id` | `VARCHAR(64)` | Deterministic deduplication hash |
| `app_id` | `VARCHAR(256)` FK | Associated application |
| `scan_id` | `UUID` FK | Associated scan |
| `title` | `VARCHAR(512)` | Finding title |
| `description` | `TEXT` | Detailed description |
| `severity` | `VARCHAR(16)` | critical, high, medium, low, info |
| `category` | `VARCHAR(128)` | Finding category |
| `status` | `VARCHAR(32)` | open, confirmed, false_positive, accepted_risk, remediated |
| `tool` | `VARCHAR(64)` | Analyzer that produced this finding |
| `tool_sources` | `JSONB` | All tools that detected this issue |
| `platform` | `VARCHAR(16)` | android, ios |
| `impact` | `TEXT` | Business impact description |
| `remediation` | `TEXT` | How to fix |
| `remediation_commands` | `JSONB` | Structured fix commands |
| `remediation_code` | `JSONB` | Code fix examples |
| `remediation_resources` | `JSONB` | Reference links |
| `file_path` | `VARCHAR(1024)` | Affected file |
| `line_number` | `INTEGER` | Affected line |
| `code_snippet` | `TEXT` | Relevant code |
| `cwe_id` | `VARCHAR(16)` | CWE identifier (e.g., "CWE-489") |
| `cvss_score` | `NUMERIC(3,1)` | CVSS score |
| `cvss_vector` | `VARCHAR(128)` | CVSS vector string |
| `owasp_masvs_category` | `VARCHAR(64)` | MASVS category |
| `owasp_mastg_test` | `VARCHAR(64)` | MASTG test reference |
| `poc_evidence` | `JSONB` | PoC data (screenshots, logs) |
| `poc_verification_commands` | `JSONB` | Commands to verify the finding |
| `poc_frida_script` | `TEXT` | Frida script for verification |
| `confidence` | `VARCHAR(16)` | Confidence level |
| `false_positive_reason` | `TEXT` | Reason if marked FP |
| `created_at` | `TIMESTAMP` | Discovery time |
| `updated_at` | `TIMESTAMP` | Last update time |

---

## Dynamic Analysis Tables

### devices

| Column | Type | Description |
|--------|------|-------------|
| `device_id` | `UUID` PK | Device identifier |
| `name` | `VARCHAR(256)` | Device name/model |
| `device_type` | `VARCHAR(32)` | physical, emulator, corellium |
| `platform` | `VARCHAR(16)` | android, ios |
| `os_version` | `VARCHAR(32)` | OS version |
| `serial` | `VARCHAR(128)` | Device serial/UDID |
| `status` | `VARCHAR(32)` | connected, disconnected, busy |
| `frida_version` | `VARCHAR(32)` | Installed Frida version |
| `capabilities` | `JSONB` | Device capabilities |

### frida_scripts

| Column | Type | Description |
|--------|------|-------------|
| `script_id` | `UUID` PK | Script identifier |
| `name` | `VARCHAR(256)` | Script name |
| `description` | `TEXT` | What the script does |
| `category` | `VARCHAR(64)` | Category (bypass, monitor, exploit) |
| `script_content` | `TEXT` | JavaScript source code |
| `platform` | `VARCHAR(16)` | Target platform |
| `is_builtin` | `BOOLEAN` | Whether it's a seed script |
| `created_at` | `TIMESTAMP` | Creation time |

**Built-in Scripts (10):** SSL pinning bypass, root detection bypass, anti-Frida bypass, jailbreak detection bypass, biometric bypass, crypto monitor, network monitor, clipboard monitor, screenshot prevention bypass, debugger detection bypass.

### bypass_results

Records of protection detection and bypass attempts.

### network_captures / network_requests

Proxy traffic captured during dynamic analysis.

### runtime_events

File access, network calls, and syscalls captured via Frida hooks.

### fuzzing_sessions

Input and intent fuzzing results.

### screenshots

Device screenshots with optional PII detection.

---

## Analysis Result Tables

| Table | Purpose |
|-------|---------|
| `secrets` | Detected API keys, tokens, credentials |
| `ml_models` | Extracted TFLite/CoreML/ONNX models |
| `dependencies` | Package dependencies with CVE mapping |
| `privacy_trackers` | Analytics/advertising SDK detections |
| `api_endpoints` | Discovered REST/GraphQL/gRPC endpoints |
| `binary_protections` | Obfuscation, RASP, integrity check status |
| `crypto_operations` | Cryptographic API usage audit |
| `ipc_components` | Exported Activities/Services/Receivers/Providers |
| `secure_storage_analysis` | Keystore/Keychain/SharedPreferences assessment |
| `webview_analysis` | JavaScript interface security |

---

## Integration Tables

### Burp Suite

| Table | Purpose |
|-------|---------|
| `burp_connections` | Burp Suite Enterprise connections |
| `burp_scan_tasks` | Active/completed Burp scans |
| `burp_issues` | Imported Burp findings |
| `burp_proxy_history` | Imported proxy traffic |

### SIEM/SOAR

| Table | Purpose |
|-------|---------|
| `siem_configs` | Splunk/Elastic/Sentinel/QRadar connections |
| `siem_exports` | Export history and status |

### Issue Trackers

| Table | Purpose |
|-------|---------|
| `issue_tracker_configs` | Jira/GitHub/GitLab/Azure DevOps |

### Automation

| Table | Purpose |
|-------|---------|
| `scheduled_scans` | Cron-based scan schedules |
| `webhooks` | Event notification endpoints |
| `app_store_connections` | Google Play/App Store monitoring |
| `corellium_instances` | Virtual device management |

---

## Team & Workflow Tables

| Table | Purpose |
|-------|---------|
| `teams` | Team definitions |
| `team_members` | Team membership |
| `workspaces` | Multi-tenant workspaces |
| `finding_comments` | Discussion on findings |
| `finding_assignments` | Finding ownership |
| `finding_history` | Status change audit trail |
| `audit_log` | Platform-wide security events |
| `user_preferences` | UI settings (dark mode, vim mode) |

---

## Views

### v_app_findings_summary

Aggregates finding counts by severity for each app.

### v_masvs_compliance

OWASP MASVS compliance dashboard showing pass/fail per category per app.

### v_recent_scans

Latest scans joined with app metadata for the dashboard.

---

## Key Indexes

| Index | Table | Columns | Purpose |
|-------|-------|---------|---------|
| Composite | findings | `(app_id, status)` | Finding list filtering |
| Composite | findings | `(scan_id, severity)` | Scan result sorting |
| GIN trigram | findings | `title` | Fuzzy text search |
| B-tree | findings | `severity` | Severity filtering |
| B-tree | findings | `category` | Category filtering |
| B-tree | findings | `tool` | Analyzer filtering |
| B-tree | findings | `owasp_masvs_category` | MASVS filtering |
| B-tree | findings | `cwe_id` | CWE filtering |
| B-tree | scans | `app_id` | App-scan lookup |
| B-tree | scans | `status` | Status filtering |
| B-tree | mobile_apps | `platform` | Platform filtering |
| B-tree | mobile_apps | `framework` | Framework filtering |

---

## Neo4j Graph Model

**Purpose:** Attack path analysis and exploitability assessment.

### Node Types

| Label | Properties | Description |
|-------|-----------|-------------|
| `Finding` | finding_id, title, severity, category | Security vulnerability |
| `Target` | name, type, sensitivity | Sensitive asset (user data, credentials, API keys) |
| `EntryPoint` | finding_id, attack_surface | Initial attack vector |

### Relationship Types

| Type | From → To | Description |
|------|----------|-------------|
| `ENABLES` | Finding → Finding | One vuln enables exploitation of another |
| `ACCESSES` | Finding → Target | Vuln provides access to sensitive data |
| `LEADS_TO` | EntryPoint → Finding | Entry point leads to exploitable vuln |

### Example Query

```cypher
// Find shortest attack path to user credentials
MATCH path = shortestPath(
  (entry:EntryPoint)-[:LEADS_TO|ENABLES*]->(target:Target {type: 'credentials'})
)
RETURN path
ORDER BY length(path)
LIMIT 5
```

---

## Redis Usage

| Key Pattern | Purpose |
|-------------|---------|
| `scan:progress:{scan_id}` | Real-time scan progress |
| `analyzer:cache:{hash}` | Cached analyzer results |
| `rate_limit:{endpoint}:{ip}` | API rate limiting |
| `session:{token}` | User session data |
