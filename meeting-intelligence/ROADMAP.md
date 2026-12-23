# Roadmap

The spec's 4-week schedule is a planning target. If complexity grows, **a reliable archive and transcription workflow takes priority over MCP.** Each milestone ends with a deployed, working slice, not partially finished layers.

## Milestone 0: Decisions (before any code)

- [ ] Repository location agreed (recommended: a new private repo)
- [ ] Open questions in PROJECT.md answered (primary provider, summary language, retention, timezone, account type, third-party data)
- [ ] Cloudflare Workers Paid account and Google Cloud project available

## Milestone 1: Foundation (Week 1)

Scaffold the Worker + Vite + React + Tailwind + shadcn/ui and set up the `wrangler.jsonc` bindings. Write and apply migration `0001_init.sql`. Build Google Sign-In with the email allowlist and D1 sessions. Build meetings CRUD, writing `metadata.json` to R2. Build the dashboard and meeting list skeleton. Set up CI with the auth-guard and CRUD tests. Deploy to staging.

**Done when:** you can sign in on the deployed staging URL, create, edit and delete a meeting, and see its `metadata.json` in R2. Every API route rejects requests that have no session.

## Milestone 2: Upload + transcription (Week 2)

Build in-browser recording with the live draft transcript and speaker tagging (start from `prototype/notepad.html`; evaluate provider streaming for Hebrew), multipart audio upload and the playback endpoint. Add the provider interface, the signed media URLs and the `ProcessMeeting` workflow (submit → await → store → select). Build adapters in order: ElevenLabs Scribe, OpenAI `gpt-transcribe`, then ivrit.ai on RunPod, including the WhisperX-style diarization configuration. Add immutable run storage, the canonical transcript, the transcript view (RTL-aware, speakers, timestamps), corrections with history, speaker → participant mapping, and cost recording.

**Done when:** a real Hebrew/English recording uploaded on staging comes back with a saved transcript from at least two real providers, and both raw outputs are preserved. Contract tests pass for each provider that is marked as working.

## Milestone 3: Intelligence (Week 3)

Build the notepad and note completion (rules in ARCHITECTURE.md, "Notepad and note completion"), on top of the Anthropic summarizer (structured output → `summary.md`, decisions, action items), with templates and edit history. Add questions about one meeting, with citations. Add FTS search after the trigram and D1 check, with the `LIKE` fallback. Build the search UI and filters, Markdown and zip export, the full archive export, Google Calendar connect, sync and cron, event ↔ meeting linking, and the dashboard (today / upcoming / recent / missing transcripts). Add the spending limit and usage totals.

**Done when:** the whole flow works end to end. Upload → transcript → summary → searchable → exportable, linked to a real calendar event.

## Milestone 4: Benchmark, MCP, hardening (Week 4)

Build the benchmark: reference transcripts, WER/CER (overall, Hebrew, English), the comparison screen (audio, side-by-side runs, diff, metrics, cost, time) and canonical selection. Add the Deepgram adapter. Build the MCP server (read-only tools, OAuth, audit log), connected and tested from Claude. Do a security pass over SECURITY.md, then error-handling polish, the backup cron plus the documented R2 mirror procedure, and a tested index rebuild. Write the deployment docs.

**Done when:** every item in the spec's Definition of Done passes on production. The 20–30 recording benchmark dataset can be run, but collecting the recordings is the owner's task and continues after the MVP.

## Phase 2+ (not scheduled)

Automatic event association, better speaker identification, AI search across meetings, write-capable MCP tools with explicit permission, desktop capture, meeting-platform integrations.

## Integration status

Nothing is marked working until its contract test has passed against the real service.

| Integration | Status |
|---|---|
| Google Sign-In | not started |
| Google Calendar | not started |
| ElevenLabs Scribe | not started |
| OpenAI `gpt-transcribe` | not started |
| ivrit.ai (RunPod) / WhisperX config | not started |
| Deepgram Nova-3 | not started |
| Anthropic summaries | not started |
| MCP (Claude) | not started |

## Risk register

| # | Risk | Impact | Mitigation |
|---|---|---|---|
| R1 | Hebrew word prefixes break FTS word matching | Search misses | Trigram tokenizer + normalization; `LIKE` fallback |
| R2 | D1 export can't round-trip FTS tables | Backup gaps | Back up base tables; rebuild FTS; R2 is the source of truth |
| R3 | Audio > Worker body limit | Upload fails | R2 multipart, ≤ 50 MB parts |
| R4 | OpenAI 25 MB limit; current OpenAI STT models retire 2027-02-26 | Provider unusable for long meetings | Use `gpt-transcribe`; compress or skip; don't make OpenAI the primary provider |
| R5 | Diarization quality is weak on Hebrew | Wrong speakers | Benchmark DER; manual speaker mapping UI; pyannote on RunPod |
| R6 | Code-switching (Hebrew + English terms) | Garbled terms | Benchmark `he` vs `auto`; vocabulary hints where supported |
| R7 | Google "Testing" apps' refresh tokens expire after 7 days | Calendar sync stops weekly | Publish the app to production or use the Internal type; "Reconnect" UI |
| R8 | Prompt injection via transcript content | Distorted summaries | No tools, schema-only output, escaped rendering (SECURITY.md §6) |
| R9 | Cost growth from benchmarks (N providers × every meeting) | Bills | Per-run estimate, monthly spend limit, idempotency keys, benchmark is opt-in per meeting |
| R10 | Sensitive audio sent to third parties | Privacy | Per-provider enablement, data-flow visibility, self-hosted ivrit.ai option |
| R11 | RunPod cold starts / image maintenance | Slow or failed runs | Own image built from the official repo; long workflow timeouts; fall back to a managed provider |
| R12 | Project lives in a public, auto-deployed portfolio repo | Plan and code publicly served | Move to a private repo (Milestone 0) |
| R13 | Platform facts verified only via search snippets | Wrong assumptions | Re-verify the ★ items in DEVELOPMENT.md §6 at implementation time |
