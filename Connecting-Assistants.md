# Connecting Assistants

This page is for **AI assistants**. The server gives them its [[Tools]] two ways: **MCP** (Streamable HTTP) for clients that support it, and the **REST tool gateway + OpenAPI spec** for everything else. Both serve the same tools, with the same names, descriptions and input schemas.

The tools are written for a model: what they return is markdown meant to be read as is, and their descriptions tell the model how to use them. If you are writing your own code instead of connecting an assistant, you want the raw data instead: see [[Omnivox API]].

Your access key lives at `<data folder>/accessKey.txt` — `data/` at the project root by default (printed on server startup).

## MCP clients

Connect to:

```
http://localhost:3000/mcp?key=YOUR_KEY
```

### Claude Code

```bash
claude mcp add --transport http omnivox "http://localhost:3000/mcp?key=YOUR_KEY"
```

### Claude Desktop / other Streamable HTTP clients

Add a remote MCP server with the URL above. For clients that configure JSON:

```json
{
  "mcpServers": {
    "omnivox": {
      "type": "http",
      "url": "http://localhost:3000/mcp?key=YOUR_KEY"
    }
  }
}
```

### stdio (deprecated)

`npm run start:stdio` lets an MCP client launch the server as a subprocess over stdin/stdout. It works, but HTTP mode is the supported path: stdio has no access key, no REST gateway, no download or hand-in links, and the client has to manage the process.

## Non-MCP assistants (OpenAPI / JSON tool definitions)

Many assistants and agent frameworks load tools from an OpenAPI document or a JSON tool list instead of MCP. The gateway turns every tool into a plain HTTP endpoint for them:

| Endpoint | What it returns |
|---|---|
| `GET /openapi.json` | OpenAPI 3.1 spec: one `POST /tools/{name}` operation per tool, with its description, its input as JSON Schema, `x-readOnly` markers, and its response type. Feed it to anything that imports OpenAPI (custom GPT actions, Open WebUI tool servers, Dify, LangChain OpenAPI toolkits, ...) |
| `GET /tools` | The same catalog as a flat JSON list: name, title, description, annotations and `inputSchema` per tool (`?names=a,b` to filter). Useful when converting tools to a framework's own format, e.g. OpenAI function calling |
| `POST /tools/{name}` | Runs the tool. Arguments go in the JSON body (`{}` when there are none) |

```bash
curl -X POST http://localhost:3000/tools/get-grades-summary \
  -H "Authorization: Bearer YOUR_KEY" -d '{}'
```

The gateway accepts JSON bodies regardless of `Content-Type`. The access key goes in `Authorization: Bearer` (what the spec declares), an `x-mcp-auth` header, or a `?key=` query parameter.

What a call returns:

- **`200`**: the tool's answer. For most tools that is **markdown** (`text/markdown`), the same text an MCP client gets, for the model to read as is. A few tools also produce a small structured result (`get-terms`, `get-course-info`, `get-teachers`, `get-course-people`, `search-people`, ...); for those the gateway returns that JSON instead. The spec says which is which.
- **`400`**: invalid arguments, with the failing fields in `issues`.
- **`404`**: unknown or disabled tool.
- **`409`**: Omnivox refused to answer: a mandatory college document or survey to complete, a maintenance window, an unavailable module, or an expired session. `error` holds a message for the assistant to pass on to the user. The spec declares this status, so assistant apps can show it as a normal tool result.
- **`500`**: server-side failure.

### Agents with a shell: the `omnivox` wrapper

For agents that work through a terminal rather than tool definitions, [`scripts/omnivox.sh`](https://github.com/Beat-YT/omnivox-mcp/blob/main/scripts/omnivox.sh) wraps the gateway in one command. It reads the access key from the data folder and talks to `http://127.0.0.1:3000`:

```bash
omnivox tools                          # list every tool with its input schema
omnivox tools get-overview,get-calendar
omnivox get-overview
omnivox get-course-documents '{"course_id": "2434H5EM.1012"}'
echo '{"course_id": "2434H5EM.1012"}' | omnivox get-course-documents
```

### Giving the assistant context

The repo's [`SKILL.md`](https://github.com/Beat-YT/omnivox-mcp/blob/main/SKILL.md) is a ready-made system-prompt companion: it explains what an agent needs to manage a student's term on its own, the `course_id` / `term_id` conventions, delta annotations, and the workflows that combine tools well (checking for new grades, tracking deadlines, triaging MIO). If your assistant supports skills or custom instructions, hand it that file.

## Exposure checklist

If the assistant isn't on the same machine as the server, don't just open port 3000 to the internet — put TLS in front and read the [security precautions](Setup#security-precautions). The access key in these URLs is your whole session.

## Related

- [[Tools]] — what each tool does and its parameters
- [[Omnivox API]] — raw JSON for your own code, instead of the tools
- [Setup: access key & connecting](Setup#4-access-key--connecting) — where the key comes from
- [Troubleshooting: MCP connection](Troubleshooting#mcp-connection) — client won't connect, key rejected
- [`SKILL.md`](https://github.com/Beat-YT/omnivox-mcp/blob/main/SKILL.md) — the agent guide to hand to the assistant
