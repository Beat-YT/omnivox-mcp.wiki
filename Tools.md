# Tools

The tools are the server's interface **for AI assistants**. Each one wraps a piece of Omnivox (grades, LÉA documents, MIO, the calendar...) and answers in **markdown written for a model to read**: summaries, flagged changes, IDs to use in the next call, and caveats such as "this list is incomplete, check the syllabus". Their descriptions also tell the model how to use them.

The same tools are served over MCP and over the REST gateway (`POST /tools/{tool-name}`); see [[Connecting Assistants]]. Over MCP the answer is a text block; over the gateway it is the same text as `text/markdown`. A few tools also produce a small JSON result (`get-terms`, `get-course-info`, `get-college-list`, `get-course-people`, `search-people`, `get-assignment-submit-link`, `get-service-link`), which the gateway returns instead of the text.

> **Not an API for your code.** Tool output is written for models and its wording, layout and contents change whenever that makes an assistant better at the job. Don't parse it. For data your program can rely on, use the `/Mobl/` proxy and the mobile API docs: [[Omnivox API]].

## Conventions

- All `term_id` parameters are optional and default to the current academic term (`YYYYN`, e.g. `20263`; list them with `get-terms`). They are left out of the tables below.
- `course_id` is the course number and group, e.g. `2434K5EM.1011`. Get it from `get-courses-summary`.
- **Delta tracked** tools remember what they returned last time (in `deltaSnapshots.json` in the data folder) and mark what is new or changed since the previous call.
- The live catalog with full input schemas is `GET /tools` or `GET /openapi.json` on a running server (or `omnivox tools` with the [shell wrapper](Connecting-Assistants#agents-with-a-shell-the-omnivox-wrapper)). It always matches the running version; this page can be out of date.

## Dashboard

| Tool | Params | What it does |
|---|---|---|
| `get-overview` | — | **Start here.** What's actionable right now: today's schedule, per-course new items (documents, announcements, assignments, grades), new MIO messages, upcoming evals, notifications, and featured college news. Delta tracked. |
| `get-terms` | — | Available terms with human-readable names, and the current default. |

## Courses & Grades

| Tool | Params | What it does |
|---|---|---|
| `get-courses-summary` | — | All courses with counts and totals. Returns `course_id` values. Delta tracked. |
| `get-course-info` | `course_id` | One course: code, group, title, teacher names. No grades (use `get-course-evals`). |
| `get-grades-summary` | — | Marks, class averages, remaining weight across all courses. Delta tracked. |
| `get-course-evals` | `course_id` | Full eval breakdown: marks, weights, class stats, bonus/penalty adjustments, teacher comments. Ungraded evals show no mark. **Incomplete**: evals the teacher hasn't entered in LÉA don't appear; reconcile with the syllabus. |
| `get-course-announcements` | `course_id` | Teacher announcements (communiqués) for a course. |
| `get-absences` | — | Absence summaries for all courses. Delta tracked. |
| `get-teachers` | `course_id` | The student's teachers with the course each one teaches, department, office, phone and MIO recipient ID. `course_id` keeps only the teachers of that course. |
| `download-grades-transcript` | `lang` | The transcript as a PDF: every final grade posted, class averages, R score per course and overall. Delivered the same way as `get-document-link`. `lang`: `ANG` (default) or `FRA`. |
| `download-progression-chart` | `lang`, `withPrealable` | The progression chart (grille de cheminement) as a PDF: every course of the program with its status, and the prerequisite rules. Delivered the same way as `get-document-link`. `withPrealable` (default true) includes the full list of prerequisites. |

## Documents

| Tool | Params | What it does |
|---|---|---|
| `get-course-documents` | `course_id` | List a course's documents. Returns `document_id` values. |
| `get-document-link` | `course_id`, `document_id` | Fetch a document: a download link valid 15 minutes when `MCP_SERVER_URL` is set, otherwise the file is saved to `<data folder>/downloads/` and its path returned. **Marks it as read on Omnivox.** |

## Assignments

| Tool | Params | What it does |
|---|---|---|
| `get-assignments-summary` | — | Per-course assignment counts, with the titles LÉA still lists as to hand in. Delta tracked. |
| `get-course-assignments` | `course_id` | A course's assignments with deadlines and what is in the hand-in deposit. Returns `assignment_id` values. **Incomplete**: many teachers never post assignments here, so cross-check the syllabus from `get-course-documents`. |
| `get-assignment-detail` | `course_id`, `assignment_id` | Deadline, instructions, deposit contents, teacher documents and corrected copies. Returns `file_id` values. A file in the deposit means something was uploaded, not that the work is finished. |
| `get-assignment-file-link` | `course_id`, `assignment_id`, `file_id`, `role` | Fetch an assignment file, delivered the same way as `get-document-link`. `role`: `teacher_document`, `submission`, or `correction`. |
| `get-assignment-submit-link` | `course_id`, `assignment_id` | Short link (15 min) that opens the Omnivox hand-in page, already logged in. **The user uploads the file themselves**: the tool never submits anything. Needs `MCP_SERVER_URL`; fails if online submission is closed for that assignment. |

## Schedule & Calendar

| Tool | Params | What it does |
|---|---|---|
| `get-calendar` | `page`, `range` | The real day-by-day calendar: classes, holidays, day swaps, cancelled classes, exams and deadlines. `range`: `today`, `week`, `month`, or `all` (default). Paginated via `page` (0-indexed). **Incomplete for deadlines**: exam and assignment dates only show up if the teacher entered them. |
| `get-schedule` | — | Static weekly timetable. Does **not** reflect holidays, day swaps or cancellations (use `get-calendar`). |
| `get-cancelled-classes` | — | Upcoming cancelled class sessions with time, course, teacher, room and teacher comment. |

## Messaging (MIO)

| Tool | Params | What it does |
|---|---|---|
| `get-mio-folders` | — | Folders with unread counts. Folder IDs are constants like `SEARCH_FOLDER_MioRecu`. Delta tracked. |
| `get-mio-messages` | `folder_id`, `last_id`, `count` | Messages from a folder (inbox by default). 21 at a time, up to 100 via `count`. Paginate with `last_id`. |
| `read-mio-message` | `message_id`, `mark_read` | Full content of one message, from any folder. `mark_read` sends a read receipt to the sender (default false). |
| `search-mio-messages` | `query`, `folder_id` | Full-text search, across all folders or one via `folder_id`. |
| `get-mio-attachment-link` | `message_id`, `attachment_id` | Fetch a MIO attachment, delivered the same way as `get-document-link`. |
| `get-course-people` | `course_id` | Teachers and students in a course (max 75). Returns recipient IDs. |
| `search-people` | `query` | Search students, teachers and employees by name. Returns recipient IDs. |
| `upload-mio-attachment` | `filename` | Uploads a file from `<data folder>/uploads/` to MIO and returns the `attachment_id` to pass to `send-mio-message` or `reply-mio-message`. See [[MIO Attachments]]. |
| `send-mio-message` | `recipient_id`, `subject`, `message`, `attachment_ids`, `hide_recipients` | **Sends a real message.** Confirm with the user first. `recipient_id` takes one ID or an array. `attachment_ids` attaches uploaded files, see [[MIO Attachments]]. `hide_recipients` (default false) hides recipients from each other (BCC). |
| `reply-mio-message` | `message_id`, `message`, `subject`, `attachment_ids`, `quote_original`, `reply_all` | **Sends a real reply** to the original sender, linked to the thread. Quotes the original by default; `reply_all` (default false) includes the other recipients. Subject defaults to "Re:" + original. `attachment_ids` attaches uploaded files, see [[MIO Attachments]]. |
| `flag-mio-message` | `message_id`, `important`, `mark_unread` | Flag as important and/or mark as unread (à relire). |
| `move-mio-message` | `message_id`, `folder_id` | Move to another folder. |
| `delete-mio-message` | `message_id` | Move to trash (not permanent). One ID or an array. |
| `restore-mio-message` | `message_id` | Restore from trash to the inbox. One ID or an array. |
| `create-mio-folder` | `name` | Create a new folder. |

## College

| Tool | Params | What it does |
|---|---|---|
| `get-college-news` | `news_id`, `last_id` | Latest college news. With `news_id`, that article in full; `last_id` pages through older news. |
| `get-college-list` | — | The colleges available to the user. |
| `get-college-documents` | — | Lists the official documents the college sent (admission letters, important dates, enrollment confirmations, notices), with which ones are unread or mandatory. Listing doesn't open them. |
| `download-college-document` | `document_id`, `student_approved` | Fetch a college document, delivered the same way as `get-document-link`. **Opening an unread one is recorded on the student's file**, so the tool refuses until `student_approved` is true: the assistant has to name the document and ask first. Documents already opened need no approval. Secured documents can only be opened in Omnivox. |
| `get-online-forms` | — | The college's online forms (workshop registrations, withdrawal requests, surveys) and whether each is open. Filling them stays in the Omnivox web portal. |

## Web-only services

| Tool | Params | What it does |
|---|---|---|
| `get-service-link` | `service` | Pre-authenticated link (15 min) to an Omnivox web-only service: transcript, progression chart, lockers, advisor appointments, printing credits, course registration, and so on. **Off by default**: it only works when the server sets `ENABLE_EXTERNAL_SERVICE_LINKS=true`, because the link logs into the user's full Omnivox account. Short link with `MCP_SERVER_URL`, raw single-use URL without. |

## Related

- [[Connecting Assistants]] — giving these tools to Claude or any other assistant
- [[Omnivox API]] — raw Omnivox JSON for your own code
- [`SKILL.md`](https://github.com/Beat-YT/omnivox-mcp/blob/main/SKILL.md) — how an agent should combine these tools, with workflows
- [Setup: environment variables](Setup#environment-variables) — `MCP_SERVER_URL`, `ENABLE_EXTERNAL_SERVICE_LINKS`
- [Troubleshooting: session & request errors](Troubleshooting#session--request-errors) — what a refused or failing tool means
