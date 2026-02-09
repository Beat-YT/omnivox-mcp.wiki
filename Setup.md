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

The `omnivox-connection/` directory contains a separate Electron app that logs into Omnivox, captures session cookies, and exports them to `data/`.

```bash
cd omnivox-connection
npm install
npm start
```

Log in through the Electron window. This creates:
- `data/raw_cookies.json` — Session cookies (Electron cookie array)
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

## Deploying to a VPS / Headless Server

The Electron auth app requires a desktop environment to display the Omnivox login page. On a headless server (VPS, Docker, etc.), you authenticate locally and copy the session files over.

### 1. Authenticate locally

Run the Electron app on your local machine:

```bash
cd omnivox-connection
npm install && npm start
```

Log in through the window. This generates files in the `data/` directory.

### 2. Copy session files to the server

Copy these two files to your server's `data/` directory:

| File | Purpose |
|---|---|
| `data/config.json` | Omnivox config (DefaultPage URL, auth Code, device ID) |
| `data/raw_cookies.json` | Session cookies from Electron |

```bash
scp data/config.json data/raw_cookies.json user@your-server:/path/to/omnivox-mcp/data/
```

### 3. Start the server

```bash
npm start
```

On first launch, Puppeteer imports the cookies into a persistent Chrome profile. After that, the `raw_cookies.json` file is no longer needed — the browser profile at `data/browser/` maintains the session.

> **Note:** If the Omnivox session expires, you'll need to re-authenticate locally and copy the files again. You can also copy the entire `data/browser/` directory if you want to transfer an established browser session directly.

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

- **Keep `data/` private.** It contains your Omnivox session, access key, and browser profile. Never commit it to git or share it publicly.
- **Access key = full access.** Anyone with your `data/accessKey.txt` can read your grades, messages, and documents. Treat it like a password. **Do not share your access key with anyone.**
- **HTTPS is essential.** Without it, the access key is sent in plaintext over the network. Always use a reverse proxy with TLS in production.
- **Download tokens are short-lived but reusable.** Token-based download links expire after 15 minutes but can be used multiple times within that window. Don't share them with untrusted parties.
- **Bind to localhost.** By default the server listens on all interfaces. When behind a reverse proxy, bind to localhost only: `PORT=3000 HOST=127.0.0.1 npm start` (or use firewall rules).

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
| `accessKey.txt` | API access key (auto-generated) |
