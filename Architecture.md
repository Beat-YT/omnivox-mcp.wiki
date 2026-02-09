# Architecture

## Startup Flow

The Express app (`src/index.js`) initializes in this order:

1. Access key (generates/loads API auth key)
2. MCP tools (auto-discovered from `src/mcp/tools/`)
3. Puppeteer browser instance
4. MCP router mounted at `/mcp`
5. Access key validation middleware
6. Route files dynamically loaded from `src/mcp/routes/`

## Layer Architecture

```
MCP Tools (src/mcp/tools/)       REST Routes (src/mcp/routes/)
         \                              /
          \                            /
     Transformers (src/mcp/transformers/) + Schemas (src/mcp/schemas/)
                     |
           API Requests (src/omnivox-api/requests/)
                     |
              Puppeteer Browser
           (src/omnivox-api/puppet/)
```

All HTTP requests to Omnivox go through Puppeteer:

- **POST/JSON requests** use `makeSkytechRequest()`, which calls `Skytech.Commun.Utils.HttpRequestWorker.PostJSON` inside the browser via `page.evaluate()`. This lets Omnivox's own JS handle challenge-response auth automatically.
- **Download requests** use `makePuppeteerDownload()`, which opens a new browser page and runs `fetch()` with an `X-Ovx-Download` header. A request interceptor strips this header and overrides with navigation headers so Omnivox sees a real browser navigation.
- **Page loads** (for grade evaluations) use `loadPageInFrame()`, which creates a hidden iframe in the main page and returns the frame for DOM access.

## Key Modules

### Puppeteer (`src/omnivox-api/puppet/`)

| File | Purpose |
|---|---|
| `index.ts` | Browser lifecycle, `makeSkytechRequest()`, `makePuppeteerDownload()`, `loadPageInFrame()` |
| `interceptors.ts` | Blocks noisy requests (logging, Omnigarder), transforms download requests into navigations |
| `ovxInjection.js` | Injects `OvxNatif` bridge so Omnivox thinks it's running in the native iOS app |
| `userAgent.js` | Builds the OVX user-agent string with device ID and auth code |

### MCP Layer (`src/mcp/`)

| Directory | Purpose |
|---|---|
| `tools/` | MCP tool registrations, auto-discovered at startup |
| `routes/` | Express routers for REST API, auto-discovered at startup |
| `transformers/` | Convert raw API responses into validated Zod schemas |
| `schemas/` | Zod schemas defining structured output shapes |
| `server.ts` | MCP server instance and SSE transport |

### Path Aliases (tsconfig.json)

| Alias | Maps to |
|---|---|
| `@api/*` | `src/omnivox-api/requests/*` |
| `@schemas/*` | `src/mcp/schemas/*` |
| `@transformers/*` | `src/mcp/transformers/*` |
| `@typings/*` | `src/omnivox-api/typings/*` |
| `@common/*` | `src/common/*` |

## Key Patterns

- **ES Modules** — `"type": "module"`, all imports use ESM syntax
- **Mixed JS/TS** — Core files (`index.js`, security) are JavaScript; MCP layer and API requests are TypeScript
- **Plugin Discovery** — Both MCP tools and routes are auto-loaded by scanning their directories
- **Term ID Caching** — `src/common/omnivoxHelper.ts` caches the current term ID for 5 days. Most tools/routes accept an optional `term_id` parameter, falling back to the cached current term
- **No build step** — TypeScript runs directly via `tsx`
