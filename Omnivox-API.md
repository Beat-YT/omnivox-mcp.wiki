# Omnivox API

This page is for **your own code**: dashboards, bots, scripts, widgets, a custom client, a data export. For that you don't want the [[Tools]], which answer in markdown written for AI assistants. You want Omnivox's own data, and the server gives you two things for it:

- **The `/Mobl/` proxy**: send requests straight to the Omnivox mobile API through the server's logged-in session, and get back exactly what Omnivox answered.
- **The API docs** in the repo's [`docs/`](https://github.com/Beat-YT/omnivox-mcp/tree/main/docs): Omnivox has no public documentation for this API, so the project documents it endpoint by endpoint.

Together they are a plain HTTP + JSON API over your Omnivox account, usable from any language.

## The `/Mobl/` proxy

Any request to `/Mobl/...` on the server is forwarded to the same path on Omnivox. It runs inside the server's logged-in browser, through the mobile app's own request code, so the session cookies, the challenge-response auth and the encoding are handled for you. Any method and content type is accepted.

```bash
curl -X POST http://localhost:3000/Mobl/LeaEtudiant/GetNotesDetailModel \
  -H "Authorization: Bearer YOUR_KEY" -H "Content-Type: application/json" \
  -d '{"AnSession":"20261","noCours":"2434K6EM","noGroupe":"1011"}'
```

The response is Omnivox's, untouched: same status, same content type, same body. Nothing is reshaped, renamed or summarized.

**Access key:** send it as a header (`Authorization: Bearer YOUR_KEY` or `x-mcp-auth: YOUR_KEY`). Don't use `?key=` here: the proxy forwards the whole URL, query string included, so the key would travel to Omnivox with it.

**What can come back:**

| Status | Meaning |
|---|---|
| Omnivox's own | The request reached Omnivox. Usually `200`, **even for errors**: Omnivox signals blocks, maintenance and unavailable modules in the response body, not the status. Check the [common response envelope](https://github.com/Beat-YT/omnivox-mcp/blob/main/docs/README.md#common-response-envelope) (`NaviguerPage`, `IsPeriodeArret`, `IsAvailable`) before trusting the data |
| `400` | Omnivox answered with an HTTP error. Check the path and the request body |
| `401` / `403` | Missing / wrong access key |
| `409` | The server's Omnivox session is logged out. The request was not sent; `error` says so. Install a new session ([Setup: re-authentication](Setup#re-authentication)) |
| `502` | The server could not make the request (browser not ready, network failure) |

### Files and images

By default the proxy reads responses as text, which damages binary files. To download a file or an image, add the header `X-Mcp-Direct-Request: true` (or `1`):

```bash
curl "http://localhost:3000/Mobl/College/GetImageDefault" \
  -H "Authorization: Bearer YOUR_KEY" -H "X-Mcp-Direct-Request: true" \
  -o image.jpg
```

The request is then sent with the session cookies but without Omnivox's challenge, and the response is streamed byte for byte, whatever its size. HTTP errors come back with Omnivox's own status, such as `404`.

Use it for files and images only (`Get...Fichier`, `GetAttachement`, `GetImage...`, `GetPhoto...`). The JSON endpoints need the challenge, and without it can answer `200` with no data.

Some downloads change your account: fetching a LÉA document marks it as read, and fetching an unread college document is recorded on your student file.

## The docs

Start with [`docs/`](https://github.com/Beat-YT/omnivox-mcp/tree/main/docs). It covers what applies everywhere:

- **`AnSession`**: the term ID, `YYYYN` (e.g. `20263`). Many endpoints need it explicitly; valid values come back in `AnSessionDisponible`.
- **The common response envelope**: the fields every response carries and how errors show up in them.
- **Conventions**: grades are fixed-point ×100 (`8840` = 88.40) and "no value" is `null` or an int sentinel (`2147483647` / `-2147483648`).

Then one page per module, with request bodies and response shapes:

| Module | What's in it |
|---|---|
| [Lea](https://github.com/Beat-YT/omnivox-mcp/blob/main/docs/mobl/Lea.md) | LÉA: courses, documents, assignments, grades and evaluations, absences, teachers, announcements |
| [Mio](https://github.com/Beat-YT/omnivox-mcp/blob/main/docs/mobl/Mio.md) | MIO messaging: folders, messages, search, sending, recipients |
| [Horaire](https://github.com/Beat-YT/omnivox-mcp/blob/main/docs/mobl/Horaire.md) / [Calendrier](https://github.com/Beat-YT/omnivox-mcp/blob/main/docs/mobl/Calendrier.md) / [CoursAnnule](https://github.com/Beat-YT/omnivox-mcp/blob/main/docs/mobl/CoursAnnule.md) | Weekly schedule, day-by-day calendar, cancelled classes |
| [College](https://github.com/Beat-YT/omnivox-mcp/blob/main/docs/mobl/College.md) | News, events, communities |
| [App](https://github.com/Beat-YT/omnivox-mcp/blob/main/docs/mobl/App.md) | Initialization, notifications, the service manifest |

…and more (student card, photo, official documents, forms, payment centre, ...) in the [module index](https://github.com/Beat-YT/omnivox-mcp/blob/main/docs/README.md#modules).

For how the app itself uses the API: [the service manifest](https://github.com/Beat-YT/omnivox-mcp/blob/main/docs/services.md), [the native bridge](https://github.com/Beat-YT/omnivox-mcp/blob/main/docs/native-bridge.md) and [the web handoff](https://github.com/Beat-YT/omnivox-mcp/blob/main/docs/web-handoff.md).

## Why not just call the tools?

You can (`POST /tools/{name}` is plain HTTP), but it's a poor fit for code:

- Tools answer in **markdown** for a model, mostly. Parsing it is fragile.
- Tools are reworded, merged and reshaped whenever it makes assistants better, and any of those changes can break your parser.
- The `/Mobl/` shapes are Omnivox's, not this project's: they change only when Skytech changes them.

The reverse is also true: an assistant is better served by the tools than by raw `/Mobl/` JSON, since the tools already resolve IDs, decode the ×100 grades, flag what changed and warn about incomplete data.

## Related

- [[Tools]] — the assistant-facing interface, for comparison
- [[Setup]] — getting the server and its access key
- [README: in your own projects](https://github.com/Beat-YT/omnivox-mcp/blob/main/README.md#in-your-own-projects) — ideas for what to build
- [README: will this break?](https://github.com/Beat-YT/omnivox-mcp/blob/main/README.md#will-this-break) — how stable the underlying session is
- [`docs/`](https://github.com/Beat-YT/omnivox-mcp/tree/main/docs) — contributions welcome: if you document a new endpoint, open a pull request
