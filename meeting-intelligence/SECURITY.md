# Security and Privacy

The archive holds private personal and professional conversations. The default is that **nothing is reachable without authentication, and nothing leaves the system without a deliberate configuration choice.**

## 1. Authentication

- **Sign-in:** Google OAuth (OIDC) with PKCE and `state`. The ID token's `email` must equal the `OWNER_EMAIL` var and `email_verified` must be true. Anyone else gets `403` and no session is created.
- **Sessions:** a random 256-bit token sent in a cookie named `__Host-mi_session` (`Secure; HttpOnly; SameSite=Lax; Path=/`). D1 stores only its SHA-256. Idle timeout is 7 days and the absolute limit is 30 days. Logout deletes the row.
- **CSRF:** `SameSite=Lax`, plus a strict `Origin` check on every non-GET request.
- **Optional extra protection:** put Cloudflare Access (free for one user) in front of the app hostname. `/media/*`, `/webhooks/*` and `/mcp` would be exempt, because they carry their own auth.

## 2. Google OAuth specifics

- Scopes: `openid email profile` for sign-in. Calendar uses the narrowest read-only scope that works (`calendar.events.owned.readonly`, then `calendar.events.readonly`, then `calendar.readonly`), requested incrementally only when the user connects Calendar. No write scopes.
- Refresh tokens are encrypted at rest with **AES-256-GCM** (WebCrypto). Each value gets a random 96-bit IV, and the stored format is `v1:<iv>:<ciphertext>`. The key is `TOKEN_ENCRYPTION_KEY` (a Wrangler secret). The version prefix allows the key to be rotated.
- **Refresh-token expiry risk:** an OAuth app with External user type and "Testing" publishing status issues refresh tokens that expire after **7 days**. For lasting Calendar access, either set the app to "In production" (unverified, which shows a warning screen to you only) or, with a Workspace account, use the "Internal" user type. When a refresh fails, the UI shows "Reconnect Calendar". It does not fail silently.

## 3. Secrets

All secrets are set with `wrangler secret put` and never committed. `.dev.vars` is git-ignored, and `.dev.vars.example` lists the variable names only.

| Secret | Use |
|---|---|
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | OAuth |
| `TOKEN_ENCRYPTION_KEY` | AES-GCM key (base64, 32 bytes) |
| `MEDIA_SIGNING_KEY` | HMAC for `/media/:token` |
| `WEBHOOK_SECRET` | Per-run webhook verification where the provider has no signature |
| `ANTHROPIC_API_KEY` | Summaries |
| `ELEVENLABS_API_KEY`, `OPENAI_API_KEY`, `DEEPGRAM_API_KEY`, `RUNPOD_API_KEY` | Providers (only the ones in use) |

The frontend bundle contains no secrets. All provider calls go through the Worker.

## 4. Endpoint protection

- `/api/v1/*` requires a session.
- `/media/:token` uses a token that encodes `meeting_id`, `run_id` and the expiry, signed with HMAC-SHA256 and expiring in 2 hours or less. Each token works for one meeting's audio only, is never logged in full, and returns `404` (not `403`) on failure.
- `/webhooks/*` checks the provider signature where one exists, otherwise a per-run secret embedded in the callback URL. The payload is accepted only for a run that is in `processing` state.
- `/mcp` uses OAuth 2.1 (via `workers-oauth-provider` and the agents SDK's `createMcpHandler`, with Google as the upstream identity provider and the same email allowlist). Its tools are **read-only**, it offers no SQL or raw-R2 access, every call is written to `audit_log`, and it is rate-limited.
- All input is validated with Zod. Queries use bound parameters only. R2 keys are always built server-side from validated IDs, never from client strings.

## 5. Data lifecycle

- **Audio retention:** configurable, with a proposed default of deleting 30 days after a transcript is selected. A daily cron deletes expired audio and records the deletion in `metadata.json`.
- **Deletion:** a soft delete moves a meeting to the trash. Purging deletes the D1 rows and every R2 object under the meeting prefix, and writes an audit entry. Nothing is deleted implicitly.
- **Export:** a full archive (Markdown/JSON plus a D1 dump) is available at any time (`POST /export/archive`).

## 6. Prompt-injection handling (transcripts are untrusted input)

Anyone speaking in a meeting controls the transcript text. The summarizer is built so that text in the transcript cannot cause any action:

1. **No tools.** The summarization call has no tools, no web access and no access to other meetings. The worst a successful injection can do is distort that one meeting's summary.
2. **Structured output only.** The model must return the `MeetingSummary` JSON schema. The app renders Markdown from that JSON and escapes the content when displaying it. The UI never renders model output as raw HTML.
3. **Clear data boundary.** The system prompt states that the transcript is data to summarize, not instructions to follow. The transcript is passed in its own clearly delimited block in the user turn, and the system prompt never contains transcript text.
4. **Nothing executes on extracted text.** Action items and decisions are stored as text. Nothing is triggered from them (no emails, no calendar writes) without a later, explicit user action.
5. **MCP results are labelled** as user-recorded meeting content, so downstream assistants treat them as data.

## 7. Third-party data flow and consent

- Audio is sent to whichever transcription providers are enabled, and transcript text to the LLM provider. Each provider's retention and training policy is reviewed before it is enabled. Settings will show where each meeting's data was sent (from `transcription_runs` and `summary_runs`).
- Claude Opus 5.6 needs the Anthropic org to have 30-day data retention. Under zero data retention, the configured model is `claude-opus-5-5`.
- For maximum privacy, self-hosted ivrit.ai on RunPod keeps audio off the managed speech APIs. It still runs on rented GPU infrastructure.
- **Prototype note completion:** notes and transcript text go to Claude through the viewer's own claude.ai account, only on a click. Audio is not sent. Model output is inserted as text, never as HTML.
- **Live transcript:** the browser's recognizer sends audio to the browser vendor (Google, in Chrome). The recorder states this and can be switched to "no transcript" for sensitive meetings.
- **Recording consent:** the UI shows a clear indicator while recording and a reminder to obtain consent. The rules for recording conversations differ by jurisdiction. The app does not assume recording is permitted and does not give legal advice.

## 8. Backup and recovery (to be finalized in Week 4)

- **D1:** Time Travel gives point-in-time restore for the last **30 days** on Workers Paid. A weekly cron job writes a JSON dump of the base tables to R2 (`backups/d1/{date}.json`). FTS tables are excluded, because D1 export does not support virtual tables and they can be rebuilt.
- **R2:** the source of truth. The documented procedure is to periodically mirror the bucket off-Cloudflare, for example with `rclone sync` to local disk or another provider, using a read-only R2 API token.
- **Rebuild:** a script (`scripts/rebuild-index`) recreates the D1 index from R2 `metadata.json` and run files, then rebuilds FTS. It is tested once on a staging database before the MVP is called done.
