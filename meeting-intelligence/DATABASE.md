# Database (D1) and Storage (R2)

R2 is the **source of truth** for documents (Markdown, JSON, audio). D1 is the **structured metadata and index layer**. D1 should be rebuildable from R2 (`metadata.json` + run JSON), except for operational tables (sessions, audit log), which are not part of the archive.

All timestamps are ISO-8601 UTC `TEXT`. Booleans are `INTEGER` 0/1. All schema changes go through numbered migrations in `migrations/` (`wrangler d1 migrations apply`).

## 1. ID conventions

- Meetings: `meeting_YYYYMMDD_NNN`, as in the spec. The date is the meeting's start date in the configured timezone and `NNN` is the next free number for that date. The ID is generated inside the insert, and a UNIQUE conflict is retried, which is safe for a single user. **The ID never changes**, even if the meeting date is later edited.
- Other entities: prefixed ULIDs (`run_01J…`, `act_01J…`, `dec_01J…`). They sort by time and are safe to expose.

## 2. Spec tables, with proposed additions

Additions to the spec's fields are marked **+**, with the reason.

### meetings
| Field | Type | Notes |
|---|---|---|
| id | TEXT PK | `meeting_20261222_001` |
| **+ user_id** | TEXT NOT NULL | future multi-user; FK users |
| calendar_event_id | TEXT NULL | FK calendar_events.id; **UNIQUE where not null** (no duplicate meetings per event) |
| title | TEXT NOT NULL | |
| description | TEXT | |
| started_at / ended_at | TEXT | |
| **+ timezone** | TEXT | IANA zone used for the ID and display |
| language | TEXT | primary language (`he`, `en`, `mixed`) |
| status | TEXT NOT NULL | see ARCHITECTURE.md §3 |
| **+ status_error** | TEXT | last failure message |
| **+ source** | TEXT | `upload` / `recording` / `calendar` |
| summary_key / transcript_key / audio_key | TEXT | R2 keys |
| **+ audio_sha256 / audio_bytes / audio_seconds / audio_mime** | | dedup + cost estimation |
| **+ audio_delete_after** | TEXT | retention policy target |
| **+ selected_run_id** | TEXT | canonical transcription run |
| **+ deleted_at** | TEXT | soft delete (trash) before purge |
| created_at / updated_at | TEXT | |

### participants
Spec fields (`id, meeting_id, name, email, speaker_id`). **+** `UNIQUE(meeting_id, email)` where the email is not null. **+** `is_organizer`. The speaker mapping (provider label `speaker_0` → participant) is stored here and applied when the transcript is rendered. It never rewrites the raw output.

### transcription_runs
Spec fields (`id, meeting_id, provider, model, language, transcript_key, processing_time, estimated_cost, wer_score, is_selected, created_at`), plus:
| Field | Why |
|---|---|
| **+ status, error** | async lifecycle |
| **+ options_json** | language hint, diarization, vocabulary: needed to compare benchmark runs fairly |
| **+ external_job_id** | webhook/poll correlation |
| **+ raw_key, normalized_key** | immutable raw provider JSON and normalized JSON in R2 (`transcript_key` holds the rendered `.md`) |
| **+ audio_seconds** | cost per hour |
| **+ started_at, completed_at** | `processing_time` (ms) is derived from these |
| **+ idempotency_key** UNIQUE | avoids processing the same audio, provider and options twice |

`is_selected` is kept for spec compatibility, but `meetings.selected_run_id` is authoritative. A partial unique index enforces one selected run per meeting.

### action_items / decisions
Spec fields, plus **+** `origin` (`ai`/`user`), **+** `summary_run_id`, **+** `created_at/updated_at`, and on action items **+** `completed_at`. Re-summarization replaces only `origin='ai'` rows that the user has not edited.

### notes
As in the spec. The canonical content is also mirrored to `notes.md` in R2 on every save.

## 3. Additional tables

| Table | Purpose |
|---|---|
| `users` | one row now; email, display name, settings JSON |
| `sessions` | `id` = SHA-256 of the cookie token, user_id, created/expires/last_seen, user agent |
| `oauth_accounts` | provider, subject, scopes, **encrypted** refresh token (AES-GCM, key-versioned), access token expiry |
| `calendars` | Google calendar id, name, `sync_token`, last_synced_at, enabled |
| `calendar_events` | Google event mirror: `UNIQUE(calendar_id, google_event_id)`, etag, title, start/end, attendees JSON, meeting link, status (confirmed/cancelled), updated |
| `transcript_segments` | `meeting_id, run_id, seq, start_ms, end_ms, speaker, text`, for search with timestamps (rows for the **selected** run only) |
| `summary_runs` | provider, model, tokens in/out, cost, status, summary JSON key, created_at. Summaries are never overwritten |
| `usage_events` | kind (`transcription`/`llm`), provider, model, units, cost_usd, meeting_id, created_at. Monthly totals and spend limits come from this table |
| `settings` | key/value: default providers, audio retention days, monthly spend limit, summary language |
| `audit_log` | actor (`ui`/`mcp:<client>`), action, resource ids, ip, created_at. Required for MCP access logging |
| `benchmark_references` | meeting_id, reference transcript R2 key (human-corrected ground truth), notes |
| `benchmark_scores` | run_id, metric (`wer`, `wer_he`, `wer_en`, `cer`, `der`…), value, computed_at |

## 4. Indexes

```
meetings(user_id, started_at DESC)            -- dashboard, date filters
meetings(status)                              -- "meetings without transcripts"
UNIQUE meetings(calendar_event_id) WHERE calendar_event_id IS NOT NULL
participants(meeting_id); participants(email)
calendar_events(start_at); UNIQUE calendar_events(calendar_id, google_event_id)
transcription_runs(meeting_id, created_at)
UNIQUE transcription_runs(meeting_id) WHERE is_selected = 1
action_items(status, due_date); decisions(meeting_id)
transcript_segments(meeting_id, seq)
usage_events(created_at)
```

## 5. Full-text search

**Plan:** FTS5 virtual tables kept in sync by application code. Triggers are avoided so that export and rebuild stay simple.

```sql
CREATE VIRTUAL TABLE segments_fts USING fts5(
  text, meeting_id UNINDEXED, segment_id UNINDEXED,
  tokenize = 'trigram'            -- fallback: 'unicode61 remove_diacritics 2'
);
CREATE VIRTUAL TABLE meetings_fts USING fts5(
  title, description, summary_text, participants_text,
  meeting_id UNINDEXED, tokenize = 'trigram'
);
```

**Why trigram:** Hebrew attaches one-letter prefixes (ו ה ב ל מ ש כ) directly to words, so `unicode61` tokens for "בפגישה" never match a search for "פגישה". Trigram tokens support substring matching in both Hebrew and English, and they ignore niqqud once text is normalized. The trade-off is index size (about 3× the text) and a 3-character minimum query, which is fine at single-user scale. Queries shorter than 3 characters fall back to `LIKE`.

**Normalization before indexing and querying:** NFC, strip niqqud/cantillation (U+0591–U+05C7), lower-case Latin.

**Things to verify in Week 3 before relying on this:**
1. Run `SELECT sqlite_version();` and create a trigram FTS table on the real D1 database. D1's indexing guide recommends trigram, but no page states the SQLite version, and trigram needs ≥ 3.34.
2. Export behaviour. Standard `wrangler d1 export` still skips virtual tables. Since 2026-11 `--compatibility sqlite3_cli_only` includes FTS5 tables, but that dump can only be loaded into the SQLite CLI, not back into D1. The **re-importable** backup therefore excludes FTS (drop/export/recreate, or base tables only), and the index is rebuilt from `transcript_segments`.

If FTS5 or trigram is unsuitable, the fallback is `LIKE` over the normalized `transcript_segments.text`. That is acceptable for thousands of meetings and does not block the MVP.

## 6. R2 layout

```
meetings/{YYYY}/{MM}/{meeting_id}/
  metadata.json                 meeting, participants, runs, statuses, storage refs
  transcript.md                 canonical (selected run + corrections)
  transcript.json               canonical normalized form (segments/speakers/timestamps)
  summary.md                    rendered from summary.json
  summary.json                  structured LLM output of the current summary
  notes.md
  original_audio.{ext}          optional; retention-policy controlled
  transcriptions/
    {run_id}.raw.json           exact provider response, immutable
    {run_id}.json               normalized, immutable
    {run_id}.md                 rendered, immutable
  summaries/{summary_run_id}.json   every generated summary, immutable
  history/
    transcript.{iso-ts}.md      previous canonical versions before each edit
    summary.{iso-ts}.md
benchmark/references/{meeting_id}.md   human-corrected ground truth
exports/{iso-ts}/archive.zip           generated archives (lifecycle rule: delete after 7 days)
```

The spec uses `transcriptions/{provider}.md`. This plan keys files by run ID so that a second run from the same provider (a different model or options) cannot overwrite the first. `metadata.json` maps each run ID to its provider.

The `{YYYY}/{MM}` path segment comes from the meeting's original start date and is never moved. D1 stores the full keys.

## 7. Initial migration outline (`0001_init.sql`)

Creates every table above with foreign keys (`ON DELETE CASCADE` from meetings to children), the indexes in §4, and the FTS tables in §5. It also seeds the single `users` row (from the `OWNER_EMAIL` var at first login, not in SQL) and the default `settings`. The full SQL is written in Week 1 and reviewed against this document.
