# Omnivox MCP

A self-hosted bridge to Omnivox — the Quebec college student portal — for AI assistants, side projects, and curious tinkerers. One instance = one Omnivox account, running on your own machine or server.

This wiki is the **operator's manual**: getting the server running and keeping it happy.

## Two ways in

The server logs into Omnivox once and opens that session to two kinds of clients:

| You are... | Use | What you get |
|---|---|---|
| **An AI assistant** (Claude, custom GPTs, Open WebUI, agent frameworks) | The **tools**, over MCP or the REST tool gateway | Markdown written for a model to read, with usage guidance in each tool's description |
| **Your own code** (dashboards, bots, scripts, apps) | The **`/Mobl/*` proxy** and the API docs in [`docs/`](https://github.com/Beat-YT/omnivox-mcp/tree/main/docs) | Omnivox's own raw JSON, straight from its mobile API |

The tools are not an API for programs: their output is shaped for a model, and its wording changes whenever that helps the model. To build on the data, see [[Omnivox API]].

## Pages

- [[Setup]] — prerequisites, installation, first login, Docker, VPS deployment, security precautions
- [[Connecting Assistants]] — hooking up Claude and other assistants, MCP or not
- [[Tools]] — the catalog of tools an assistant gets, with parameters and behavior notes
- [[Omnivox API]] — the `/Mobl/*` proxy and the mobile API docs, for your own code
- [[Troubleshooting]] — common issues and fixes

## Disclaimer

This project is unofficial and not affiliated with, endorsed by, or associated with Skytech Communications, Omnivox, or any Quebec college. It is provided as-is for personal and educational use only. Use it at your own risk.

## Related

- [README](https://github.com/Beat-YT/omnivox-mcp#readme) — what this project is, the security model, and why Omnivox updates don't break it
- [`docs/`](https://github.com/Beat-YT/omnivox-mcp/tree/main/docs) — the reverse-engineered Omnivox mobile API documentation
- [`SKILL.md`](https://github.com/Beat-YT/omnivox-mcp/blob/main/SKILL.md) — agent guidelines and workflows, ready to hand to an assistant
- [Releases](https://github.com/Beat-YT/omnivox-mcp/releases/latest) — the Windows connection app (`omnivox-connection.exe`)
- [Issues](https://github.com/Beat-YT/omnivox-mcp/issues) — bugs, questions, endpoints you've charted
