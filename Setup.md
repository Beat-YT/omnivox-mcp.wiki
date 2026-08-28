# Setup

## Prerequisites

- Node.js 18+
- An Omnivox student account at a supported Quebec college
- The Electron auth app (`omnivox-connection/`) to bootstrap your session (requires a desktop environment)

## Installation

```bash
git clone https://github.com/Beat-YT/omnivox-mcp.git
cd omnivox-mcp
npm install
```

## First Run

### 1. Authenticate with the Electron app

The `omnivox-connection/` directory contains a separate Electron app that logs into Omnivox and captures session cookies. Your password (and 2-Step Verification, if enabled) is entered directly on the official Omnivox login page — the app only captures the resulting session.

```bash
cd omnivox-connection
npm install
npm start
```

Log in through the Electron window. When authentication completes, a success dialog confirms that the files have been saved. This creates:
- `~/.omnivox/cookies.json` — session cookies
- `~/.omnivox/config.json` — Omnivox config (DefaultPage URL, auth Code, device ID)

The files are also written to the current working directory for easy transfer to a remote server.

### 2. Start the server

```bash
cd ..
npm start
```

The server runs on port 3000 by default (override with `PORT`).

On first launch, Puppeteer imports the cookies into a persistent Chrome profile at `~/.omnivox/browser/`. After that, the browser session survives restarts without re-authentication.

### 3. Get your access key

The server auto-generates a 32-byte hex access key on first run, stored at `~/.omnivox/accessKey.txt`. Every request needs it — as the `x-mcp-auth` header or `Authorization: Bearer` for HTTP endpoints, or as the `?key=` query parameter for the MCP endpoint.

The key is printed to the console on startup and can also be read from the file directly.

### 4. Connect something

See [[Connecting Assistants]] for MCP client configs and non-MCP options.

## Re-authentication

If the Omnivox session expires or you want a different account:

```bash
npm run reset
cd omnivox-connection && npm start
# Log in, wait for the success dialog, then close the window
cd .. && npm start
```

`npm run reset` deletes `~/.omnivox/browser/`, `cookies.json`, and `config.json` so the server starts fresh.

## Docker

Authenticate on the host first (the Electron app needs a desktop), then:

```bash
docker compose up -d
```

The included `docker-compose.yml`:

- mounts `~/.omnivox` (or `OMNIVOX_DATA_DIR`) into the container at `/data/omnivox`
- exposes port 3000
- sets `BROWSER_REFRESH_INTERVAL=10` to keep the session alive on long-running instances
- wires a healthcheck against `GET /health`

If the container shouldn't be reachable from other machines, bind the port to loopback in the compose file: `"127.0.0.1:3000:3000"`.

## Deploying to a VPS / Headless Server

The Electron auth app requires a desktop environment. On a headless server, authenticate locally and copy the session files over.

### 1. Authenticate locally

```bash
cd omnivox-connection
npm install && npm start
```

Log in through the window. The success dialog shows where the files were saved — they're also written to the current working directory for easy transfer.

### 2. Copy session files to the server

Copy these two files to `~/.omnivox/` on the server:

| File | Purpose |
|---|---|
| `cookies.json` | Session cookies from Electron |
| `config.json` | Omnivox config (DefaultPage URL, auth Code, device ID) |

```bash
scp cookies.json config.json user@your-server:~/.omnivox/
```

### 3. Start the server

```bash
npm start
```

On first launch, Puppeteer imports the cookies into a persistent Chrome profile. After that, `cookies.json` is no longer needed — the browser profile at `~/.omnivox/browser/` maintains the session.

> **Note:** If the Omnivox session expires, re-authenticate locally and copy the files again. Running the Electron app again automatically deletes the stale browser profile.

For long-running servers, set `BROWSER_REFRESH_INTERVAL` (e.g. `10`) to keep the session alive between uses.

### 4. Reverse proxy with Nginx (recommended)

Do not expose the server directly to the internet. Use Nginx as a reverse proxy with HTTPS to encrypt traffic — the access key and session data are sent in headers.

```nginx
server {
    listen 443 ssl;
    server_name omnivox.example.com;

    ssl_certificate     /etc/letsencrypt/live/omnivox.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/omnivox.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        # SSE support for MCP transport
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 86400s;
    }
}
```

When using a reverse proxy, set `MCP_SERVER_URL` to your public URL so download links point to the right place:

```bash
MCP_SERVER_URL=https://omnivox.example.com npm start
```

## Security Precautions

- **Keep `~/.omnivox/` private.** It contains your Omnivox session, access key, and browser profile. Never share it publicly.
- **Access key = full access.** Anyone with your `~/.omnivox/accessKey.txt` can read your grades and messages, and send MIO as you. Treat it like a password. To rotate it, delete the file — a new key is generated on the next start.
- **HTTPS is essential** if the server is reachable beyond your machine. Without it, the access key travels in plaintext.
- **The server listens on all interfaces** and has no bind-address option — restrict access with firewall rules, the Docker loopback port bind (`"127.0.0.1:3000:3000"`), or by keeping it behind the reverse proxy.
- **Download tokens are short-lived but reusable.** Token-based download links expire after 15 minutes but can be used multiple times within that window. Don't share them with untrusted parties.

## Environment Variables

Set as environment variables or in a `.env` file at the project root:

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3000` | Server port |
| `OMNIVOX_DATA_DIR` | `~/.omnivox` | Data directory for config, cookies, browser profile, and access key |
| `MCP_SERVER_URL` | *(none)* | Optional. Public base URL that enables download link generation (`get-document-link` / `get-assignment-file-link` / `get-mio-attachment-link`) |
| `BROWSER_SLEEP` | `false` | When `true`, the browser closes after 5 minutes of inactivity and relaunches on the next request. Saves memory at the cost of a cold-start delay |
| `BROWSER_REFRESH_INTERVAL` | *(disabled)* | Interval in **minutes** between automatic page refreshes to keep the Omnivox session alive. Recommended for long-lived instances (e.g. `10`). Disabled when `BROWSER_SLEEP` is `true` |

## Runtime Data

The `~/.omnivox/` directory (override with `OMNIVOX_DATA_DIR`) stores all runtime state:

| File | Purpose |
|---|---|
| `browser/` | Persistent Chrome profile (cookies, localStorage, etc.) |
| `cookies.json` | Session cookies from the Electron auth app (first run only) |
| `config.json` | Omnivox config (DefaultPage URL, auth Code, device ID) |
| `accessKey.txt` | API access key (auto-generated) |
| `deltaSnapshots.json` | Persisted "what changed since last call" snapshots |
