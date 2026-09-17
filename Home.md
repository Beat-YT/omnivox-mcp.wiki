# Omnivox MCP

A self-hosted bridge to Omnivox — the Quebec college student portal — for AI assistants, side projects, and curious tinkerers. One instance = one Omnivox account, running on your own machine or server.

This wiki is the **operator's manual**: getting the server running and keeping it happy.

- [[Setup]] — prerequisites, installation, first login, Docker, VPS deployment, security precautions
- [[Connecting Assistants]] — hooking up Claude and other assistants, MCP or not
- [[Tools]] — the full catalog of tools with parameters and behavior notes
- [[Troubleshooting]] — common issues and fixes

Everything else lives in the repo:

- [README](https://github.com/Beat-YT/omnivox-mcp#readme) — what this project is, the API surface (tools gateway, OpenAPI spec, `/Mobl/*` proxy), and the security model
- [`docs/`](https://github.com/Beat-YT/omnivox-mcp/tree/main/docs) — the reverse-engineered Omnivox mobile API documentation
- [`SKILL.md`](https://github.com/Beat-YT/omnivox-mcp/blob/main/SKILL.md) — agent guidelines and workflows, ready to hand to an assistant
- `GET /tools` and `GET /openapi.json` on a running server — the live tool catalog, always current

## Disclaimer

This project is unofficial and not affiliated with, endorsed by, or associated with Skytech Communications, Omnivox, or any Quebec college. It is provided as-is for personal and educational use only. Use it at your own risk.
