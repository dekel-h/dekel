# Personal Meeting Intelligence

**Status:** Planning. No application code yet.
**Spec:** Product Requirements & Technical Specification v1.0, 2026-12-22.
**Owner:** single user (the account owner). No teams, billing or multi-tenancy in the MVP.

## What this is

This is a private archive of every meeting. Each meeting is captured, transcribed (Hebrew, English, or both mixed), summarized, structured and kept permanently. Any MCP-compatible AI assistant can search and read the archive.

The core principle is that **every conversation becomes permanent, searchable, structured personal knowledge that the user owns, stored in open formats (Markdown + JSON) and not tied to any single AI, transcription or assistant vendor.**

## Documentation map

| File | Contents |
|---|---|
| [PROJECT.md](PROJECT.md) | This file: scope, decisions, open questions |
| [ARCHITECTURE.md](ARCHITECTURE.md) | System design, Cloudflare validation, processing pipeline, provider abstractions |
| [DATABASE.md](DATABASE.md) | D1 schema, migrations, indexes, search strategy, R2 layout |
| [API.md](API.md) | REST API contract (`/api/v1`) |
| [SECURITY.md](SECURITY.md) | Auth, secrets, encryption, prompt-injection handling, privacy, backup |
| [DEVELOPMENT.md](DEVELOPMENT.md) | Local setup, required credentials, testing, deployment |
| [ROADMAP.md](ROADMAP.md) | Milestones, acceptance criteria, risk register |

## MVP scope (Phase 1)

In scope: Google Calendar (read-only), **browser microphone recording (compressed) with a live draft transcript**, manual audio upload, multi-provider transcription (Hebrew/English), AI summaries with decisions and action items, permanent R2 archive with D1 metadata, search and filters, Markdown export, basic dashboard.

The MVP also includes a read-only MCP server (Week 4, Definition of Done #11). The roadmap allows it to slip behind a reliable archive and transcription workflow.

Out of scope for the MVP: desktop/system-audio capture, Zoom/Meet/Teams bots, write-capable MCP tools, usage dashboard UI, and multi-user support. The schema leaves room for multi-user support (see DATABASE.md).

## Decisions taken in this plan

These are proposals. Each one can be changed before implementation starts.

| # | Decision | Why |
|---|---|---|
| D1 | One Cloudflare Worker serves the React app (Workers Static Assets) and the API | Single deploy, no CORS, one auth boundary |
| D2 | **Cloudflare Workflows** orchestrates transcription and summarization, not Queues | Durable steps with retries, `waitForEvent` for provider webhooks, survives long jobs. Queues stays available if fan-out is needed later |
| D3 | Hono for routing, Zod for validation, plain D1 prepared statements (no ORM) | Small, Workers-native; avoids an abstraction layer the spec warns against |
| D4 | Audio is uploaded via **R2 multipart through the Worker binding** (≤ 50 MB parts) | Bypasses the Worker request-body limit without issuing R2 S3 API keys |
| D5 | Providers fetch audio through a **short-lived HMAC-signed Worker URL** | No public bucket, no long-lived presigned URLs |
| D6 | Every transcription run is stored immutably: raw provider JSON + normalized JSON + rendered Markdown, keyed by **run ID** | Satisfies "never overwrite provider outputs", and the same provider can run twice |
| D7 | The canonical `transcript.md` is derived from the selected run plus user corrections. Every edit keeps the previous version under `history/` | "Do not silently discard user data" |
| D8 | The LLM returns **structured JSON** (schema-validated), and the app renders `summary.md` from it | Lets D1 index decisions and action items, and prevents the model from injecting arbitrary Markdown or HTML |
| D9 | Default summarization model: Claude Opus 5.6 (`claude-opus-5-6`) behind an `LLMProvider` interface | Strongest Hebrew/English reasoning. Model and provider are config, not code |
| D10 | Search: SQLite FTS5 over transcript segments, using the **trigram tokenizer** if D1 supports it | Hebrew attaches prefixes to words (ה/ו/ב/ל/מ/ש/כ), which defeats word-token matching. See DATABASE.md |
| D11 | App login: Google Sign-In restricted to one allowlisted email, D1-backed sessions. Cloudflare Access in front is optional extra protection | Reuses the Google OAuth needed for Calendar |
| D12 | `user_id` column on top-level tables from day one (one row in `users`) | Cheap now, painful to retrofit |
| D13 | Browser recording is in the MVP (owner's request, 2026-12-23). Format: **Opus, mono, 24 kbps target** in WebM, about 10 MB per hour | Small files at speech quality, and a 2-hour meeting stays under OpenAI's 25 MB limit. Working prototype: [prototype/notepad.html](prototype/notepad.html) |
| D14 | Live transcription is in the MVP (owner's request, 2026-12-23) as a **draft**, with timestamps and speaker names. The saved recording is still transcribed by a full provider, and that result is canonical | Live recognition misses words and handles one language at a time. The provider run gives better text and automatic speaker separation |
| D15 | The product is a **notepad first** (owner's request, 2026-12-23), in the spirit of Granola: the user's rough notes are the centre, and AI completes them from the transcript. The user's lines are never rewritten, AI lines look different, and every AI line links to its transcript source | This is what sets Granola apart from a summarizer. The rules come from the review of open-source projects in [RESEARCH.md](RESEARCH.md) |

## Open questions for the owner

1. **Repository location.** This plan currently sits in the public portfolio repo (`dekel-h/dekel`), which Vercel deploys as a static site, so committed files would be publicly served. The recommendation is a dedicated **private** repository.
2. **Primary transcription provider for day-to-day use**, before the benchmark exists. Recommended: ElevenLabs Scribe (managed, Hebrew, diarization), with ivrit.ai on RunPod as the expected accuracy winner for Hebrew.
3. **Summary language.** Should a summary follow the meeting's primary language, or always be English or always Hebrew? Proposed default: the meeting's primary language, configurable per meeting.
4. **Audio retention default.** Proposed: keep for 30 days after a transcript is selected, then delete. Configurable, including "keep forever".
5. **Timezone** for meeting IDs and "today" on the dashboard. Proposed: `Asia/Jerusalem`, configurable.
6. **Google account type.** If it is a Google Workspace account, the OAuth app can be "Internal", which avoids the 7-day refresh-token expiry of unverified "Testing" apps. See SECURITY.md.
7. **Third-party data handling.** Audio and transcripts would go to the chosen providers (OpenAI, ElevenLabs, Deepgram, RunPod, Anthropic). Is that acceptable, or should self-hosted ivrit.ai be the only transcription path for sensitive meetings?
