# Frontend Guide

The Mobilicustos frontend is a Vue 3 Single Page Application built with TypeScript, Pinia for state management, and PrimeVue for UI components.

---

## Technology Stack

| Technology | Version | Purpose |
|-----------|---------|---------|
| Vue.js | 3.5.13 | UI framework (Composition API) |
| TypeScript | 5.7.2 | Type safety |
| Vite | 6.0.7 | Build tool and dev server |
| Pinia | 2.3.0 | State management |
| PrimeVue | 4.2.5 | UI component library (Aura theme) |
| PrimeFlex | 3.3.1 | Flex grid utility framework |
| Axios | 1.7.9 | HTTP client |
| Chart.js | 4.4.7 | Data visualization |
| Vitest | 2.1.0 | Test framework |

---

## Application Structure

```
frontend/src/
├── main.ts                    # App bootstrap (Vue, Pinia, PrimeVue, Router)
├── App.vue                    # Root component (AppLayout wrapper)
├── router/
│   └── index.ts               # 20 route definitions (lazy-loaded)
├── stores/
│   ├── apps.ts                # App state management
│   ├── scans.ts               # Scan state management
│   ├── findings.ts            # Findings state (advanced filtering)
│   └── devices.ts             # Device state management
├── services/
│   └── api.ts                 # Axios client (17 API modules)
├── views/                     # 20 page-level components
│   ├── DashboardView.vue
│   ├── AppsView.vue
│   ├── FindingsView.vue
│   └── ...
├── components/                # 10 reusable components
│   ├── AppLayout.vue          # Main shell (sidebar, topbar)
│   ├── CodeBlock.vue          # Syntax highlighting + copy
│   ├── KeyboardShortcutsHelp.vue
│   ├── PocEvidence.vue
│   └── findings/              # Finding-specific components
│       ├── FindingsTable.vue
│       ├── FindingDetail.vue
│       ├── FindingFilters.vue
│       ├── RemediationPanel.vue
│       ├── VerificationCommand.vue
│       └── PocEvidence.vue
├── composables/
│   ├── useKeyboardShortcuts.ts  # Global keyboard navigation
│   ├── useFocusTrap.ts          # Modal focus management
│   └── useArrowNavigation.ts    # Arrow/vim-style list navigation
├── assets/
│   └── main.css               # Design system (CSS variables)
└── tests/                     # Vitest test suites
    ├── setup.ts               # Global test config
    ├── services/api.test.ts
    └── stores/
        ├── apps.test.ts
        ├── scans.test.ts
        ├── findings.test.ts
        └── devices.test.ts
```

---

## Views (Pages)

### Primary Views

| View | Route | Description |
|------|-------|-------------|
| **DashboardView** | `/` | Severity summary cards, recent scans, security score |
| **AppsView** | `/apps` | App list with upload, platform/framework filters |
| **AppDetailView** | `/apps/:id` | Single app details, scan history, statistics |
| **ScansView** | `/scans` | Scan list with filters, bulk delete, progress |
| **ScanDetailView** | `/scans/:id` | Real-time analyzer progress, findings preview |
| **FindingsView** | `/findings` | Advanced finding browser with multi-format export |
| **FindingDetailView** | `/findings/:id` | Full finding with PoC evidence, remediation |

### Dynamic Analysis Views

| View | Route | Description |
|------|-------|-------------|
| **DevicesView** | `/devices` | Device discovery, Frida installation |
| **FridaView** | `/frida` | Script editor, injection, session management |
| **DrozerView** | `/drozer` | Module execution, quick security actions |
| **ObjectionView** | `/objection` | Command execution, file/SQL operations |

### Security Analysis Views

| View | Route | Description |
|------|-------|-------------|
| **ComplianceView** | `/compliance` | OWASP MASVS compliance dashboard |
| **AttackPathsView** | `/attack-paths` | Attack path graph visualization |
| **SecretsView** | `/secrets` | Secret detection with validation |
| **BypassView** | `/bypass` | Protection bypass automation |
| **APIEndpointsView** | `/api-endpoints` | Discovered API endpoint listing |

### Integration & Automation Views

| View | Route | Description |
|------|-------|-------------|
| **ScheduledScansView** | `/scheduled-scans` | Cron-based scan scheduling |
| **WebhooksView** | `/webhooks` | Webhook config and delivery tracking |
| **BurpView** | `/burp` | Burp Suite integration |
| **SettingsView** | `/settings` | System configuration |

---

## State Management (Pinia)

### Apps Store

```typescript
// stores/apps.ts
state: {
  apps: MobileApp[]
  currentApp: MobileApp | null
  currentAppStats: AppStats | null
  loading: boolean
  error: string | null
  pagination: { page, pageSize, total, pages }
  filters: { platform, framework, status, search }
}
```

### Scans Store

```typescript
// stores/scans.ts
state: {
  scans: Scan[]
  currentScan: Scan | null
  loading: boolean
  pagination: { page, pageSize, total, pages }
  filters: { app_id, status, scan_type }
}
// Features: refreshScanProgress() for polling
```

### Findings Store

```typescript
// stores/findings.ts
state: {
  findings: Finding[]
  currentFinding: Finding | null
  summary: FindingSummary | null
  filterOptions: FilterOptions | null
  loading: boolean
  pagination: { page, pageSize, total, pages }
  filters: {
    severity: string[]     // ["critical", "high"]
    status: string[]       // ["open", "confirmed"]
    platform: string[]
    category: string[]
    tool: string[]
    owasp_masvs_category: string[]
    cwe_id: string[]
    app_id: string | null
    scan_id: string | null
    search: string
  }
  sorting: { sort_by, sort_order }
}
// Features: bulk operations, multi-select filters, hasFilters computed
```

### Devices Store

```typescript
// stores/devices.ts
state: {
  devices: Device[]
  currentDevice: Device | null
  loading: boolean
  discovering: boolean
  pagination: { page, pageSize, total, pages }
}
// Features: auto-discovery, Frida installation/start
```

---

## API Client

**File:** `services/api.ts`

Centralized Axios client with 17 API modules:

```typescript
// Base configuration
const api = axios.create({
  baseURL: '/api',        // Proxied to localhost:8000
  timeout: 30000,
  headers: { 'Content-Type': 'application/json' }
});

// Interceptors
// Request: Injects Bearer token from localStorage
// Response: Handles 401 by removing token
```

**API Modules:**

| Module | Endpoints |
|--------|-----------|
| `appsApi` | App CRUD, upload (multipart), stats |
| `scansApi` | Scan lifecycle, progress, bulk ops, purge |
| `findingsApi` | List, filter, status, bulk ops, purge |
| `devicesApi` | Discovery, registration, Frida management |
| `fridaApi` | Script CRUD, injection, sessions |
| `bypassApi` | Protection analysis, bypass attempts |
| `mlModelsApi` | ML model extraction and analysis |
| `secretsApi` | Secret listing and validation |
| `attackPathsApi` | Attack path generation and graph |
| `complianceApi` | OWASP MASVS reporting |
| `exportsApi` | Multi-format export (CSV, JSON, HTML, PDF, SARIF) |
| `drozerApi` | Module execution, quick actions |
| `objectionApi` | Command execution, file/SQL operations |
| `scheduledScansApi` | Cron scheduling |
| `webhooksApi` | Webhook CRUD, testing, delivery |
| `burpApi` | Connection, scan, proxy import |
| `apiEndpointsApi` | Endpoint listing, export, probing |

---

## Design System

### Theme

- **Component Library:** PrimeVue 4.2.5 with **Aura** theme preset
- **Colors:** Indigo primary (`#6366f1`)
- **Dark Mode:** Toggle in sidebar, persisted to localStorage

### Severity Color Palette

| Severity | Color | Hex |
|----------|-------|-----|
| Critical | Red | `#ef4444` |
| High | Orange | `#f97316` |
| Medium | Yellow | `#eab308` |
| Low | Green | `#22c55e` |
| Info | Blue | `#3b82f6` |

### CSS Variables (Light Mode)

```css
--primary-color: #6366f1;
--surface-ground: #f8fafc;
--surface-card: #ffffff;
--text-color: #1e293b;
--text-color-secondary: #64748b;
```

### CSS Variables (Dark Mode)

```css
--surface-ground: #0f172a;
--surface-card: #1e293b;
--text-color: #f1f5f9;
```

---

## Keyboard Shortcuts

### Navigation

| Shortcut | Action |
|----------|--------|
| `Alt+D` | Go to Dashboard |
| `Alt+A` | Go to Apps |
| `Alt+S` | Go to Scans |
| `Alt+F` | Go to Findings |
| `Alt+V` | Go to Devices |
| `Alt+R` | Go to Frida |
| `Alt+C` | Go to Compliance |
| `Alt+P` | Go to Attack Paths |
| `Alt+K` | Go to Secrets |

### Actions

| Shortcut | Action |
|----------|--------|
| `Ctrl+/` | Focus search |
| `Ctrl+N` | New item |
| `Shift+?` | Show shortcuts help |
| `Escape` | Close modals |
| `j`/`k` | Navigate lists (vim-style) |

---

## Accessibility

- ARIA labels on all interactive elements
- Keyboard navigation with visible focus indicators
- Tab order management via `useFocusTrap` composable
- Screen reader support
- High contrast mode support
- Reduced motion support (`prefers-reduced-motion`)
- Mobile-first responsive design (breakpoints: 576px, 768px)
- Touch-friendly button sizes (min-height: 48px on mobile)

---

## Testing

**Framework:** Vitest 2.1.0 with happy-dom

**Test Utilities:**
- `@vue/test-utils` — Component mounting
- `@pinia/testing` — Store mocking
- `@testing-library/vue` — User-centric testing
- `msw` — API mocking (Mock Service Worker)

**Run Tests:**

```bash
npm run test          # Watch mode
npm run test:run      # Single run
npm run test:coverage # With coverage report
```

---

## Build & Development

### Development Server

```bash
cd frontend
npm install
npm run dev   # http://localhost:3000
```

Vite proxies `/api` to `http://localhost:8000`.

### Production Build

```bash
npm run build         # Type-check + Vite build
npm run preview       # Preview production build
```

### Docker Build

The frontend Dockerfile uses a multi-stage build:
1. **Build stage** (Node 20-alpine): `npm ci && npm run build`
2. **Production stage** (nginx:alpine): Serves built files with API proxy
