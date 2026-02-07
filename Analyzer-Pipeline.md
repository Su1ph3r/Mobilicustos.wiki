# Analyzer Pipeline

The analyzer pipeline is the core engine of Mobilicustos. It orchestrates the execution of 28+ security analyzers against uploaded mobile applications, collecting findings with OWASP MASVS/MASTG mapping and PoC evidence.

---

## Pipeline Architecture

```
POST /api/scans {app_id, scan_type}
         │
         ▼
┌─────────────────────────┐
│    ScanOrchestrator      │  (api/services/scan_orchestrator.py)
│                         │
│  1. Load app metadata   │
│  2. Detect framework    │
│  3. Select analyzers    │
│  4. Execute pipeline    │
│  5. Persist findings    │
│  6. Update scan status  │
└────────────┬────────────┘
             │
    ┌────────┼─────────────────────┐
    │        │                     │
    ▼        ▼                     ▼
┌────────┐ ┌─────────────┐  ┌──────────┐
│Platform│ │Cross-Platform│  │ Dynamic  │
│Analyzers│ │  Analyzers  │  │Analyzers │
│(21-26) │ │ (up to 3)   │  │  (2)     │
└────────┘ └─────────────┘  └──────────┘
```

---

## Scan Types

| Type | Analyzers Run | Requirements |
|------|--------------|--------------|
| **static** | Platform + Cross-platform analyzers | None (binary analysis only) |
| **dynamic** | Runtime + Network analyzers | Connected device with Frida |
| **full** | All analyzers (static + dynamic) | Connected device with Frida |

---

## Analyzer Selection

The orchestrator selects analyzers based on the app's **platform** and **framework**:

### Android Static Analyzers (26)

```python
"android": [
    "manifest_analyzer",              # AndroidManifest.xml security
    "dex_analyzer",                   # DEX bytecode analysis
    "network_security_config_analyzer", # network_security_config.xml
    "native_lib_analyzer",            # Native .so library analysis
    "resource_analyzer",              # Resource file security
    "secret_scanner",                 # Hardcoded secrets/credentials
    "ssl_pinning_analyzer",           # Certificate pinning detection
    "code_quality_analyzer",          # Code anti-patterns
    "firebase_analyzer",              # Firebase misconfigurations
    "authentication_analyzer",        # Auth flow vulnerabilities
    "data_leakage_analyzer",          # Data leakage patterns
    "api_endpoint_extractor",         # REST/GraphQL endpoint discovery
    "binary_protection_analyzer",     # Obfuscation, RASP, integrity
    "crypto_auditor",                 # Weak cryptography detection
    "dependency_analyzer",            # Vulnerable dependencies (CVEs)
    "ipc_scanner",                    # Exported component security
    "privacy_analyzer",               # Analytics/tracker SDK detection
    "secure_storage_analyzer",        # Keystore/SharedPreferences
    "webview_auditor",                # WebView JS interface risks
    "obfuscation_analyzer",           # ProGuard/R8/DexGuard detection
    "deeplink_analyzer",              # Deep link/URL scheme validation
    "backup_analyzer",                # Backup configuration issues
    "component_security_analyzer",    # Activity/Service/Receiver
    "logging_analyzer",               # Excessive logging detection
    "permissions_analyzer",           # Dangerous permission analysis
    "semgrep_analyzer",               # SAST using Semgrep rules
]
```

### iOS Static Analyzers (14)

```python
"ios": [
    "plist_analyzer",                 # Info.plist security analysis
    "ios_binary_analyzer",            # Mach-O binary analysis
    "entitlements_analyzer",          # Entitlements and capabilities
    "secret_scanner",                 # Hardcoded secrets
    "ssl_pinning_analyzer",           # Certificate pinning
    "code_quality_analyzer",          # Code anti-patterns
    "firebase_analyzer",              # Firebase issues
    "authentication_analyzer",        # Auth vulnerabilities
    "data_leakage_analyzer",          # Data leakage
    "api_endpoint_extractor",         # API endpoint discovery
    "crypto_auditor",                 # Weak cryptography
    "dependency_analyzer",            # Vulnerable dependencies
    "privacy_analyzer",               # Privacy trackers
    "semgrep_analyzer",               # SAST rules
]
```

### Cross-Platform Analyzers (3)

Only run when the framework is detected:

```python
"cross_platform": [
    "flutter_analyzer",       # Flutter apps (uses Blutter decompiler)
    "react_native_analyzer",  # React Native apps (uses hermes-dec)
    "ml_model_analyzer",      # TFLite/CoreML/ONNX model security
]
```

### Dynamic Analyzers (2)

Only run for `dynamic` or `full` scan types:

- **runtime_analyzer** — Frida-based runtime hooking (storage, crypto, logging, bypass detection)
- **network_analyzer** — Network traffic interception + Drozer IPC testing

---

## Execution Flow

### 1. Scan Creation

```
POST /api/scans
{
  "app_id": "uuid",
  "scan_type": "static|dynamic|full"
}
```

Creates a `Scan` record with `status=pending` and launches a `BackgroundTask`.

### 2. Orchestrator Initialization

The orchestrator:
1. Creates a dedicated database session (separate from the HTTP request)
2. Loads the `MobileApp` record with metadata
3. Creates a shared temp directory for extraction

### 3. Analyzer Execution

Each analyzer runs sequentially:

```
For each analyzer in selected_analyzers:
  1. Import analyzer class (lazy import)
  2. Instantiate analyzer
  3. Call analyzer.analyze(app) → list[Finding]
  4. Persist findings to database
  5. Update scan progress (% complete)
  6. Log analyzer duration and finding count
```

**Lazy imports** prevent loading all 28+ analyzers at startup — only the selected ones are imported.

### 4. Docker Executor

Some analyzers delegate heavy work to Docker containers:

```python
# DockerExecutor spawns sibling containers
executor = DockerExecutor()
result = await executor.run(
    image="mobilicustos-blutter",
    command=["python", "blutter.py", "/input/libapp.so"],
    volumes={temp_path: {"bind": "/input", "mode": "ro"}},
    timeout=3600,
    mem_limit="4g",
)
```

The Docker Executor:
- Uses the Docker socket mounted at `/var/run/docker.sock`
- Spawns **sibling containers** (same Docker daemon, not nested)
- Shares files via `/tmp/mobilicustos_analyzer` (same path on host and in containers)
- Enforces resource limits (default: 4 GB memory, 3600s timeout)
- Streams container logs for progress reporting
- Auto-removes containers after completion

### 5. Finding Persistence

Each `Finding` is created via `BaseAnalyzer.create_finding()`:

```python
finding = self.create_finding(
    app=app,
    title="Debuggable Application",
    severity="high",
    category="Configuration",
    description="The application has android:debuggable=true...",
    remediation="Set android:debuggable to false in release builds...",
    file_path="AndroidManifest.xml",
    line_number=15,
    code_snippet='android:debuggable="true"',
    cwe_id="CWE-489",
    owasp_masvs_category="MASVS-RESILIENCE-4",
    poc_verification_commands=["adb shell getprop ro.debuggable"],
    poc_frida_script="Java.perform(function() { ... });",
    remediation_commands=[{"platform": "android", "command": "..."}],
)
```

Findings include:
- **Severity** with auto-mapped CVSS score (critical=9.0-10.0, high=7.0-8.9, etc.)
- **OWASP MASVS** category and MASTG test case reference
- **CWE ID** for industry-standard vulnerability classification
- **PoC evidence**: verification commands, Frida scripts, code snippets
- **Remediation**: structured commands, code examples, and reference resources
- **Deterministic canonical_id** for cross-scan deduplication

### 6. Scan Completion

After all analyzers complete:
1. Scan status updated to `completed` (or `failed` if errors occurred)
2. Finding summary counts stored on the scan record
3. Attack path graph updated in Neo4j
4. Temp directory cleaned up

---

## BaseAnalyzer Contract

**File:** `api/services/analyzers/base_analyzer.py`

Every analyzer inherits from `BaseAnalyzer` and must implement:

```python
async def analyze(self, app: MobileApp) -> list[Finding]
```

### Helper Methods

| Method | Purpose |
|--------|---------|
| `create_finding()` | Factory for creating Finding ORM objects with auto-generated IDs |
| `result_to_finding()` | Converts AnalyzerResult dataclass to Finding |
| `create_finding_from_known()` | Uses pre-defined templates from the FindingRegistry |
| `_generate_canonical_id()` | Generates stable IDs for deduplication |

### Finding Registry

Pre-defined finding templates are stored as YAML files in `api/data/known_findings/`. The `FindingRegistry` singleton loads these at startup and provides lookup by ID, platform, or category.

---

## Framework Detection

**File:** `api/services/framework_detector.py`

Before running analyzers, the platform detects the app's framework:

### Android Detection

| Framework | Indicators |
|-----------|-----------|
| **Flutter** | `libflutter.so`, `flutter_assets/`, `libapp.so` (AOT) |
| **React Native** | `index.android.bundle`, `libreactnativejni.so`, `libhermes.so` |
| **Xamarin** | `libmonodroid.so`, `Mono.Android.dll`, `assemblies/` |
| **Cordova** | `www/cordova.js`, `www/cordova_plugins.js` |
| **Unity** | `libunity.so`, `libil2cpp.so`, `globalgamemanagers` |
| **Native** | None of the above detected |

### iOS Detection

| Framework | Indicators |
|-----------|-----------|
| **Flutter** | `Flutter.framework`, `App.framework` |
| **React Native** | `main.jsbundle`, `hermes.framework` |
| **Xamarin** | `Xamarin.iOS.dll`, `mscorlib.dll` |
| **Cordova** | `www/cordova.js` |
| **Unity** | `UnityFramework.framework`, `Data/` |
| **Native** | None of the above detected |

Framework detection also identifies:
- **Build type**: Debug vs Release (Flutter AOT snapshot check)
- **Analysis method**: Which decompiler to use (Blutter for Flutter AOT, hermes-dec for Hermes bytecode)
- **Framework version**: Where detectable from embedded metadata

---

## Progress Tracking

Scan progress is available via:

```
GET /api/scans/{scan_id}/progress
```

Returns real-time status per analyzer:

```json
{
  "scan_id": "uuid",
  "status": "running",
  "progress_percent": 45,
  "analyzers": [
    {"name": "manifest_analyzer", "status": "completed", "findings": 5, "duration_ms": 1200},
    {"name": "dex_analyzer", "status": "running", "findings": 0, "duration_ms": null},
    {"name": "secret_scanner", "status": "pending", "findings": 0, "duration_ms": null}
  ],
  "total_findings": 5,
  "started_at": "2025-01-15T10:30:00Z"
}
```

---

## Error Handling

- Individual analyzer failures do **not** abort the entire scan
- Failed analyzers are logged with error details
- Scan status set to `completed_with_errors` if any analyzer fails
- Each analyzer wraps its work in try/except and cleans up temp resources in `finally`
- Docker containers are force-removed after timeout expiration
