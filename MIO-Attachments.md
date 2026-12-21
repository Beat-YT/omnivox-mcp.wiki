# MIO Attachments

Attaching a file to a MIO message takes two steps. The file is uploaded to MIO first, which gives an `attachment_id`. That ID is then passed to `send-mio-message` or `reply-mio-message`.

There are two ways to upload a file:

| The file is... | Use |
|---|---|
| On the machine that runs the server | The `upload-mio-attachment` tool |
| Somewhere the server cannot read | The `POST /mio/attachments` endpoint |

## 1. Upload the file

### With the tool

1. Put the file in the `uploads/` folder of the [data folder](Setup#2-the-data-folder). By default that is `data/uploads/` at the project root. With Docker it is the `uploads/` folder inside the data folder you mounted. The server creates the folder when it starts.
2. Call `upload-mio-attachment` with the name of the file:

```json
{ "filename": "lab-report.pdf" }
```

The answer gives the `attachment_id`. The tool reads files from that folder only, and takes the file by its name.

### With the endpoint

For an assistant or a script that cannot put a file in that folder, send the file to the server over HTTP:

```bash
curl --data-binary @lab-report.pdf \
  -H "Authorization: Bearer YOUR_KEY" \
  "http://localhost:3000/mio/attachments?filename=lab-report.pdf"
```

```json
{ "attachment_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890", "name": "lab-report.pdf", "size": 48213 }
```

- **The access key is required**, as on every other endpoint: `Authorization: Bearer YOUR_KEY`, an `x-mcp-auth` header, or a `?key=` query parameter. See [Setup: access key & connecting](Setup#4-access-key--connecting) for where the key comes from.
- **The body is the file itself.** With curl that is `--data-binary @file`. A form upload (`curl -F`, multipart form data) is answered with `400`.
- **`filename` is the name the recipient sees.** URL-encode it when it has accents or special characters.

| Status | Meaning |
|---|---|
| `200` | The file is uploaded. `attachment_id` is the ID to send with the message |
| `400` | The request has no `filename`, an empty body, or a multipart form body |
| `409` | MIO refused the file, or Omnivox refused the request (expired session, maintenance window, a mandatory document to open). `error` says why |
| `500` | Server-side failure |

## 2. Send the message

Pass the IDs in `attachment_ids` of `send-mio-message` or `reply-mio-message`, 10 at most:

```json
{
  "recipient_id": "RECIPIENT_ID",
  "subject": "Lab report",
  "message": "Hello, here is my lab report.",
  "attachment_ids": ["a1b2c3d4-e5f6-7890-abcd-ef1234567890"]
}
```

Both tools send a real message to a real person. The assistant shows the recipient, the subject, the body and the attached files to the user before it sends.

## File names

- A file name needs an extension.
- These characters are removed from the name: `/ ? < > \ : * | , "`
- Omnivox simplifies the name the recipient sees: accents, apostrophes and parentheses are removed, and spaces become underscores. `Rapport d'été (v2).pdf` arrives as `Rapport_dete_v2.pdf`.

## Limits

- An `attachment_id` works for one message. To send the same file in another message, upload it again.
- Uploaded files wait in the server's memory until a message uses them. After a server restart, upload them again.
- An upload has two minutes to finish.
- MIO can refuse a file. The answer says why.

## Related

- [[Tools]]: the catalog of tools, with `upload-mio-attachment`, `send-mio-message` and `reply-mio-message`
- [[Connecting Assistants]]: the REST gateway that runs the tools over HTTP
- [Setup: security precautions](Setup#security-precautions): what the access key gives access to
