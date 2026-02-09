# MCP Tools

All tools are read-only unless noted. Most accept an optional `term_id` parameter — if omitted, the current term is used automatically.

## Overview & Terms

### `get-overview`
Get a summary of all new and unread items across all services: new MIO messages, documents, announcements, assignments, grades, and college forms. Best starting point to see what needs attention.

| Parameter | Type | Required |
|---|---|---|
| `term_id` | string | No |

### `get-terms`
Get the list of available academic terms and the current default term, with human-readable names.

_No parameters._

---

## Calendar

### `get-calendar`
Retrieve upcoming calendar events (classes, exams, assignments, holidays, etc.).

| Parameter | Type | Required |
|---|---|---|
| `page` | number | No |

---

## College

### `get-college-list`
Retrieve the list of colleges available to the user.

_No parameters._

### `get-college-news`
Retrieve the latest news and announcements from the college.

_No parameters._

---

## Courses

### `get-courses-summary`
Retrieve a summary of courses for a given term.

| Parameter | Type | Required |
|---|---|---|
| `term_id` | string | No |

### `get-course-info`
Retrieve info about a specific course, including teacher names and grade summary.

| Parameter | Type | Required |
|---|---|---|
| `course_id` | string | Yes |
| `term_id` | string | No |

> `course_id` format: `{code}.{group}` (e.g. `420-2B4-EM.00001`)

### `get-course-documents`
Retrieve a list of documents for a specific course.

| Parameter | Type | Required |
|---|---|---|
| `course_id` | string | Yes |
| `term_id` | string | No |

### `get-course-announcements`
Retrieve announcements (communiques) for a specific course.

| Parameter | Type | Required |
|---|---|---|
| `course_id` | string | Yes |
| `term_id` | string | No |

### `get-course-assignments`
Retrieve the list of assignments for a specific course.

| Parameter | Type | Required |
|---|---|---|
| `course_id` | string | Yes |
| `term_id` | string | No |

### `get-assignment-detail`
Retrieve detailed information about a specific assignment, including instructions, submissions, and corrections.

| Parameter | Type | Required |
|---|---|---|
| `course_id` | string | Yes |
| `assignment_id` | string | Yes |
| `term_id` | string | No |

### `get-assignments-summary`
Retrieve a per-course summary of assignments for a given term.

| Parameter | Type | Required |
|---|---|---|
| `term_id` | string | No |

---

## Grades

### `get-grades-summary`
Retrieve grade summaries for all courses in a given term.

| Parameter | Type | Required |
|---|---|---|
| `term_id` | string | No |

### `get-course-evals`
Retrieve evaluations, grades, course summary and grade evolution for a specific course.

| Parameter | Type | Required |
|---|---|---|
| `course_id` | string | Yes |
| `term_id` | string | No |

### `get-absences`
Retrieve absence summaries for all courses in a given term.

| Parameter | Type | Required |
|---|---|---|
| `term_id` | string | No |

---

## Downloads

### `download-document`
Download a document by its ID from Lea. Returns the file content directly as a base64 blob.

| Parameter | Type | Required |
|---|---|---|
| `course_id` | string | Yes |
| `document_id` | string | Yes |
| `term_id` | string | No |

### `download-assignment-file`
Download a file from an assignment. Returns the file content directly as a base64 blob.

| Parameter | Type | Required |
|---|---|---|
| `course_id` | string | Yes |
| `assignment_id` | string | Yes |
| `file_id` | string | Yes |
| `role` | `teacher_document` \| `submission` \| `correction` | Yes |
| `term_id` | string | No |

### `get-document-link`
Generate a temporary download link for a Lea document. The link expires after 15 minutes. Give this link to the user so they can open the file in their browser.

| Parameter | Type | Required |
|---|---|---|
| `course_id` | string | Yes |
| `document_id` | string | Yes |
| `term_id` | string | No |

### `get-assignment-file-link`
Generate a temporary download link for an assignment file. The link expires after 15 minutes. Give this link to the user so they can open the file in their browser.

| Parameter | Type | Required |
|---|---|---|
| `course_id` | string | Yes |
| `assignment_id` | string | Yes |
| `file_id` | string | Yes |
| `role` | `teacher_document` \| `submission` \| `correction` | Yes |
| `term_id` | string | No |

---

## Schedule

### `get-schedule`
Retrieve the weekly class schedule (timetable) for a given term.

| Parameter | Type | Required |
|---|---|---|
| `term_id` | string | No |

---

## MIO (Internal Messaging)

### `get-mio-folders`
Retrieve the list of MIO folders and their unread counts.

_No parameters._

### `get-mio-messages`
Retrieve MIO messages from a folder. Supports pagination via `last_id`.

| Parameter | Type | Required |
|---|---|---|
| `folder` | string | No (defaults to inbox) |
| `last_id` | string | No |

### `search-mio-messages`
Search MIO messages by text in a specific folder.

| Parameter | Type | Required |
|---|---|---|
| `query` | string | Yes |
| `folder` | string | No (defaults to inbox) |

### `send-mio-message`
Send a new MIO message to a recipient. **Destructive.**

| Parameter | Type | Required |
|---|---|---|
| `to` | string | Yes |
| `subject` | string | Yes |
| `message` | string | Yes |

### `flag-mio-message`
Set flag indicators (starred, re-read) on a MIO message. **Destructive.**

| Parameter | Type | Required |
|---|---|---|
| `message_id` | string | Yes |
| `starred` | boolean | Yes |
| `reread` | boolean | Yes |

### `move-mio-message`
Move a MIO message to a different folder. **Destructive.**

| Parameter | Type | Required |
|---|---|---|
| `message_id` | string | Yes |
| `folder_id` | string | Yes |

### `delete-mio-message`
Delete a MIO message (moves to trash, not permanent). **Destructive.**

| Parameter | Type | Required |
|---|---|---|
| `message_id` | string | Yes |

### `create-mio-folder`
Create a new custom folder in MIO. **Destructive.**

| Parameter | Type | Required |
|---|---|---|
| `name` | string | Yes |
