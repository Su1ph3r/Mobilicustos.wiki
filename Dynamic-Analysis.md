# Dynamic Analysis

Mobilicustos supports runtime security analysis through Frida instrumentation, Drozer IPC testing, and Objection runtime exploration. Dynamic analysis requires a connected device (physical, emulator, or Corellium virtual).

---

## Overview

| Tool | Purpose | Platform |
|------|---------|----------|
| **Frida** | Runtime API hooking and instrumentation | Android, iOS |
| **Drozer** | Android IPC and component security testing | Android |
| **Objection** | Runtime mobile exploration toolkit | Android, iOS |

---

## Frida Integration

### Architecture

```
┌─────────────┐     TCP:27042    ┌──────────────────┐
│   API        │────────────────▶│  frida-server     │
│  Container   │   (via host)    │  (on device)      │
│              │                 │                    │
│  Frida Client│                 │  Hooks into app    │
│  (Python)    │                 │  process at        │
│              │                 │  runtime           │
└─────────────┘                 └──────────────────┘
       │
       │ adb forward tcp:27042 tcp:27042
       │ (set up on host)
       ▼
┌─────────────┐
│  Host ADB    │
│  Server      │
│  (:5037)     │
└─────────────┘
```

### Setup

1. **Install Frida server on device:**
   - Via the UI: Devices → Select device → "Install Frida"
   - Or manually: Download frida-server for your device architecture, push and run
   
2. **Forward Frida port:**
   ```bash
   adb forward tcp:27042 tcp:27042
   ```

3. **Verify:**
   ```bash
   frida-ps -H host.docker.internal:27042
   ```

### Built-in Frida Scripts (10)

Mobilicustos ships with pre-built scripts for common security testing:

| Script | Category | Description |
|--------|----------|-------------|
| SSL Pinning Bypass | bypass | Hooks TrustManager, OkHttp CertificatePinner, SSLContext |
| Root Detection Bypass | bypass | Hooks common root detection libraries |
| Anti-Frida Bypass | bypass | Circumvents Frida detection mechanisms |
| Jailbreak Detection Bypass | bypass | Hooks iOS jailbreak detection checks |
| Biometric Bypass | bypass | Bypasses fingerprint/FaceID authentication |
| Crypto Monitor | monitor | Logs all cryptographic API calls |
| Network Monitor | monitor | Captures all HTTP/HTTPS requests |
| Clipboard Monitor | monitor | Monitors clipboard read/write operations |
| Screenshot Prevention Bypass | bypass | Disables FLAG_SECURE and screenshot blocking |
| Debugger Detection Bypass | bypass | Hooks ptrace, sysctl anti-debug checks |

### Custom Scripts

Create custom Frida scripts via the API or UI:

```json
POST /api/frida/scripts
{
  "name": "Custom Hook",
  "description": "Hook sensitive API",
  "category": "monitor",
  "platform": "android",
  "script_content": "Java.perform(function() { ... });"
}
```

### Script Injection

Inject a script into a running application:

```json
POST /api/frida/inject
{
  "device_id": "uuid",
  "package_name": "com.example.app",
  "script_id": "uuid"
}
```

---

## Runtime Analyzer

**File:** `api/services/analyzers/runtime_analyzer.py`

The runtime analyzer performs automated dynamic analysis by injecting comprehensive Frida hooks:

### Android Hooks

| Hook Target | Detection |
|-------------|-----------|
| `SharedPreferences` | Sensitive data stored in cleartext |
| `Clipboard` | Data copied to clipboard |
| `android.util.Log` | Sensitive data in logcat |
| `java.security.MessageDigest` | Weak hash algorithms (MD5, SHA1) |
| `javax.crypto.Cipher` | Weak encryption (DES, 3DES, ECB) |
| `java.net.URL` | Cleartext HTTP connections |
| `HttpURLConnection` | Cleartext HTTP requests |
| `okhttp3.RealCall` | OkHttp cleartext requests |
| `javax.net.ssl.SSLSocket` | Weak TLS versions (SSLv3, TLSv1, TLSv1.1) |
| `X509TrustManager` | Certificate validation bypass |
| `WebView` | JavaScript enabled, file access, JS interface |

### iOS Hooks

| Hook Target | Detection |
|-------------|-----------|
| `NSUserDefaults` | Sensitive data in defaults |
| `UIPasteboard` | Clipboard data exposure |
| `NSLog` | Sensitive logging |
| `CCCrypt` | Weak CommonCrypto usage |
| `SecItemAdd/SecItemCopyMatching` | Keychain access patterns |
| `NSURLSession` | HTTP cleartext requests |
| `evaluatePolicy` | Biometric bypass potential |
| `NSFileManager` | Data protection levels |

---

## Network Analyzer

**File:** `api/services/analyzers/network_analyzer.py`

Combines Frida-based network traffic analysis with optional Drozer IPC testing.

### Frida Network Hooks

```javascript
// Hooks injected at runtime:
Java.use('java.net.URL')           // Detect http:// URLs
Java.use('java.net.HttpURLConnection')  // Cleartext connections
Java.use('okhttp3.internal.connection.RealCall')  // OkHttp traffic
Java.use('javax.net.ssl.SSLSocket')     // TLS version detection
Java.use('org.java_websocket.client.WebSocketClient')  // WebSocket
```

**Findings generated:**
- Cleartext HTTP connections (with destination URL)
- Weak TLS protocol versions
- Missing certificate validation
- WebSocket connections without TLS
- API endpoint inventory from runtime traffic

### Drozer Integration (Android)

When available, the network analyzer runs Drozer modules:

| Module | Test |
|--------|------|
| `app.provider.finduri` | Content Provider URI discovery |
| `app.provider.query` | Content Provider data leakage |
| `app.broadcast.info` | Broadcast Receiver exposure |
| `app.broadcast.send` | Broadcast injection testing |
| `app.activity.info` | Exported Activity discovery |
| `app.service.info` | Exported Service discovery |

---

## Drozer

### Overview

Drozer is an Android security assessment framework that tests the attack surface exposed through IPC mechanisms.

### Quick Actions

The Drozer view provides one-click security checks:

| Action | Description |
|--------|-------------|
| **Find Exported Components** | List all exported Activities, Services, Receivers, Providers |
| **Content Provider Queries** | Attempt to read data from all content providers |
| **Intent Injection** | Send crafted intents to exported components |
| **Broadcast Analysis** | Test broadcast receiver permissions |
| **Permission Mapping** | Map custom permissions and protection levels |

### Module Execution

```json
POST /api/drozer/execute
{
  "session_id": "uuid",
  "module": "app.provider.query",
  "arguments": {
    "uri": "content://com.example.app.provider/users"
  }
}
```

---

## Objection

### Overview

Objection is a runtime mobile exploration toolkit powered by Frida.

### Capabilities

| Feature | Commands |
|---------|----------|
| **File System** | List, read, write, delete files on device |
| **SQLite** | Query and dump SQLite databases |
| **Keychain/Keystore** | Dump stored secrets |
| **SSL Pinning** | Disable certificate pinning |
| **Root/Jailbreak** | Bypass detection |
| **Memory** | Dump and search process memory |

### Command Execution

```json
POST /api/objection/execute
{
  "device_id": "uuid",
  "package_name": "com.example.app",
  "command": "ios keychain dump"
}
```

---

## Bypass Detection & Automation

### Protection Detection

The bypass analyzer identifies active security protections:

| Protection | Detection Method |
|------------|-----------------|
| Root detection | Binary string analysis + Frida hook probing |
| Jailbreak detection | Plist analysis + runtime checks |
| SSL pinning | Certificate pinning code detection |
| Emulator detection | Device property checks |
| Frida detection | Anti-instrumentation patterns |
| Debugger detection | ptrace/sysctl hooks |
| Integrity checks | Signature verification code |

### Automated Bypass

```json
POST /api/bypass/auto-bypass
{
  "app_id": "uuid",
  "device_id": "uuid",
  "detections": ["root", "ssl_pinning", "frida"]
}
```

The auto-bypass engine:
1. Identifies active protections
2. Selects appropriate bypass scripts
3. Injects scripts in the correct order
4. Verifies bypass success
5. Reports results with evidence

---

## Corellium Support

For iOS dynamic analysis without physical devices, Mobilicustos integrates with Corellium virtual devices.

### Setup

1. Add Corellium connection:
   ```json
   POST /api/corellium/connections
   {
     "api_key": "your_corellium_api_key",
     "domain": "https://app.corellium.com"
   }
   ```

2. Create a virtual device:
   ```json
   POST /api/corellium/connections/{id}/devices
   {
     "device_type": "iphone14",
     "os_version": "16.0"
   }
   ```

3. Install app and run tests:
   ```json
   POST /api/corellium/connections/{id}/devices/{iid}/apps
   { "file_path": "/path/to/app.ipa" }

   POST /api/corellium/connections/{id}/devices/{iid}/security-test
   { "test_type": "full" }
   ```

### Corellium Features

| Feature | Endpoint |
|---------|----------|
| List projects | `GET /api/corellium/connections/{id}/projects` |
| Supported devices | `GET /api/corellium/connections/{id}/supported-devices` |
| Start/Stop device | `POST /api/corellium/.../start` or `stop` |
| Network capture | `POST /api/corellium/.../network/start` |
| Frida injection | `POST /api/corellium/.../frida` |
| Snapshots | `POST /api/corellium/.../snapshots` |

---

## Device Setup Checklist

### Android (Physical Device)

- [ ] Enable Developer Options and USB Debugging
- [ ] Connect device via USB
- [ ] Run `adb devices` on host to verify
- [ ] Forward Frida port: `adb forward tcp:27042 tcp:27042`
- [ ] Use Mobilicustos to install Frida server
- [ ] Verify: `frida-ps -H host.docker.internal:27042`

### Android (Emulator)

- [ ] Start emulator (AVD, Genymotion, etc.)
- [ ] Verify: `adb devices` shows emulator
- [ ] Forward Frida port: `adb forward tcp:27042 tcp:27042`
- [ ] Push and start frida-server
- [ ] Root access recommended for full analysis

### iOS (Corellium)

- [ ] Configure Corellium API key in `.env`
- [ ] Create virtual device via API or UI
- [ ] Install IPA via Mobilicustos
- [ ] Run security tests via the Corellium integration
