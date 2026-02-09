# Authentication

Omnivox MCP has three authentication layers: Omnivox session auth (handled by Puppeteer), API access keys (for REST endpoints), and web tokens (for download links).

## Omnivox Session (Puppeteer)

The server runs a persistent Puppeteer browser logged into Omnivox. On first launch, session cookies from the Electron auth app are imported into a Chrome profile at `data/browser/`. After that, the browser profile persists across restarts — no re-authentication needed unless the session expires on Omnivox's side.

All requests to Omnivox go through this browser:
- **API calls** use `Skytech.Commun.Utils.HttpRequestWorker.PostJSON` inside `page.evaluate()`, so Omnivox's own JS handles challenge-response auth automatically
- **Downloads** use `fetch()` in a new browser page with `credentials: 'include'`, so cookies are sent automatically
- **Page loads** use iframes within the main page, inheriting the session

## Access Key (REST API)

All REST API endpoints require the `x-mcp-auth` header with a 32-byte hex access key.

The key is auto-generated on first run and stored at `data/accessKey.txt`. It's printed to the console on startup.

```bash
# Example request
curl -H "x-mcp-auth: YOUR_KEY_HERE" http://localhost:3000/lea/courses
```

**Exceptions:** The `/download/document` and `/download/assignment-file` routes skip access key validation — they use web tokens instead.

The MCP endpoint at `/mcp` also skips access key validation (it has its own auth).

## Web Tokens (Download Links)

The `get-document-link` and `get-assignment-file-link` MCP tools generate temporary download URLs that users can open directly in their browser without needing the API key.

- Tokens are opaque 24-character IDs
- They expire after **15 minutes**
- Each token encodes the document/file parameters and can only be used for its intended download
- Tokens are stored in-memory and cleaned up periodically
- Tokens are **not** consumed on use — they can be reused until they expire
