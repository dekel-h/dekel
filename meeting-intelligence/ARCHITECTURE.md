# Architecture

## 1. Overview

```
Browser (React SPA)
   │  same-origin, session cookie
   ▼
Cloudflare Worker  ──────────────────────────────────────────────┐
   ├─ Static assets (Vite build of the SPA)                      │
   ├─ /api/v1/*      REST API (Hono + Zod)                       │
   ├─ /auth/*        Google OAuth (sign-in + Calendar consent)   │
   ├─ /media/*       HMAC-signed, short-lived audio URLs for     │
   │                 transcription providers                     │
   ├─ /webhooks/*    Provider completion callbacks               │
   └─ /mcp           (Phase 2 / Week 4) MCP server, read-only    │
   │                                                             │
   ├── D1  ── metadata, index, FTS, runs, usage, audit log       │
   ├── R2  ── Markdown/JSON documents (source of truth), audio   │
   └── Workflows ── ProcessMeeting pipeline (durable steps)      │
                                                                 │
External: Google Calendar API, transcription providers           │
(ElevenLabs, OpenAI, Deepgram, ivrit.ai on RunPod, optionally    │
Workers AI), LLM provider (Anthropic)  ◄─────────────────────────┘
```

A single Worker hosts the UI and the API, so there is one deploy, one auth boundary and no CORS. The MCP endpoint can split into its own Worker later if its OAuth surface warrants it. Both would share the same service layer and bindings.

## 2. Cloudflare compatibility check

| Requirement | Cloudflare fit | Notes / constraint |
|---|---|---|
| Backend API | Workers (TypeScript) | Hono router; `nodejs_compat` flag for SDKs that need it |
| Frontend hosting | Workers Static Assets + `@cloudflare/vite-plugin` | SPA fallback routing; API routes take precedence |
| Metadata DB | D1 (SQLite) | 10 GB/db cap on Paid, far beyond a single user's metadata |
| Full-text search | D1 FTS5 (`trigram` tokenizer recommended in D1's own indexing guide) | Normal `wrangler d1 export` excludes virtual tables. A newer `--compatibility sqlite3_cli_only` dump includes them but cannot be re-imported into D1. See DATABASE.md §5 and SECURITY.md §8 |
| Documents/audio | R2 | Multipart upload via the binding (parts ≥ 5 MiB except the last) |
| Large uploads | Request body cap (100 MB on Free/Pro zones and workers.dev) | Solved by multipart: browser sends ≤ 50 MB parts |
| Long jobs | Workers CPU limit (30 s default, up to 5 min on Paid) | Pipeline runs in **Workflows** (GA). Waiting on providers uses `step.waitForEvent` (timeout up to 365 days; throws on timeout) or `step.sleep`, which costs no CPU. Individual steps are kept well under 30 min, per Cloudflare's guidance |
| Transcription compute | Not in Workers (no GPU, no ffmpeg) | External APIs or a GPU endpoint (RunPod serverless for ivrit.ai/WhisperX). Workers AI Whisper is an optional in-platform baseline |
| Secrets | `wrangler secret` | Never in `wrangler.jsonc` or frontend bundle |
| Cron | Cron Triggers | Calendar sync every 15 min, audio-retention sweeper daily |
| MCP | `agents` SDK `createMcpHandler` (stateless, Streamable HTTP) + `@cloudflare/workers-oauth-provider` | `McpAgent` is now marked deprecated in Cloudflare's docs, so it is not used. OAuth 2.1 so claude.ai custom connectors work. Reference: `cloudflare/ai` → `demos/remote-mcp-google-oauth` |

These limits were checked against Cloudflare and provider documentation on 2026-12-22, through search results rather than direct page reads, because this environment blocks developers.cloudflare.com. DEVELOPMENT.md §6 lists each value with its source. They are re-checked against the live pages during implementation.

## 3. Processing pipeline (`ProcessMeeting` Workflow)

Triggered by `POST /meetings/:id/transcribe` (and automatically after upload completes, if enabled).

```
step 1  validate      meeting exists, audio in R2, spend limit not exceeded,
                      no identical run already in progress (idempotency key =
                      meeting + audio hash + provider + model + options)
step 2  submit        for each requested provider: create transcription_runs row
                      (status=queued), call provider.submit() with a signed audio URL
step 3  await         provider webhook → Worker → workflow.sendEvent(), or
                      provider.poll() on a step.sleep backoff for providers without
                      webhooks; per-run timeout (e.g. 2 h) → status=failed
step 4  store         raw JSON → R2 (immutable), normalize → transcript JSON + MD
                      → R2, segments → D1 (FTS), cost + timing → run row + usage_events
step 5  select        if no canonical transcript yet: auto-select the preferred
                      provider's run (configurable) → write transcript.md
step 6  summarize     LLMProvider.summarize(canonical transcript) → validate JSON
                      → summary.md + decisions + action_items → D1/R2
step 7  finalize      metadata.json rewritten, meeting.status=ready
```

Each step is retried independently with backoff. A failure marks the run or meeting `failed` with an error message the UI can show. Re-running never deletes earlier runs.

Meeting status: `scheduled → awaiting_audio → uploaded → transcribing → transcribed → summarizing → ready`, with `failed` reachable from any processing state. Run status: `queued → processing → completed | failed | cancelled`.

## 4. Transcription provider abstraction

```ts
interface TranscriptionProvider {
  id: 'openai' | 'elevenlabs' | 'deepgram' | 'ivrit-runpod' | 'workers-ai';
  capabilities: { diarization: boolean; wordTimestamps: boolean; webhook: boolean;
                  maxFileBytes?: number; languages: string[] };
  estimateCost(audioSeconds: number, opts: TranscribeOptions): number; // USD
  submit(input: { audioUrl: string; audioBytes: number; mime: string },
         opts: TranscribeOptions): Promise<{ externalJobId?: string; immediate?: RawResult }>;
  poll?(externalJobId: string): Promise<RawResult | 'pending'>;
  parseWebhook?(req: Request): Promise<{ externalJobId: string; result: RawResult }>;
  normalize(raw: RawResult): NormalizedTranscript;
}

interface TranscribeOptions {
  language?: 'he' | 'en' | 'auto';   // default 'auto' — see code-switching note
  diarize: boolean;
  speakersExpected?: number;
  vocabulary?: string[];             // product/technical terms, where supported
  model?: string;                    // provider-specific model id
}

interface NormalizedTranscript {
  language: string;                  // detected primary language
  durationMs: number;
  segments: Array<{ startMs: number; endMs: number; speaker: string | null;
                    text: string; words?: Array<{ startMs: number; endMs: number;
                    text: string; confidence?: number }> }>;
}
```

Planned adapters, in build order:

| Order | Provider | Why this order | Key constraint |
|---|---|---|---|
| 1 | **ElevenLabs Scribe** (v3) | Managed, Hebrew, diarization (up to 32 speakers), accepts `cloud_storage_url`, webhooks, files up to 15 h | Vendor rates Hebrew in its "Good" tier (10–20% WER), so ivrit.ai may beat it. Third-party data handling |
| 2 | **OpenAI** (`gpt-transcribe`) | Simplest API; code-switching support claimed | **25 MB file limit**, so larger files need compressed audio (Opus/M4A) or are skipped. **No diarization.** `whisper-1` and the `gpt-4o-*-transcribe` models (including `-diarize`) shut down on **2027-02-26**, so they are not built on. Hebrew quality on `gpt-transcribe` is unconfirmed, and the benchmark will settle it |
| 3 | **ivrit.ai on RunPod serverless** (`ivrit-ai/whisper-large-v3` / `-turbo`, CTranslate2) | Hebrew-specialised Whisper fine-tunes; expected Hebrew accuracy leader. Official `ivrit-ai/runpod-serverless` worker includes pyannote diarization | GPU endpoint to operate; cold starts. Language must be set to `he` explicitly, because the fine-tune weakens language detection, which matters for code-switching. Prebuilt image is on a personal Docker Hub account, so we build our own image from the repo |
| 3b | **WhisperX pipeline** | Not a separate engine. It is a *configuration* of the RunPod worker (base Whisper or ivrit.ai model + forced alignment + pyannote diarization) | Diarization models need a Hugging Face token on the worker |
| 4 | **Deepgram Nova-3** | Hebrew supported since 2026-03 (mono + multilingual); URL input; callbacks | Third-party data handling |
| opt | **Workers AI Whisper** | No extra vendor; cheap baseline | Input size limits; no diarization |

**Code-switching:** forcing `language=he` can mangle English terms, and `auto` can misdetect short English stretches. Both are benchmark variables. The run row records the options used.

## 5. LLM provider abstraction

```ts
interface LLMProvider {
  id: string;                        // 'anthropic'
  summarize(input: { transcript: NormalizedTranscript; meeting: MeetingContext;
                     outputLanguage: string }): Promise<{
    summary: MeetingSummary;         // schema-validated JSON (below)
    usage: { inputTokens: number; outputTokens: number; costUsd: number;
             model: string };
  }>;
}

type MeetingSummary = {
  overview: string; executiveSummary: string;
  keyDiscussionPoints: string[]; insights: string[];
  decisions: Array<{ description: string; sourceTimestamp?: string; confidence: number }>;
  actionItems: Array<{ description: string; owner?: string; dueDate?: string;
                       sourceTimestamp?: string }>;
  openQuestions: string[]; risks: string[]; nextSteps: string[];
};
```

Anthropic implementation details:
- `@anthropic-ai/sdk`, `client.messages.parse()` with a Zod schema (`output_config.format`). Effort is set explicitly (start at `medium`).
- The response is used only when `stop_reason === "end_turn"`. On `schema_enforcement_failed` the request is retried once. On `refusal` the run is marked failed with the reason, and server-side `fallbacks: "default"` is enabled.
- A 1–2 hour meeting is roughly 15–60k tokens and fits in one request (1M context), so no chunking is needed. Streaming plus `finalMessage()` avoids HTTP timeouts.
- Cost tracking uses `usage` from the response multiplied by a per-model price table kept in config. Opus 5.6 is $4 / $20 per million input/output tokens as of 2026-12, so a 1-hour meeting costs about $0.10–$0.30.
- **Prompt-injection handling** is covered in SECURITY.md §6.
- Data retention: Claude Opus 5.6 requires the Anthropic org to have 30-day data retention. If the org is on zero data retention, use `claude-opus-5-5`.

`summary.md` is rendered from `MeetingSummary` with the template in the spec. Decisions and action items are written to D1 with `origin='ai'`. Items the user edits become `origin='user'`, and re-summarizing never overwrites them.

## 6. Google Calendar sync

- OAuth scope: the narrowest that works, in this order of preference: `calendar.events.owned.readonly` (events on calendars you own, which should include invitations on your primary calendar; to be verified), then `calendar.events.readonly`, then `calendar.readonly`. Plus `openid email profile` for sign-in.
- Incremental sync with `syncToken` per calendar, run by a Cron Trigger every 15 minutes and by `POST /calendar/sync`. A `410 Gone` response triggers a full resync.
- Events are upserted into `calendar_events` keyed by `(calendar_id, google_event_id)`. Recurring instances use the instance ID, so duplicates are impossible.
- A meeting is linked to an event either explicitly (the user picks it at upload time) or by suggestion: the event that overlaps the recording's start time.

## 7. Frontend

React + TypeScript + Vite + Tailwind + shadcn/ui, desktop-first. Routes: Dashboard, Upcoming, Meetings, Meeting detail (two-panel: summary/decisions/actions/notes | transcript with timestamps and in-transcript search), Search, Benchmark, Settings. The UI handles RTL per text block (`dir="auto"`), because Hebrew and English are mixed within the same transcript.

### Browser recording

- `MediaRecorder`, Opus mono at a 24 kbps target. Container: WebM, then Ogg, then MP4 (AAC on browsers without Opus support).
- Echo cancellation and noise suppression are off, because they can remove distant speakers and call audio playing through loudspeakers. Automatic gain is on.
- A chunk is written to IndexedDB every 5 seconds, so a closed tab or crash loses seconds, not the meeting. The finished recording then uploads through the normal multipart flow.
- Limits: it captures the microphone only. On a video call with headphones, the other side is not recorded (that needs Phase 3 desktop capture). Phones may stop recording when the screen locks.

### Live transcript

- The prototype uses the browser's `SpeechRecognition` (`he-IL` or `en-US`, one at a time). It stops periodically, so it is restarted until the recording ends, and a few words can be lost at each restart. In Chrome the audio goes to Google's speech service, so the UI says so and offers "no transcript".
- It cannot tell voices apart. The user taps the current speaker (or Alt+1–9, so digits can still be typed in notes) and can correct any line afterwards. Automatic speaker separation comes from the provider transcript after the meeting.
- Milestone 2 evaluates a provider's streaming API as a replacement. Hebrew support and price for streaming are **not yet verified**.

### Notepad and note completion

Implemented in `prototype/notepad.html`. The production version keeps the same rules.

- The model receives the user's note lines and the transcript lines, both numbered. For a user's line it returns only the number, and the app inserts the original text. A line the model skips is added back at the end, so a note is never lost or reworded.
- Every AI line carries transcript line numbers. The app drops numbers that don't exist and labels a line that has no source.
- Each note line stores the recording time at which it was written, which helps match it to the conversation.
- The output language follows the transcript, not the notes.
- An empty section is left out. A negative decision ("we will not do X") is kept.
- Completing again keeps the previous version. A failed or cancelled run changes nothing.
- An AI line that the user edits becomes the user's line.
- The prototype condenses very long transcripts part by part and keeps line numbers, because its Claude connection accepts 256 KiB per request. The API version doesn't need this (section 5).

## 8. Repository layout (proposed)

```
meeting-intelligence/
  wrangler.jsonc            bindings: DB (D1), BUCKET (R2), PROCESS_MEETING (Workflow), ASSETS
  vite.config.ts            @cloudflare/vite-plugin + React
  migrations/               0001_init.sql, …
  src/worker/
    index.ts                Hono app, cron + workflow exports
    routes/                 meetings, uploads, transcripts, summaries, search, calendar, export, auth, webhooks
    services/               meeting service, storage (R2 keys), search, export
    providers/transcription/  elevenlabs, openai, ivrit-runpod, deepgram, workers-ai
    providers/llm/          anthropic
    workflows/process-meeting.ts
    lib/                    crypto (AES-GCM, HMAC), session, ids, markdown render, validation
  src/client/               React app
  test/                     vitest + @cloudflare/vitest-pool-workers; provider fixtures
  docs → the *.md files in this folder
```
