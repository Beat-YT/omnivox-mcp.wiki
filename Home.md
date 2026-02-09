# Omnivox MCP

An MCP (Model Context Protocol) server that exposes Quebec college student portals (Omnivox/Lea) through both MCP tools and a REST API. It runs a headless Puppeteer browser logged into Omnivox and transforms the mobile API responses into structured data.

## Features

- **28 MCP tools** across 6 domains (courses, grades, schedule, messaging, calendar, college)
- **REST API** with the same capabilities, secured by an auto-generated access key
- **File downloads** with temporary token-based links (no API key needed)
- **Internal messaging (MIO)** — read, search, send, flag, move, delete messages
- **Persistent browser session** — Chrome profile survives restarts, no repeated logins

## Wiki Pages

- [[Setup]] — Prerequisites, installation, and first run
- [[Architecture]] — How the system is structured
- [[MCP Tools]] — Full reference for all 28 MCP tools
- [[REST API]] — Full reference for all REST endpoints
- [[Authentication]] — Access keys, web tokens, and Omnivox auth
