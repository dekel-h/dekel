# API Contract — `/api/v1`

## Conventions

- JSON in and out (`Content-Type: application/json`), except audio parts, Markdown exports and archives.
- **Auth:** every `/api/v1/*` route requires a valid session cookie (`__Host-mi_session`). If it is missing or invalid the route returns `401`. State-changing methods also require the `Origin` header to match the app origin (CSRF guard).
- **Validation:** every body, query and path parameter is checked with a Zod schema. A failure returns `400` with `{ error: { code: "validation_error", details: [...] } }`.
- **Errors:** `{ error: { code, message, details? } }`. Codes are `validation_error`, `unauthorized`, `forbidden`, `not_found`, `conflict`, `spend_limit_exceeded`, `provider_error`, `internal`.
- **Pagination:** cursor-based, `?limit=` (max 100) and `?cursor=`, with `next_cursor` in the response.
- **Long operations** return `202 Accepted` with a resource the client polls, for example a run or a meeting status.
- Every response includes source meeting IDs. Results that refer to transcript content include `start_ms` timestamps.

## Auth (outside `/api/v1`)

| Method | Path | Description |
|---|---|---|
| GET | `/auth/google/start?intent=signin\|calendar` | Redirect to Google (PKCE + state). `calendar` asks for the read-only Calendar scope incrementally |
| GET | `/auth/google/callback` | Exchange the code, check the allowlisted email, create the session, store the encrypted refresh token |
| POST | `/auth/logout` | Revoke the session |
| GET | `/api/v1/me` | Current user, connected-calendar status, settings summary |

## Meetings

| Method | Path | Description |
|---|---|---|
| GET | `/meetings` | List. Filters: `from`, `to`, `participant`, `q` (title), `status`, `has_transcript`, `include_deleted` |
| GET | `/meetings/:id` | Metadata, participants, runs summary, statuses |
| POST | `/meetings` | Create `{ title, started_at?, ended_at?, calendar_event_id?, language?, participants? }` → `201`. If `calendar_event_id` is already linked, returns `409` |
| PATCH | `/meetings/:id` | Update title, description, times, language, participants, speaker mapping, calendar link |
| DELETE | `/meetings/:id` | Soft delete (to trash). `?purge=true` permanently deletes the D1 rows and R2 objects. Purge requires the meeting to be in the trash already |

## Audio upload (addition to spec)

Uploads use R2 multipart through the Worker. Parts are ≤ 50 MB and every part except the last is ≥ 5 MiB.

| Method | Path | Description |
|---|---|---|
| POST | `/meetings/:id/audio/uploads` | `{ filename, mime, bytes, sha256? }` → `{ upload_id, part_size }` |
| PUT | `/meetings/:id/audio/uploads/:uploadId/parts/:n` | Raw bytes → `{ etag }` |
| POST | `/meetings/:id/audio/uploads/:uploadId/complete` | `{ parts:[{n,etag}] }`. Finalizes, records size/duration, and optionally starts transcription (`auto_transcribe`) |
| DELETE | `/meetings/:id/audio/uploads/:uploadId` | Abort |
| GET | `/meetings/:id/audio` | Stream audio (supports `Range`) for playback |
| DELETE | `/meetings/:id/audio` | Delete audio now. Transcripts are kept |

## Transcripts

| Method | Path | Description |
|---|---|---|
| GET | `/meetings/:id/transcript` | Canonical transcript: `{ format: "json"\|"md" }` via `?format=`; segments with speaker + timestamps |
| POST | `/meetings/:id/transcribe` | `{ providers: [{ provider, model?, options? }], select_preferred?: bool }` → `202 { runs:[…] }`. Returns `402 spend_limit_exceeded` if the estimate exceeds the limit, and `409` if an identical run exists (with its id) |
| GET | `/meetings/:id/transcriptions` | All runs: provider, model, options, status, timing, cost, WER |
| GET | `/meetings/:id/transcriptions/:runId` | One run's normalized output (`?raw=true` for the raw provider JSON) |
| POST | `/meetings/:id/transcriptions/:runId/select` | Make this run canonical. The previous canonical transcript is moved to `history/` |
| PATCH | `/meetings/:id/transcript` | Save corrections `{ segments:[{seq, text?, speaker?}] , base_version }`. Uses optimistic concurrency, so a stale `base_version` returns `409`. The previous version goes to `history/` |

## Summaries

| Method | Path | Description |
|---|---|---|
| GET | `/meetings/:id/summary` | `{ markdown, structured, summary_run_id, model, generated_at }` |
| POST | `/meetings/:id/summarize` | `{ model?, output_language? }` → `202`. Creates a new `summary_run`; the old ones are kept |
| PATCH | `/meetings/:id/summary` | Manual edit of the Markdown and/or structured fields. The previous version goes to `history/` |
| GET/PATCH | `/meetings/:id/action-items[/:itemId]` | List, update status/owner/due (marks `origin=user`) |
| GET/POST/PATCH/DELETE | `/meetings/:id/notes[/:noteId]` | User notes |

## Search

| Method | Path | Description |
|---|---|---|
| GET | `/search?q=&from=&to=&participant=` | Meetings ranked across title/summary/participants/transcript. Each hit has `meeting_id`, a snippet, and the field it matched |
| GET | `/search/transcripts?q=&meeting_id=&from=&to=` | Segment hits: `{ meeting_id, start_ms, speaker, snippet }` |
| GET | `/search/decisions?q=&from=&to=` | Decisions with source meeting + timestamp |
| GET | `/search/actions?q=&status=&owner=&due_before=` | Action items across meetings |

## Calendar

| Method | Path | Description |
|---|---|---|
| GET | `/calendar/events?from=&to=` | Mirrored events plus the linked meeting id, if any |
| POST | `/calendar/sync` | Incremental sync now (full sync on `?full=true`) → summary of changes |
| GET/PATCH | `/calendar/calendars` | Which calendars to sync |

## Export

| Method | Path | Description |
|---|---|---|
| GET | `/export/meetings/:id?format=md\|zip` | `md`: a single Markdown document (summary + transcript + notes). `zip`: the meeting's whole R2 folder |
| POST | `/export/archive` | `{ include_audio: false }` → `202 { export_id }`. Builds a zip of all meetings plus a D1 JSON dump in R2 |
| GET | `/export/archive/:exportId` | Status, then a download stream |

## Benchmark

| Method | Path | Description |
|---|---|---|
| PUT | `/benchmark/references/:meetingId` | Upload or save a human-corrected reference transcript |
| POST | `/benchmark/references/:meetingId/score` | Compute WER/CER (overall, Hebrew-only, English-only tokens) for every run of that meeting |
| GET | `/benchmark/summary` | Aggregates per provider/model/options: mean WER, processing time, cost/hour |

## Settings and usage

| Method | Path | Description |
|---|---|---|
| GET/PATCH | `/settings` | Default providers, retention, spend limit, summary language, timezone |
| GET | `/usage?month=2026-12` | Totals by provider and kind |

## Internal (not part of the user API)

| Method | Path | Description |
|---|---|---|
| GET | `/media/:token` | HMAC-signed, expiring (≤ 2 h), single-meeting audio stream for providers |
| POST | `/webhooks/transcription/:provider` | Provider callback. Each request is verified with the provider's signature or a per-run secret, then forwarded to the Workflow instance |

## MCP (Week 4)

`/mcp` (Streamable HTTP, OAuth 2.1). The tools are read-only and call the same service layer as the API: `search_meetings`, `get_meeting`, `get_transcript`, `get_summary`, `search_transcripts`, `get_action_items`, `get_decisions`, `compare_meetings`. Every call is written to `audit_log`. Results include `meeting_id` and segment timestamps.
