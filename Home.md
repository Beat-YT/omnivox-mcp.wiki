# Omnivox MCP

An MCP (Model Context Protocol) server that exposes Quebec college student portals (Omnivox/Lea) through both MCP tools and a REST API. It runs a headless Puppeteer browser logged into Omnivox and transforms the mobile API responses into structured data.

## Features

- **28 MCP tools** across 6 domains (courses, grades, schedule, messaging, calendar, college)
- **REST API** with the same capabilities, secured by an auto-generated access key
- **File downloads** with temporary token-based links (no API key needed)
- **Internal messaging (MIO)** — read, search, send, flag, move, delete messages
- **Persistent browser session** — Chrome profile survives restarts, no repeated logins

## Is this safe?

**We never see your password or data.** Everything runs locally on your machine (or your own server):

- **You log in yourself** through the Electron app — your Omnivox password is entered directly on the official Omnivox login page. This project never asks for, stores, or transmits your password.
- **No external servers.** The MCP server runs entirely on your machine. Your data never passes through any third-party service — all requests go directly between your server and Omnivox.
- **Session stays local.** The browser session and cookies are stored in `~/.omnivox/` on your disk. Only you have access to them.
- **Open source.** The entire codebase is here for you to inspect. There are no hidden network calls, analytics, or telemetry.

## Disclaimer

This project is unofficial and not affiliated with, endorsed by, or associated with Skytech Communications, Omnivox, or any Quebec college. It is provided as-is for personal and educational use only. Use it at your own risk — the authors are not responsible for any consequences resulting from its use, including but not limited to account restrictions, data loss, or violations of your institution's terms of service.

## Wiki Pages

- [[Setup]] — Prerequisites, installation, and first run
- [[Architecture]] — How the system is structured
- [[MCP Tools]] — Full reference for all 28 MCP tools
- [[REST API]] — Full reference for all REST endpoints
- [[Authentication]] — Access keys, web tokens, and Omnivox auth
- [[Troubleshooting]] — Common issues and fixes
