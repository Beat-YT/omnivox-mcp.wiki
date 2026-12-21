# Troubleshooting

Quick fixes for common issues. Each section includes the symptom, cause, and fix.

> **Check your data directory first.** The server prints `Data directory: <path>` on startup: that's where it looks for `session.json` and keeps its config, browser profile, and access key. The default is the `data/` folder at the project root, overridable with `OMNIVOX_DATA_DIR`. If things aren't where you expect, check for an override in:
> - **Environment:** `echo $OMNIVOX_DATA_DIR`
> - **`.env` file** in the project root
> - **`docker-compose.yml`** `environment` section
>
> If it's set anywhere, that's where the server is reading/writing — not the default `data/` folder.

---

## Connection App

### Connection app won't start

**Symptom:** `npm start` in `omnivox-connection/` fails or nothing happens.

**Fix:** On Windows, skip the source install entirely: download `omnivox-connection.exe` from the [releases page](https://github.com/Beat-YT/omnivox-mcp/releases/latest) and run it. Elsewhere, reinstall its dependencies:
```bash
cd omnivox-connection
rm -rf node_modules
npm install
npm start
```

If you're on Linux and see GPU/display errors, make sure you have a desktop environment. The connection app cannot run headless: it opens a real browser window.

### Login page is blank or doesn't load

**Symptom:** The app's window opens but shows a white/blank page.

**Cause:** Network issue, or Omnivox is down.

**Fix:** Check that you can access `https://mobl.omnivox.ca` in a regular browser. If Omnivox is up, try restarting the connection app.

### App never offers the file after logging in

**Symptom:** You logged in and see the Omnivox home page, but the app never offers `session.json` to save.

**Cause:** The app captures the session when Omnivox calls `WebUI.SetDefaultPage` internally. If the login flow changed or was interrupted, this command may not have fired.

**Fix:** Close the window and try again. Make sure you complete the full login: enter credentials, go through any verification steps, and wait for the main Omnivox portal to load.

### Can't find the saved file

**Symptom:** You saved `session.json` but can't find it.

**Cause:** The app saves the file through a save dialog, so it went wherever you chose (typically your Downloads folder).

**Fix:** Find it and move it into your data folder. The app does not place it there for you. See [Setup: the data folder](Setup#2-the-data-folder).

---

## Server Startup

### "No config.json in ..."

**Symptom:** Server crashes on start with `No config.json in <path>. Log in with the auth app and place session.json there.`

**Cause:** The server has never been given a session: there is no `session.json` to import and no `config.json` from an earlier one. The connection app doesn't place the file automatically; you save it yourself and move it into the data folder.

**Fix:**
1. Run the connection app, complete login, and save `session.json` (see above)
2. Place it in the data folder shown in the error message and verify:
   ```bash
   ls data/session.json
   ```
3. If deploying to a remote server, copy the file into the server's data folder:
   ```bash
   scp session.json user@server:omnivox-mcp/data/
   ```
4. Make sure `OMNIVOX_DATA_DIR` points at that folder (unset, the server uses `data/` at the project root)
5. Start the server again

### `session.json` disappeared from the data folder

**Symptom:** The file you placed in the data folder is gone after the server started.

**Cause:** This is expected. `session.json` is one time only: the server imports it into `config.json` and the `browser/` profile, then deletes it.

**Fix:** Nothing to do. The session now lives in `browser/` and survives restarts. See [what the server does with `session.json`](Setup#what-the-server-does-with-sessionjson).

### New `session.json` is ignored

**Symptom:** You placed a new `session.json` in the data folder but the server is still on the old session (or still logged out), and the file is still there.

**Cause:** The file is only read at startup.

**Fix:** Restart the server. It will wipe the old config and browser profile, import the new session and delete the file. If the file is still there after a restart, check the startup log for a browser launch error and that the file is in the folder printed as `Data directory:`.

### Still using `cookies.json` + `config.json`

**Symptom:** You followed an older guide and have a `cookies.json` and a `config.json` from the connection app.

**Cause:** Those two files were replaced by a single `session.json`. The server no longer reads `cookies.json`, so a new install set up with them starts logged out. An install that was already running is not affected: its session is in `browser/`.

**Fix:** Get the current connection app (the `.exe` from the releases page, or `git pull` and run it from source), log in again and place the `session.json` it gives you in the data folder. A leftover `cookies.json` in the data folder is unused and can be deleted.

### Puppeteer fails to launch (Linux)

**Symptom:** Error mentioning missing shared libraries, `libnss3`, `libatk`, `libgbm`, etc.

**Cause:** Chromium needs system libraries that aren't installed.

**Fix (Debian/Ubuntu):**
```bash
sudo apt-get update && sudo apt-get install -y \
  ca-certificates fonts-liberation libasound2 libatk-bridge2.0-0 \
  libatk1.0-0 libcups2 libdbus-1-3 libdrm2 libgbm1 libgtk-3-0 \
  libnspr4 libnss3 libx11-xcb1 libxcomposite1 libxdamage1 \
  libxfixes3 libxrandr2 libxshmfence1 xdg-utils
```

The Dockerfile already includes these — this only affects native Linux installs.

### Port already in use

**Symptom:** `EADDRINUSE: address already in use :::3000`

**Fix:** Either kill the existing process or use a different port:
```bash
PORT=3001 npm start
```

---

## Session & Request Errors

### Requests suddenly start failing

**Symptom:** Tools that were working now answer that the Omnivox session has expired or was logged out (a `409` on the REST gateway and the `/Mobl/` proxy).

**Cause:** The Omnivox session expired. Sessions don't last forever: Omnivox may invalidate them after inactivity or periodically.

**Fix:** Install a new session:
1. Run the connection app, log in and save a new `session.json`
2. Place it in the data folder
3. Restart the server

No reset is needed: on startup the server sees the new `session.json`, wipes the stale config and browser profile itself, and deletes the file once imported. The access key does not change. Setting `BROWSER_REFRESH_INTERVAL` (e.g. `10`) on a long-running instance helps the session last.

### "Skytech is not defined" or timeout waiting for Skytech

**Symptom:** Server starts but hangs or errors with a timeout on the Skytech check.

**Cause:** The Omnivox page didn't load properly — usually a session issue or network problem.

**Fix:**
1. Check your internet connection
2. Verify Omnivox is accessible: `https://mobl.omnivox.ca`
3. Re-authenticate: place a new `session.json` from the connection app in the data folder and restart

### Tools refuse with a mandatory document, survey or maintenance message

**Symptom:** Tools answer that a mandatory college document or survey has to be completed first, that a module is unavailable, or that Omnivox is in maintenance (a `409` on the REST gateway).

**Cause:** Omnivox itself is refusing, and the official app would show the same block. An unopened mandatory college document can block LÉA requests until it is opened; a maintenance window returns no data at all.

**Fix:**
- **Mandatory document:** `get-college-documents` tells you which one it is. Open it in Omnivox (app or website), or let your assistant open it with `download-college-document`. The assistant has to ask you first, since opening it is recorded on your student file.
- **Survey:** answer it yourself in Omnivox.
- **Maintenance:** wait until it ends.

On the `/Mobl/` proxy these blocks don't show up as a `409`: Omnivox answers `200` and says so in the response envelope. See [[Omnivox API]].

### Download, hand-in or service links don't work

**Symptom:** A link from `get-document-link`, `get-assignment-file-link`, `get-mio-attachment-link`, `get-assignment-submit-link` or `get-service-link` fails, or the tool gives no link at all.

**Cause and fix:**
- **401 "Invalid or expired":** links last 15 minutes, and they are kept in memory, so a server restart also invalidates them. Ask the tool for a new one.
- **403 on a service link:** `ENABLE_EXTERNAL_SERVICE_LINKS` is off. It is checked again when the link is opened, so turning it off also disables links already handed out.
- **The link points at the wrong host:** `MCP_SERVER_URL` must be the URL clients actually reach the server at (your public domain behind the reverse proxy).
- **The tool returns a file path instead of a link:** `MCP_SERVER_URL` is not set, so the file was saved to `<data folder>/downloads/` on the server. `get-assignment-submit-link` fails without it.

---

## Cross-Machine Setup

### Copied the file but server still fails

**Symptom:** You copied `session.json` to the server but it still says `No config.json in ...`.

**Cause:** The file isn't in the directory the server actually reads.

**Fix:** The server reads the data folder from `OMNIVOX_DATA_DIR`, falling back to `data/` at the project root. Put the file where the server looks:
```bash
mkdir -p data
cp session.json data/
npm start
```

### Permission denied on the data folder

**Symptom:** Server can't read or write the data folder.

**Fix:**
```bash
chmod 700 data
chmod 600 data/*.json
```

---

## Docker

### Container can't find the session

**Symptom:** Container starts but crashes with `No config.json in /data/omnivox`.

**Cause:** The volume mount isn't mapping to a folder that has your `session.json`.

**Fix:** The `docker-compose.yml` mounts a host folder into the container at `/data/omnivox`. Check the `volumes` line points at your data folder, and make sure that folder has `session.json` before the first start:
```bash
ls /path/to/your/data/session.json
docker compose up --build
```

On a host where you can't mount a volume, the `OMNIVOX_SESSION` environment variable can carry the contents of `session.json` instead (see [Setup: environment variables](Setup#environment-variables)).

### Chromium crashes inside container

**Symptom:** Puppeteer errors about sandbox or GPU.

**Cause:** Chrome runs as root in the container, and Chrome refuses to start its sandbox as root.

**Fix:** Set `BROWSER_LAUNCH_ARGS=--no-sandbox --disable-setuid-sandbox` in the compose file's `environment` (the example compose file has it; a compose file written from an older example may not). If you're using a custom base image, also make sure the deps from the Dockerfile's `apt-get install` are present.

---

## MCP Connection

### MCP client can't connect

**Symptom:** Your MCP client (Claude Desktop, etc.) fails to connect to `http://localhost:3000/mcp?key=...`.

**Fix:**
1. Verify the server is running: `curl http://localhost:3000/mcp?key=YOUR_KEY`
2. Check the access key matches `<data folder>/accessKey.txt`
3. Make sure you're using the Streamable HTTP transport, not STDIO

### Access key doesn't work

**Symptom:** 401 or 403 on every request.

**Fix:** The access key is in `<data folder>/accessKey.txt`. If you've run `npm run reset`, a new key is generated on the next server start — update your client config with the new key.

---

## Still stuck?

Open an issue: https://github.com/Beat-YT/omnivox-mcp/issues

## Related

- [[Setup]] — the data folder, re-authentication, environment variables
- [[Connecting Assistants]] — MCP and REST gateway configuration, status codes
- [[Omnivox API]] — `/Mobl/` proxy errors and the Omnivox response envelope
- [`docs/README.md`](https://github.com/Beat-YT/omnivox-mcp/blob/main/docs/README.md#common-response-envelope) — how Omnivox signals blocks and maintenance
