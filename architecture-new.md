# Architecture — No-Code UI Automation Platform

## Overview

A No-Code UI Automation Platform that accepts Gherkin feature files, maps steps to UI actions, resolves locators via Playwright MCP, generates Playwright test code, and executes tests.  
The system is API-first (Node.js + Express + TypeScript) with a React web front-end.

---

## Repository Layout

```
no-code/
├── config/                  # Environment-aware configuration
├── logs/                    # Winston log output
├── scripts/                 # Developer utility scripts
├── src/                     # Backend source
│   ├── api/                 # HTTP layer (routes, controllers, DTOs, validators)
│   ├── application/         # Use-case orchestration
│   ├── core/                # Bootstrap, config, errors, middlewares, types
│   ├── domain/              # Pure domain models and repository interfaces
│   ├── infrastructure/      # External integrations (MCP, LLM, DB, Playwright runner)
│   └── utils/               # Pure utility functions
├── tests/                   # Integration / HTTP tests and unit tests
├── artifacts/               # Runtime-generated screenshots, videos, traces
├── web-app/                 # React frontend (Vite)
├── package.json
├── tsconfig.json
├── instructions.md          # Original development specification
└── web-instructions.md      # Frontend specification
```

---

## Layer Responsibilities

### `src/core/`
Application bootstrap and cross-cutting concerns.

| File | Purpose |
|---|---|
| `server.ts` | Creates HTTP server, registers shutdown hooks |
| `app.ts` | Constructs Express app, mounts middleware and routes |
| `config.ts` | Merges `default.ts` + environment config + `env.ts` into `AppConfig` |
| `env.ts` | Validates all environment variables with Zod; throws on invalid config |
| `types.ts` | Shared Express types (`ApiResponse`, `PaginationParams`, `TypedRequest`, etc.) |
| `errors/` | `AppError`, `ValidationError`, `NotFoundError`, `ExternalServiceError`, `UnauthorizedError` |
| `middlewares/` | `errorHandler`, `requestLogger`, `validateRequest`, `auth` |

**Rule:** No business logic here. Only infrastructure wiring.

---

### `src/domain/`
Pure TypeScript interfaces and factory functions. Zero external dependencies.

**Models (`src/domain/models/`):**

| Model | Description |
|---|---|
| `Feature` | Represents a Gherkin feature file (name, scenarios, tags, background, metadata) |
| `Scenario` | One scenario within a feature (steps, tags, examples for outlines) |
| `Step` | A single Gherkin step (keyword, text, docString, dataTable) |
| `MappedStep` | A step after mapping → contains `UIAction` and resolved `Locator` |
| `Locator` | Resolved element locator (strategy, value, confidence) |
| `TestPlan` | Execution plan derived from a feature (browser config, items, summary) |

**Repository interfaces (`src/domain/repositories/`):**

| Interface | Description |
|---|---|
| `IFeatureRepository` | CRUD for `Feature` |
| `ITestPlanRepository` | CRUD for `TestPlan` |
| `IExecutionResultRepository` | Store / retrieve execution results |
| `ILocatorRepository` | Cache resolved locators |

---

### `src/application/`
Use cases — orchestration logic only. No HTTP, no direct DB or external calls.

#### `feature/`
| Use case | Route |
|---|---|
| `parse-feature.usecase.ts` | `POST /api/feature/parse` |
| `validate-feature-syntax.usecase.ts` | `POST /api/feature/validate-syntax` |

#### `mapping/`
| Use case | Route |
|---|---|
| `map-single-step.usecase.ts` | `POST /api/mapping/map-step` |
| `map-scenario.usecase.ts` | `POST /api/mapping/map-scenario` |
| `check-step.usecase.ts` | `POST /api/mapping/check-step` |

#### `locator/`
| Use case | Description |
|---|---|
| `resolve-locator.usecase.ts` | Pattern-based locator resolution |
| `llm-resolve-locator.usecase.ts` | LLM-based fallback when pattern resolution fails |

#### `llm/`
| Use case | Route |
|---|---|
| `suggest-locator.usecase.ts` | `POST /api/llm/suggest-locator` |
| `generate-step-code.usecase.ts` | `POST /api/llm/generate-step-code` |
| `generate-full-spec.usecase.ts` | `POST /api/llm/generate-full-spec` |
| `heal-step.usecase.ts` | `POST /api/llm/heal-step` |

#### `mcp/`
| Use case | Description |
|---|---|
| `execute-action.usecase.ts` | Execute a single MCP tool action |
| `navigate.usecase.ts` | Navigate browser via MCP |
| `snapshot.usecase.ts` | Capture page snapshot via MCP |

#### `execution/`
| File | Description |
|---|---|
| `test-orchestrator.usecase.ts` | Creates and executes a `TestPlan` step-by-step |
| `end-to-end-flow.usecase.ts` | Full pipeline: Parse → Map → Execute with LLM healing loop |
| `concurrent-execution-manager.ts` | Manages parallel test plan execution |
| `execution-context.service.ts` | Maintains execution state (current step, retries) |
| `collect-artifacts.usecase.ts` | Gathers screenshots, videos, traces after a run |

---

### `src/api/`
Thin HTTP layer. Controllers validate input and delegate to use cases.

**Routes (all prefixed `/api`):**

| Module | Base path |
|---|---|
| `feature.routes.ts` | `/api/feature` |
| `mapping.routes.ts` | `/api/mapping` |
| `mcp.routes.ts` | `/api/mcp` |
| `llm.routes.ts` | `/api/llm` |
| `execution.routes.ts` | `/api/execution` |

**Health check:** `GET /api/health`

**Controllers:**

| Controller | File |
|---|---|
| Feature | `feature.controller.ts` |
| Mapping | `mapping.controller.ts` |
| Execution | `execution.controller.ts` |
| LLM | `llm.controller.ts` |
| MCP (Playwright) | `mcp/playwright.controller.ts` |

**DTOs (`src/api/dto/`):** `execution.dto.ts`, `feature.dto.ts`, `mapping.dto.ts`, `llm.dto.ts`, `mcp.dto.ts`

---

### `src/infrastructure/`
All external integrations. No business logic.

#### `mcp/`
```
mcp/
├── common/
│   ├── McpClient.interface.ts   # IMcpClient contract (McpToolResult, McpToolDefinition)
│   └── McpClientFactory.ts      # Creates MCP client instances
└── playwright/
    ├── PlaywrightMcpClient.ts       # IMcpClient stub implementation (tool definitions list)
    ├── RealPlaywrightMcpClient.ts   # Live stdio JSON-RPC implementation (@playwright/mcp)
    └── tools/                       # One file per Playwright MCP tool
        ├── BaseTool.ts
        ├── NavigateTool.ts
        ├── ClickTool.ts
        ├── TypeTool.ts
        ├── FillFormTool.ts
        ├── SnapshotTool.ts
        ├── ScreenshotTool.ts
        ├── HistoryNavigationTools.ts  # GoBackTool + GoForwardTool
        ├── AddCookiesTool.ts          # Cookie injection (Salesforce auth)
        ├── EvaluateTool.ts            # JS evaluation (used for scroll)
        ├── InstallTool.ts
        └── ... (27 tools total)
```

Available Playwright tool categories:
- **Navigation:** navigate, go-back, go-forward, click, type, fill-form, press-key, select-option, hover, drag, file-upload, handle-dialog, close, resize, evaluate
- **Content:** take-screenshot, pdf-save, snapshot, console-messages, network-requests, tab-list, tab-new, tab-select, tab-close
- **Auth:** add-cookies (Salesforce session injection)
- **Utility:** install, wait-for

#### `llm/`
```
llm/
├── LlmClient.interface.ts    # ILlmClient contract
├── LlmClientFactory.ts       # Singleton factory with registry
└── providers/
    ├── BaseLlmClient.ts
    ├── OpenAIClient.ts
    ├── AzureOpenAIClient.ts
    ├── AnthropicClient.ts
    └── GroqClient.ts
```

`LlmClientFactory.create(config)` returns the correct provider implementation based on `LLM_PROVIDER` env var.

#### `playwright/`
```
playwright/
├── PlaywrightTestRunner.ts   # High-level test runner (wraps TestOrchestratorUseCase)
├── spec-writer.ts            # Generates .spec.ts files
└── video-collector.ts        # Collects recorded videos
```

#### `persistence/`
```
persistence/
├── memory/                   # In-memory implementations of all 4 repository interfaces
├── mongo/
│   ├── MongoConnection.ts
│   └── BaseRepository.ts
└── artifacts/
    └── ArtifactsService.ts   # Reads/writes screenshots, videos, traces from disk
```

#### `auth/`
- `SalesforceAuthService.ts` — Reads `config/salesforceLogin.json` (stored auth cookies); exposes `getSalesforceAuth()`, `isSalesforceUrl()`. The Playwright controller calls `injectSalesforceAuthIfNeeded()` before any navigation to a Salesforce domain, injecting session cookies via `AddCookiesTool` to enable automatic login.

#### `logging/`
- `winston.logger.ts` — Winston logger with JSON / pretty formats
- `logger.interface.ts` — `ILogger` interface

---

### `src/utils/`
Pure, stateless helper functions.

| Module | Contents |
|---|---|
| `gherkin/parser.ts` | Wraps `@cucumber/gherkin` to parse feature text into domain models |
| `mapping/pattern-matcher.ts` | Step keyword / synonym pattern matching |
| `mapping/synonyms.ts` | Synonym dictionary for step verbs |
| `locator/snapshot-parser.ts` | Extracts elements from Playwright accessibility tree snapshots |

---

## Configuration System

### Environment files (backend)
```
.env                  # Shared base values
.env.development
.env.test
.env.production
```

### Required environment variables

| Variable | Type | Default | Description |
|---|---|---|---|
| `NODE_ENV` | enum | `development` | Runtime environment |
| `PORT` | number | `3000` | HTTP port |
| `LOG_LEVEL` | enum | `info` | `error \| warn \| info \| debug` |
| `MCP_PLAYWRIGHT_ENABLED` | boolean | `true` | Enable Playwright MCP |
| `LOCATOR_RESOLUTION_MODE` | enum | `pattern` | `pattern \| llm` |
| `LLM_PROVIDER` | string | `openai` | `openai \| azure-openai \| anthropic \| groq` |
| `LLM_API_KEY` | string | — | LLM provider API key |
| `LLM_MODEL` | string | `gpt-4` | Model name |
| `LLM_BASE_URL` | string | — | Base URL (required for Azure) |
| `LLM_API_VERSION` | string | — | Azure API version |
| `LLM_DEPLOYMENT_NAME` | string | — | Azure deployment name |
| `LLM_MAX_TOKENS` | number | `2048` | Max token limit |
| `LLM_TEMPERATURE` | number | `0.7` | LLM temperature |
| `MONGO_URI` | string | `mongodb://localhost:27017/no-code-automation` | MongoDB connection string |

### Config files (`config/`)
```
config/
├── default.ts             # Base defaults (port: 3000, llm defaults, mcp.playwright.timeout: 30000)
├── development.ts         # Development overrides
├── production.ts          # Production overrides
├── test.ts                # Test overrides
└── salesforceLogin.json   # Stored Salesforce session cookies for automated login
```

`loadConfig()` in `src/core/config.ts` deep-merges `default.ts` + environment config + Zod-validated env vars.

---

## API Reference

### Feature Parsing

| Method | Path | Description |
|---|---|---|
| POST | `/api/feature/parse` | Parse Gherkin text into `Feature` domain model |
| POST | `/api/feature/validate-syntax` | Validate Gherkin syntax, return errors |

### Step Mapping

| Method | Path | Description |
|---|---|---|
| POST | `/api/mapping/map-step` | Map a single step to a `UIAction` |
| POST | `/api/mapping/map-scenario` | Map all steps in a scenario |
| POST | `/api/mapping/check-step` | Check if a step can be mapped |

### MCP — Session Management

| Method | Path | Description |
|---|---|---|
| POST | `/api/mcp/sessions` | Create a new execution session |
| GET | `/api/mcp/sessions` | List all sessions |
| GET | `/api/mcp/sessions/:sessionId` | Get session info |
| DELETE | `/api/mcp/sessions/:sessionId` | Delete a session |
| GET | `/api/mcp/sessions/:sessionId/history` | Execution history for a session |

### MCP — Navigation (legacy, session-less)

| Method | Path |
|---|---|
| POST | `/api/mcp/navigate` |
| POST | `/api/mcp/navigate/history` |

### MCP — Snapshot

| Method | Path | Description |
|---|---|---|
| POST | `/api/mcp/snapshot` | Capture page accessibility snapshot |
| GET | `/api/mcp/snapshot/:sessionId` | Get cached snapshot for session |
| POST | `/api/mcp/snapshot/search` | Search elements in snapshot |

### MCP — Action Execution (legacy)

| Method | Path | Description |
|---|---|---|
| POST | `/api/mcp/execute` | Execute a single UIAction |
| POST | `/api/mcp/execute/batch` | Execute multiple UIActions |

### MCP — Playwright Individual Tools

**Navigation**

| Method | Path |
|---|---|
| POST | `/api/mcp/playwright/navigate` |
| POST | `/api/mcp/playwright/navigate-back` |
| POST | `/api/mcp/playwright/navigate-forward` |
| POST | `/api/mcp/playwright/click` |
| POST | `/api/mcp/playwright/type` |
| POST | `/api/mcp/playwright/press-key` |
| POST | `/api/mcp/playwright/select-option` |
| POST | `/api/mcp/playwright/hover` |
| POST | `/api/mcp/playwright/drag` |
| POST | `/api/mcp/playwright/file-upload` |
| POST | `/api/mcp/playwright/handle-dialog` |
| POST | `/api/mcp/playwright/close` |
| POST | `/api/mcp/playwright/resize` |

**Content**

| Method | Path |
|---|---|
| POST | `/api/mcp/playwright/take-screenshot` |
| POST | `/api/mcp/playwright/pdf-save` |
| POST | `/api/mcp/playwright/snapshot` |
| POST | `/api/mcp/playwright/console-messages` |
| POST | `/api/mcp/playwright/network-requests` |
| POST | `/api/mcp/playwright/tab-list` |
| POST | `/api/mcp/playwright/tab-new` |
| POST | `/api/mcp/playwright/tab-select` |
| POST | `/api/mcp/playwright/tab-close` |

**Utility / Auth**

| Method | Path | Description |
|---|---|---|
| POST | `/api/mcp/playwright/wait-for` | Wait for condition |
| POST | `/api/mcp/playwright/evaluate` | Execute JavaScript on the page |

### LLM

| Method | Path | Description |
|---|---|---|
| GET | `/api/llm/status` | LLM service status and configured provider |
| POST | `/api/llm/suggest-locator` | Suggest a CSS/XPath locator from DOM snapshot |
| POST | `/api/llm/generate-step-code` | Generate Playwright code for one step |
| POST | `/api/llm/generate-full-spec` | Generate a full `.spec.ts` from a feature |
| POST | `/api/llm/heal-step` | Repair a failing step using DOM snapshot |

### Execution

| Method | Path | Description |
|---|---|---|
| POST | `/api/execution/run` | Create and start a test execution |
| GET | `/api/execution/list` | List all executions with optional filters |
| GET | `/api/execution/running` | Get all currently running executions |
| GET | `/api/execution/:id` | Get full execution details |
| GET | `/api/execution/:id/status` | Lightweight status poll |
| POST | `/api/execution/:id/start` | Start or resume an existing execution |
| POST | `/api/execution/:id/cancel` | Cancel a running execution |
| POST | `/api/execution/:id/retry/:itemId` | Retry a failed scenario |
| GET | `/api/execution/:id/artifacts` | Get artifacts for an execution |
| GET | `/api/execution/:id/artifacts/files` | List artifact files from disk |
| GET | `/api/execution/:id/artifacts/:artifactId` | Download a specific artifact |
| DELETE | `/api/execution/:id` | Delete an execution and its artifacts |

### Health

| Method | Path |
|---|---|
| GET | `/api/health` |

---

## Standard API Response Shape

All endpoints return:

```json
{
  "success": true,
  "data": { ... },
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "...",
    "details": { ... }
  },
  "meta": {
    "timestamp": "2026-05-29T00:00:00.000Z",
    "requestId": "..."
  }
}
```

---

## Execution Pipeline

The full automation pipeline triggered by `POST /api/execution/run`:

```
Gherkin text
     │
     ▼
ParseFeatureUseCase          (application/feature)
     │  Feature + Scenarios
     ▼
MapScenarioUseCase           (application/mapping)
     │  MappedStep[] with UIAction
     ▼
ResolveLocatorUseCase        (application/locator)
     │  Pattern-based resolution
     │  ── if fails ──►  LlmResolveLocatorUseCase (LLM fallback)
     ▼
TestOrchestratorUseCase      (application/execution)
     │  Builds TestPlan, executes each step via PlaywrightMcpClient
     │  ── on step failure ──►  HealStepUseCase (LLM healing loop)
     ▼
spec-writer.ts               (infrastructure/playwright)
     │  Writes .spec.ts to artifacts/
     ▼
PlaywrightTestRunner         (infrastructure/playwright)
     │  Runs spec file
     ▼
CollectArtifactsUseCase      (application/execution)
     │  Collects screenshots, videos, traces
     ▼
ArtifactsService             (infrastructure/persistence/artifacts)
     │  Persists artifacts to disk under artifacts/<runId>/
     ▼
ExecutionResult stored via IExecutionResultRepository
```

---

## Web Application

Located in `web-app/`. A standalone Vite + React 19 SPA that consumes the backend API.

### Tech Stack

| Concern | Library |
|---|---|
| Framework | React 19 + TypeScript |
| Build | Vite |
| Styling | Tailwind CSS v4 |
| Routing | React Router v7 |
| Server state | TanStack React Query v5 |
| Global state | Zustand v5 |
| Code editor | Monaco Editor (`@monaco-editor/react`) |
| HTTP client | Axios |
| Icons | Lucide React |

### Routes

| Path | Page |
|---|---|
| `/` | Dashboard |
| `/editor` | Gherkin Editor |
| `/execution` | Active Execution Monitor |
| `/execution/:id` | Specific Execution Detail |
| `/results` | Results List |
| `/results/:id` | Single Result Detail |
| `/history` | Execution History |
| `/settings` | Settings |

### Frontend Layer Structure

```
web-app/src/
├── main.tsx               # Vite entry point
├── App.tsx                # BrowserRouter + Routes
├── types/                 # TypeScript interfaces (api.types, execution.types, feature.types, config.types)
├── config/                # apiConfig, editorConfig, defaults
├── services/              # Axios wrappers — one file per backend domain
│   ├── api.client.ts      # Axios instance + request/response interceptors
│   ├── execution.service.ts
│   ├── feature.service.ts
│   ├── mapping.service.ts
│   ├── mcp.service.ts
│   └── llm.service.ts
├── hooks/
│   └── useExecutionPolling.ts   # Polls GET /api/execution/status/:runId
├── stores/                # Zustand stores
│   ├── execution.store.ts
│   ├── editor.store.ts
│   ├── settings.store.ts
│   └── notification.store.ts
├── pages/                 # Route-level page components
│   ├── Dashboard/
│   ├── Editor/
│   ├── Execution/
│   ├── Results/
│   ├── History/
│   └── Settings/
├── components/
│   ├── ui/                # shadcn-style primitives (button, card, dialog, etc.)
│   ├── layout/            # Header, Sidebar, Footer, MainLayout
│   ├── common/            # StatusBadge, LoadingSpinner, ErrorMessage, ToastContainer
│   └── feature/           # BrowserConfigForm, ExecutionOptions, FeaturePreview
└── utils/                 # formatters, validators, gherkin.utils, storage.utils
```

### CORS

The backend allows any `http://localhost:517x` origin (Vite default port range). Configured in `src/core/app.ts`.

---

## Artifacts at Runtime

Generated test artifacts are stored under `artifacts/<runId>/`:

```
artifacts/
└── <runId>/
    ├── scripts/
    │   └── <runId>.spec.ts    # Generated Playwright spec
    ├── screenshots/
    ├── videos/
    └── traces/
        ├── *.network
        └── *.stacks
```

---

## Error Handling

All errors extend `AppError` from `src/core/errors/AppError.ts`.

| Class | HTTP Status |
|---|---|
| `ValidationError` | 400 |
| `UnauthorizedError` | 401 |
| `NotFoundError` | 404 |
| `ExternalServiceError` | 502 |
| `AppError` (base) | configurable |

The `errorHandler` middleware (mounted last in `app.ts`) catches all thrown errors and returns the standard `ApiResponse` shape. Operational errors log as `warn`; unexpected errors log as `error` with stack trace.

---

## Logging

- Library: **Winston**
- Interface: `ILogger` (from `src/infrastructure/logging/logger.interface.ts`)
- Implementation: `WinstonLogger` (from `src/infrastructure/logging/winston.logger.ts`)
- Service name: `no-code-automation`
- Output files: `logs/app.log`, `logs/error.log`, `logs/combined.log`
- Format controlled by `LOG_LEVEL` env var (`error | warn | info | debug`) and `logging.format` config (`json | pretty`)

---

## Persistence

Two persistence strategies exist:

| Strategy | When to use |
|---|---|
| In-memory (`infrastructure/persistence/memory/`) | Development, testing — no DB required |
| MongoDB (`infrastructure/persistence/mongo/`) | Production — requires `MONGO_URI` |

All four repository interfaces (`IFeatureRepository`, `ITestPlanRepository`, `IExecutionResultRepository`, `ILocatorRepository`) have in-memory implementations.  
MongoDB uses `BaseRepository.ts` with `MongoConnection.ts` for connection management.

---

## Step-by-Step: Build From Scratch

### 1. Prerequisites

- Node.js ≥ 18
- MongoDB (local or Atlas) — optional for in-memory mode
- LLM API key (OpenAI, Azure OpenAI, Anthropic, or Groq)

### 2. Clone and install backend dependencies

```bash
cd no-code
npm install
```

### 3. Create environment files

Create `.env` in the project root:

```env
NODE_ENV=development
PORT=3000
LOG_LEVEL=info

MCP_PLAYWRIGHT_ENABLED=true
LOCATOR_RESOLUTION_MODE=pattern

LLM_PROVIDER=openai
LLM_API_KEY=sk-...
LLM_MODEL=gpt-4

MONGO_URI=mongodb://localhost:27017/no-code-automation
```

For Azure OpenAI also set:
```env
LLM_PROVIDER=azure-openai
LLM_BASE_URL=https://<resource>.openai.azure.com
LLM_API_VERSION=2024-02-01
LLM_DEPLOYMENT_NAME=<deployment>
```

### 4. Build

```bash
npm run build        # compiles TypeScript to dist/
```

### 5. Run

```bash
npm run dev          # ts-node-dev with hot reload on port 3000
npm start            # compiled production build
```

The `predev` script kills port 3000 before starting.

### 6. Install and run the web app

```bash
cd web-app
npm install
npm run dev          # Vite dev server on a 517x port
```

Production build:

```bash
npm run build        # outputs to web-app/dist/
```

### 7. Run tests

```bash
# From project root
npm test             # jest unit tests
npm run test:watch   # watch mode
```

Unit tests are under `tests/unit/` mirroring the `src/` structure.

### 8. Verify the backend is running

```bash
curl http://localhost:3000/api/health
```

Expected:
```json
{ "status": "healthy", "timestamp": "...", "uptime": ... }
```

---

## Adding a New MCP Server

1. Create `src/infrastructure/mcp/<serverName>/` with a client implementing `IMcpClient`.
2. Register it in `src/infrastructure/mcp/common/McpClientFactory.ts`.
3. Add tool files under `src/infrastructure/mcp/<serverName>/tools/`.
4. Add routes in `src/api/routes/mcp.routes.ts`.
5. Add controller in `src/api/controllers/mcp/`.
6. No changes to domain or application layers required.

## Adding a New LLM Provider

1. Create `src/infrastructure/llm/providers/<ProviderName>Client.ts` extending `BaseLlmClient`.
2. Add the provider key to the `LlmProvider` type in `LlmClient.interface.ts`.
3. Register it in the `switch` statement inside `LlmClientFactory.create()`.
4. Add the provider name as a valid value in `envSchema.LLM_PROVIDER` inside `src/core/env.ts`.
