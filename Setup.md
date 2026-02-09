# Setup

## Prerequisites

- Node.js 18+
- An Omnivox student account at a supported Quebec college
- The Electron auth app (`omnivox-connection/`) to bootstrap your session

## Installation

```bash
git clone https://github.com/Beat-YT/omnivox-mcp.git
cd omnivox-mcp
npm install
```

## First Run

### 1. Authenticate with the Electron app

The `omnivox-connection/` directory contains a separate Electron app that logs into Omnivox, captures session cookies, and exports them to `data/`.

```bash
cd omnivox-connection
npm install
npm start
```

Log in through the Electron window. This creates:
- `data/raw_cookies.json` — Session cookies
- `data/config.json` — Omnivox config (DefaultPage URL, auth Code, device ID)

### 2. Start the server

```bash
npm start
```

The server runs on port 3000 by default (override with `PORT` env var).

On first launch, Puppeteer imports the Electron cookies into a persistent Chrome profile at `data/browser/`. After that, the browser session survives restarts without re-authentication.

### 3. Get your access key

The server auto-generates a 32-byte hex access key on first run, stored at `data/accessKey.txt`. All REST API requests require this key in the `x-mcp-auth` header.

The key is printed to the console on startup and can also be read from the file directly.

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3000` | Server port |
| `MCP_SERVER_URL` | `http://localhost:3000` | Base URL for generated download links |

## Runtime Data

The `data/` directory (gitignored) stores all runtime state:

| File | Purpose |
|---|---|
| `browser/` | Persistent Chrome profile (cookies, localStorage, etc.) |
| `raw_cookies.json` | Electron-exported session cookies (first run only) |
| `config.json` | Omnivox config (DefaultPage URL, auth Code, device ID) |
| `accessKey.txt` | API access key |
