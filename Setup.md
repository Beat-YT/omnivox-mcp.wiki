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

The `omnivox-connection/` directory contains a separate Electron app that logs into Omnivox and captures session cookies.

```bash
cd omnivox-connection
npm install
npm start
```

Log in through the Electron window. When authentication completes, a success dialog confirms that the files have been saved. This creates:
- `~/.omnivox/cookies.json` — Session cookies
- `~/.omnivox/config.json` — Omnivox config (DefaultPage URL, auth Code, device ID)

The files are also written to the current working directory for easy transfer to a remote server.

### 2. Start the server

```bash
cd ..
npm start
```

The server runs on port 3000 by default (override with `PORT` env var).

On first launch, Puppeteer imports the cookies into a persistent Chrome profile at `~/.omnivox/browser/`. After that, the browser session survives restarts without re-authentication.

### 3. Get your access key

The server auto-generates a 32-byte hex access key on first run, stored at `~/.omnivox/accessKey.txt`. All REST API requests require this key in the `x-mcp-auth` header.

The key is printed to the console on startup and can also be read from the file directly.

## Deploying to a VPS / Headless Server

The Electron auth app requires a desktop environment to display the Omnivox login page. On a headless server (VPS, Docker, etc.), you authenticate locally and copy the session files over.

### 1. Authenticate locally

Run the Electron app on your local machine:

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

On first launch, Puppeteer imports the cookies into a persistent Chrome profile. After that, the `cookies.json` file is no longer needed — the browser profile at `~/.omnivox/browser/` maintains the session.

> **Note:** If the Omnivox session expires, you'll need to re-authenticate locally and copy the files again. Running the Electron app again automatically deletes the stale browser profile.

### 4. Reverse proxy with Nginx (recommended)

Do not expose the server directly to the internet. Use Nginx as a reverse proxy with HTTPS to encrypt traffic — the access key and session cookies are sent in headers.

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
- **Access key = full access.** Anyone with your `~/.omnivox/accessKey.txt` can read your grades, messages, and documents. Treat it like a password. **Do not share your access key with anyone.**
- **HTTPS is essential.** Without it, the access key is sent in plaintext over the network. Always use a reverse proxy with TLS in production.
- **Download tokens are short-lived but reusable.** Token-based download links expire after 15 minutes but can be used multiple times within that window. Don't share them with untrusted parties.
- **Bind to localhost.** By default the server listens on all interfaces. When behind a reverse proxy, bind to localhost only: `PORT=3000 HOST=127.0.0.1 npm start` (or use firewall rules).

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3000` | Server port |
| `OMNIVOX_DATA_DIR` | `~/.omnivox` | Data directory for config, cookies, browser profile, and access key |
| `MCP_SERVER_URL` | *(none)* | Optional. Public base URL for generated download links |

## Runtime Data

The `~/.omnivox/` directory (override with `OMNIVOX_DATA_DIR`) stores all runtime state:

| File | Purpose |
|---|---|
| `browser/` | Persistent Chrome profile (cookies, localStorage, etc.) |
| `cookies.json` | Session cookies from the Electron auth app (first run only) |
| `config.json` | Omnivox config (DefaultPage URL, auth Code, device ID) |
| `accessKey.txt` | API access key (auto-generated) |
