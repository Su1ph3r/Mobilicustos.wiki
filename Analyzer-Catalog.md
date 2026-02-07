# Analyzer Catalog

Complete reference for all security analyzers in Mobilicustos. Each analyzer inherits from `BaseAnalyzer` and implements `async def analyze(self, app: MobileApp) -> list[Finding]`.

---

## Android-Specific Analyzers

### Manifest Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/manifest_analyzer.py` |
| **Platform** | Android |
| **Input** | `AndroidManifest.xml` |

Parses the Android manifest for security misconfigurations.

**Checks:**
- `android:debuggable=true` — CWE-489, MASVS-RESILIENCE-4
- `android:allowBackup=true` — CWE-530, MASVS-STORAGE-2
- Exported components without permissions — CWE-926, MASVS-PLATFORM-1
- Deep links and custom URL schemes — MASVS-PLATFORM-2
- `android:usesCleartextTraffic=true` — CWE-319, MASVS-NETWORK-1
- Dangerous permissions requested — MASVS-PRIVACY-1
- Task hijacking vulnerabilities — CWE-1021

---

### DEX Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/dex_analyzer.py` |
| **Platform** | Android |
| **Input** | DEX bytecode (via Androguard) |

Analyzes Dalvik bytecode for security vulnerabilities.

**Checks:**
- Weak cryptographic algorithms (DES, RC4, MD5, SHA1, ECB) — CWE-327
- Sensitive data in logs — CWE-532
- WebView issues (JavaScript enabled, JS interfaces, file access) — CWE-749
- SQL injection patterns (rawQuery, execSQL) — CWE-89
- Insecure file operations (MODE_WORLD_READABLE/WRITEABLE) — CWE-732

---

### Network Security Config Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/network_security_config_analyzer.py` |
| **Platform** | Android |
| **Input** | `network_security_config.xml` |

Parses the network security configuration for transport layer issues.

**Checks:**
- Cleartext traffic permitted — CWE-319
- Missing certificate pinning — CWE-295
- User-installed CA certificates trusted
- Debug overrides present in production
- Certificate pin expiration

---

### Permissions Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/permissions_analyzer.py` |
| **Platform** | Android |
| **Input** | `AndroidManifest.xml` + DEX bytecode |

Analyzes Android permissions with API usage cross-referencing.

**Checks:**
- 20+ dangerous permissions by domain (location, communication, media, privacy, storage)
- Special permissions (SYSTEM_ALERT_WINDOW, MANAGE_EXTERNAL_STORAGE)
- Unused permission detection (over-privileging) — CWE-250
- Custom permission definitions

---

### Component Security Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/component_security_analyzer.py` |
| **Platform** | Android |
| **Input** | `AndroidManifest.xml` |

Evaluates security of Android components (Activities, Services, Receivers, Providers).

**Checks:**
- Exported components without permission protections
- Content provider path permissions
- Broadcast receiver exposure
- Intent filter security

---

### Backup Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/backup_analyzer.py` |
| **Platform** | Android |
| **Input** | `AndroidManifest.xml` + resource files |

Analyzes backup configuration and data extraction risks.

**Checks:**
- Full backup enabled without exclusion rules
- Auto-backup configuration
- Key-value backup usage
- Sensitive data in backup scope

---

### Deeplink Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/deeplink_analyzer.py` |
| **Platform** | Android |
| **Input** | `AndroidManifest.xml` |

Validates deep link and URL scheme configurations.

**Checks:**
- Custom URL schemes without validation
- Deep link hijacking potential
- App link verification status
- Open redirect via deep links — CWE-601

---

### Obfuscation Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/obfuscation_analyzer.py` |
| **Platform** | Android |
| **Input** | DEX bytecode |

Detects code obfuscation level and protection mechanisms.

**Checks:**
- ProGuard/R8 obfuscation detection
- DexGuard commercial obfuscation
- String encryption
- Class/method name entropy analysis
- Control flow obfuscation

---

### Logging Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/logging_analyzer.py` |
| **Platform** | Android |
| **Input** | DEX bytecode + decompiled source |

Detects excessive or sensitive logging patterns.

**Checks:**
- Log.d/Log.v calls in release builds — CWE-532
- Sensitive data patterns in log arguments
- System.out.println usage
- Exception stack trace logging
- Third-party logging framework usage

---

### Native Library Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/native_lib_analyzer.py` |
| **Platform** | Android |
| **Input** | `.so` files (via LIEF) |

Analyzes native shared libraries for security features.

**Checks:**
- Stack canary (SSP) presence
- NX (No-Execute) bit
- RELRO (Relocation Read-Only)
- PIE (Position Independent Executable)
- Stripped symbols
- Insecure function imports (strcpy, strcat, sprintf)

---

### Resource Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/resource_analyzer.py` |
| **Platform** | Android |
| **Input** | APK resource files |

Scans resource files for security-sensitive content.

**Checks:**
- Hardcoded URLs in strings.xml
- API endpoints in XML resources
- Debug flags in build configs
- Sensitive data in raw resources

---

## iOS-Specific Analyzers

### Plist Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/plist_analyzer.py` |
| **Platform** | iOS |
| **Input** | `Info.plist` |

Parses Info.plist for iOS security configuration issues.

**Checks:**
- App Transport Security disabled (NSAllowsArbitraryLoads) — CWE-319
- ATS exception domains
- Custom URL schemes (CFBundleURLSchemes)
- Privacy usage descriptions (Camera, Microphone, Location, Contacts)
- Debug entitlement (get-task-allow)

---

### iOS Binary Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/ios_binary_analyzer.py` |
| **Platform** | iOS |
| **Input** | Mach-O binaries (via LIEF) |

Analyzes Mach-O binaries for security features and vulnerabilities.

**Checks:**
- PIE (Position Independent Executable) flag
- Stack canaries (__stack_chk_fail)
- ARC (Automatic Reference Counting)
- Insecure functions (strcpy, strcat, sprintf, gets, scanf, NSLog, printf)
- Binary encryption (LC_ENCRYPTION_INFO)
- Jailbreak detection indicators
- Anti-debugging mechanisms (ptrace, sysctl)
- Hardcoded HTTP URLs and secrets

---

### Entitlements Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/entitlements_analyzer.py` |
| **Platform** | iOS |
| **Input** | Embedded entitlements |

Comprehensive iOS entitlements security evaluation.

**Checks:**
- `get-task-allow` (debugging enabled) — CWE-489
- Library validation disabled — CWE-829
- Unsigned executable memory (JIT) — CWE-119
- Data protection levels (NSFileProtection)
- Keychain access groups
- App groups (shared containers)
- Associated domains (Universal Links, wildcards)
- HealthKit, HomeKit, iCloud, Network Extensions, VPN, Apple Pay capabilities

---

## Cross-Platform Analyzers

### Secret Scanner

| | |
|---|---|
| **File** | `api/services/analyzers/secret_scanner.py` |
| **Platform** | Android, iOS |
| **Input** | All extracted files |

Scans for hardcoded secrets using regex patterns with entropy filtering.

**Detects:**
- AWS Access Keys and Secret Keys
- Google API Keys, OAuth Client IDs
- Firebase URLs and Server Keys
- Stripe Secret/Publishable Keys
- GitHub/Slack Tokens
- RSA/EC/SSH Private Keys
- PostgreSQL/MongoDB Connection Strings
- Generic API keys, passwords, bearer tokens

**Features:**
- Entropy filtering to reduce false positives
- Redaction for safe display (first 4 + last 4 chars)
- Live validation (S3 bucket listing, Google API key testing)
- Provider-specific remediation resources

---

### SSL Pinning Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/ssl_pinning_analyzer.py` |
| **Platform** | Android, iOS |
| **Input** | App binary + config files |

Detects SSL/TLS certificate pinning implementations and weaknesses.

**Checks:**
- OkHttp CertificatePinner detection
- Network Security Config pin definitions
- TrustKit (iOS) configuration
- Custom TrustManager implementations
- Pin expiration and rotation readiness

---

### Firebase Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/firebase_analyzer.py` |
| **Platform** | Android, iOS |
| **Input** | Config files (google-services.json, GoogleService-Info.plist) |

Analyzes Firebase configuration for security issues.

**Checks:**
- Firebase Realtime Database public access
- Cloud Firestore misconfigured rules
- Firebase Storage public buckets
- Crashlytics debug mode enabled
- Firebase API key exposure

---

### Authentication Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/authentication_analyzer.py` |
| **Platform** | Android, iOS |
| **Input** | Decompiled source code |

Analyzes authentication flows for weaknesses.

**Checks:**
- Hardcoded credentials — CWE-798
- Insecure session management
- Biometric authentication bypass potential
- OAuth/OIDC misconfiguration
- Token storage security

---

### Data Leakage Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/data_leakage_analyzer.py` |
| **Platform** | Android, iOS |
| **Input** | Decompiled source code |

Detects insecure data handling and leakage patterns.

**Checks:**
- Clipboard data exposure
- Screenshot/screen recording in sensitive views
- Pasteboard data persistence (iOS)
- Insecure data broadcasting (Android)
- Third-party keyboard risks

---

### Code Quality Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/code_quality_analyzer.py` |
| **Platform** | Android, iOS |
| **Input** | Decompiled source code |

Identifies code quality and security anti-patterns.

---

### Crypto Auditor

| | |
|---|---|
| **File** | `api/services/analyzers/crypto_auditor.py` |
| **Platform** | Android, iOS |
| **Input** | Decompiled source code |

Reviews cryptographic implementations for weaknesses.

**Checks:**
- Hardcoded encryption keys — CWE-321
- Weak algorithms (DES, 3DES, RC4, MD5) — CWE-327
- ECB mode usage — CWE-327
- Insecure random number generation — CWE-338
- Missing key derivation functions
- Insufficient key lengths

---

### Dependency Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/dependency_analyzer.py` |
| **Platform** | Android, iOS |
| **Input** | Package manifests, compiled dependencies |

Identifies vulnerable third-party dependencies.

**Checks:**
- Known CVEs in dependencies (cross-referenced with vulnerability databases)
- Outdated libraries with known security issues
- License compliance concerns
- Dependency supply chain risks

---

### Privacy Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/privacy_analyzer.py` |
| **Platform** | Android, iOS |
| **Input** | App binary + decompiled source |

Detects privacy-sensitive SDKs and data collection patterns.

**Checks:**
- Analytics SDK detection (Firebase Analytics, Mixpanel, Amplitude, etc.)
- Advertising SDK detection (AdMob, Facebook Ads, Unity Ads)
- Device fingerprinting libraries
- Location tracking patterns
- GDPR/CCPA compliance indicators

---

### Binary Protection Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/binary_protection_analyzer.py` |
| **Platform** | Android, iOS |
| **Input** | App binary |

Evaluates binary-level protections and hardening.

**Checks:**
- Root/Jailbreak detection
- Emulator detection
- Debugger detection
- Integrity checks (tamper detection)
- RASP (Runtime Application Self-Protection) frameworks
- Code signing validation

---

### Secure Storage Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/secure_storage_analyzer.py` |
| **Platform** | Android, iOS |
| **Input** | Decompiled source code |

Analyzes secure data storage implementations.

**Checks:**
- Android Keystore usage and configuration
- iOS Keychain access and protection levels
- SharedPreferences for sensitive data (Android) — CWE-312
- NSUserDefaults for sensitive data (iOS) — CWE-312
- Encrypted storage implementation quality

---

### Semgrep Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/semgrep_analyzer.py` |
| **Platform** | Android, iOS |
| **Input** | Decompiled source code |

SAST (Static Application Security Testing) using Semgrep with mobile-specific rules.

**Rule Categories:**
- Insecure cryptography (hardcoded keys, weak algorithms, insecure RNG)
- Authentication issues (hardcoded credentials, insecure sessions)
- Data leakage (logs, clipboard, NSUserDefaults, SharedPreferences)
- Network security (HTTP URLs, WebView configs, certificate bypass)
- Platform-specific issues (exported components, SQL injection)

**Features:**
- Platform-specific rule sets
- MASVS mapping for each rule
- Deduplication by check_id + file + line

---

## Framework-Specific Analyzers

### Flutter Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/flutter_analyzer.py` |
| **Platform** | Cross-platform (when framework=flutter) |
| **Input** | libapp.so (AOT) or Dart snapshot |
| **External Tool** | Blutter (Docker container) |

Analyzes Flutter/Dart applications via AOT decompilation.

**Checks:**
- Sensitive function detection (password, encrypt, auth, token, biometric)
- Embedded secrets in Dart string constants
- Debug/profile build detection (vm_snapshot_data)
- Flutter asset file review
- Dart security anti-patterns:
  - SharedPreferences without encryption
  - HTTP client without TLS
  - `dart:developer` imports
  - Debug print statements
- Vulnerable pub.dev dependencies (checked against OSV database)

---

### React Native Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/react_native_analyzer.py` |
| **Platform** | Cross-platform (when framework=react_native) |
| **Input** | JS bundle or Hermes bytecode |
| **External Tool** | hermes-dec (Docker container) |

Analyzes React Native applications via JavaScript bundle or Hermes decompilation.

**Checks:**
- Hardcoded secrets in JS (API keys, passwords, tokens)
- Insecure patterns (eval(), dangerouslySetInnerHTML, AsyncStorage passwords, HTTP URLs)
- Debug code (__DEV__, debugger, ReactNativeDebugger)
- API endpoint discovery in JS bundle
- Hermes engine detection and version

---

### ML Model Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/ml_model_analyzer.py` |
| **Platform** | Cross-platform |
| **Input** | TFLite, CoreML, ONNX model files |

Extracts and analyzes embedded machine learning models.

**Checks:**
- Model extraction and inventory
- Input/output tensor analysis
- Potential data exposure through model inspection
- Model format and version identification

---

## Dynamic Analyzers

### Runtime Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/runtime_analyzer.py` |
| **Platform** | Android, iOS (requires device) |
| **Tool** | Frida |

Frida-based dynamic analysis via runtime API hooking.

**Hooks:**
- Insecure data storage (SharedPreferences, NSUserDefaults, clipboard)
- Cryptographic API misuse at runtime
- Certificate validation bypasses
- Sensitive data in logs
- Runtime permission handling
- iOS-specific: jailbreak detection, Keychain access, biometric bypass
- WebView security, URL scheme handling

---

### Network Analyzer

| | |
|---|---|
| **File** | `api/services/analyzers/network_analyzer.py` |
| **Platform** | Android, iOS (requires device) |
| **Tools** | Frida + Drozer (optional) |

Frida-based network traffic analysis with optional Drozer IPC testing.

**Network Hooks:**
- HTTP cleartext connections (java.net.URL, HttpURLConnection, OkHttp)
- SSL/TLS protocol version detection (SSLv3, TLSv1, TLSv1.1)
- WebSocket connections without TLS
- Endpoint discovery from runtime traffic

**Drozer Modules (Android only):**
- Content Provider data leakage
- Broadcast Receiver exposure
- Intent sniffing and injection testing

---

## Finding Severity Distribution

| Severity | CVSS Range | Color | Typical Findings |
|----------|-----------|-------|-----------------|
| **Critical** | 9.0-10.0 | Red | Hardcoded secrets (validated), remote code execution |
| **High** | 7.0-8.9 | Orange | Debuggable app, cleartext traffic, weak crypto |
| **Medium** | 4.0-6.9 | Yellow | Missing pinning, exported components, insecure storage |
| **Low** | 0.1-3.9 | Green | Excessive logging, missing obfuscation |
| **Info** | 0.0 | Blue | Framework detection, configuration notes |

---

## CWE Coverage

The analyzer catalog covers these CWE (Common Weakness Enumeration) entries:

| CWE | Description | Analyzers |
|-----|-------------|-----------|
| CWE-89 | SQL Injection | DEX, Semgrep |
| CWE-119 | Buffer Overflow | iOS Binary, Entitlements |
| CWE-250 | Unnecessary Privileges | Permissions |
| CWE-295 | Improper Certificate Validation | Network Config, SSL Pinning |
| CWE-312 | Cleartext Storage | Secure Storage, Data Leakage |
| CWE-319 | Cleartext Transmission | Manifest, Network Config, Plist |
| CWE-321 | Hardcoded Crypto Key | Crypto Auditor |
| CWE-327 | Broken Crypto | DEX, Crypto Auditor, Semgrep |
| CWE-338 | Weak PRNG | Crypto Auditor |
| CWE-489 | Leftover Debug Code | Manifest, Entitlements |
| CWE-530 | Sensitive Data in Backup | Manifest, Backup |
| CWE-532 | Sensitive Log Data | DEX, Logging |
| CWE-601 | Open Redirect | Deeplink |
| CWE-732 | Incorrect Permissions | DEX |
| CWE-749 | Exposed Dangerous Method | DEX (WebView) |
| CWE-798 | Hardcoded Credentials | Secret Scanner, Auth |
| CWE-829 | Untrusted Functionality | Entitlements |
| CWE-926 | Improper Export | Manifest, Component Security |
| CWE-1021 | Improper Restriction | Manifest (Task Hijacking) |

---

## OWASP MASVS Coverage

| MASVS Category | Analyzers |
|---------------|-----------|
| **MASVS-STORAGE** | Secure Storage, Backup, Data Leakage |
| **MASVS-CRYPTO** | Crypto Auditor, DEX Analyzer, Semgrep |
| **MASVS-AUTH** | Authentication Analyzer |
| **MASVS-NETWORK** | Network Config, SSL Pinning, Manifest, Plist |
| **MASVS-PLATFORM** | Manifest, Component Security, Deeplink, Entitlements |
| **MASVS-CODE** | Code Quality, Dependency, Semgrep |
| **MASVS-RESILIENCE** | Binary Protection, Obfuscation, Manifest |
| **MASVS-PRIVACY** | Privacy Analyzer, Permissions |
