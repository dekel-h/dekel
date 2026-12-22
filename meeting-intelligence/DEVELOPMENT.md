# Development

**Status:** Planning. The commands below describe the intended setup. They become real in Milestone 1.

## 1. Toolchain

- Node.js 22 LTS, npm
- Wrangler 4.x (`npx wrangler`)
- Vite + `@cloudflare/vite-plugin` (runs the Worker and SPA together in local dev)
- Vitest + `@cloudflare/vitest-pool-workers` (tests run inside the Workers runtime with local D1/R2)
- TypeScript strict mode; ESLint + Prettier

## 2. Local setup (planned)

```bash
npm install
cp .dev.vars.example .dev.vars          # fill in local secrets; never commit .dev.vars
npx wrangler d1 migrations apply DB --local
npm run dev                             # Vite + Worker on http://localhost:5173
npm test
```

Local dev uses Miniflare's local D1/R2. The transcription providers have a **fixture mode** that replays recorded provider responses from `test/fixtures/`. Fixture mode is only for tests and local UI work. The UI labels it, and it is never presented as a working integration (Definition of Done #12).

## 3. Credentials needed from the owner

| Credential | Needed for | When |
|---|---|---|
| Cloudflare account on **Workers Paid** ($5/mo) + `wrangler login` (or an API token with Workers/D1/R2 edit) | Deploy, D1, R2, Workflows | Milestone 1 |
| Google Cloud project → OAuth 2.0 **Web** client (ID + secret), consent screen, authorized redirect URI `https://<host>/auth/google/callback` | Sign-in + Calendar | Milestone 1 (sign-in), Milestone 3 (Calendar) |
| Owner email (`OWNER_EMAIL` var) | Allowlist | Milestone 1 |
| ElevenLabs API key | Transcription | Milestone 2 |
| OpenAI API key | Transcription | Milestone 2 |
| RunPod API key + serverless endpoint (ivrit.ai worker image) + Hugging Face token on the worker for pyannote | Transcription / WhisperX | Milestone 2 |
| Anthropic API key (org with 30-day retention for Opus 5.6, or use Opus 5.5) | Summaries | Milestone 3 |
| Deepgram API key | Transcription (benchmark) | Milestone 4 |
| Read-only R2 API token | Off-site backup (`rclone`) | Milestone 4 |

The generated secrets `TOKEN_ENCRYPTION_KEY`, `MEDIA_SIGNING_KEY` and `WEBHOOK_SECRET` are created with `openssl rand -base64 32` and set with `wrangler secret put`.

## 4. Testing strategy

Critical workflows get automated tests from the start:

- **Unit:** ID generation, AES-GCM round-trip, HMAC media tokens (expiry, tampering), Markdown rendering of summaries and transcripts, Hebrew normalization (niqqud stripping), WER computation, provider `normalize()` for each recorded fixture.
- **Integration (Workers pool):** auth guard on every route (table-driven: every `/api/v1` route returns 401 without a session), meeting CRUD with R2 writes, multipart upload → complete, the transcription workflow with a fake provider (including webhook and timeout paths), "never overwrite" (a second run leaves the first run's R2 objects byte-identical), transcript correction writes history, export contents, duplicate calendar event rejection.
- **Contract tests against real providers:** an opt-in script (`npm run test:providers`) with real keys and a short public-domain or self-recorded Hebrew/English clip. An integration counts as working only after this passes, and the result is recorded in ROADMAP.md.
- **CI:** GitHub Actions runs typecheck + lint + unit/integration tests on every push. No secrets in CI.

## 5. Deployment

```bash
npx wrangler d1 create meeting-intelligence
npx wrangler r2 bucket create meeting-intelligence
npx wrangler d1 migrations apply DB --remote
npx wrangler secret put GOOGLE_CLIENT_SECRET   # …and the rest of SECURITY.md §3
npm run build && npx wrangler deploy
```

There will be two environments, `staging` and `production`, each with its own D1 database and R2 bucket (`wrangler.jsonc` `env` blocks). Migrations are applied to staging first. A custom domain is optional; `*.workers.dev` works, but cookies and OAuth redirect URIs must match the host used.

## 6. Verified platform facts (2026-12-22)

These were checked through web search of the official documentation. This environment could not open developers.cloudflare.com directly. Re-check the starred items on the live pages before relying on them.

| Fact | Value |
|---|---|
| D1 FTS5 | Supported (incl. `fts5vocab`). Trigram recommended in D1's index guide |
| D1 SQLite version ★ | Not documented; check with `SELECT sqlite_version()` |
| D1 export + virtual tables | Default export skips them; `--compatibility sqlite3_cli_only` (2026-11) includes them, but the dump can't be re-imported into D1 |
| D1 Time Travel | 30 days (Paid), 7 days (Free) |
| D1 limits (Paid) | 10 GB/db, 2 MB/row, 100 KB/statement, 100 bound params, 30 s/query |
| Worker request body | Set by the zone plan: 100 MB (Free/Pro), 200 MB (Business). workers.dev ★ |
| Worker CPU (Paid) | 30 s default, up to 5 min |
| Workflows | GA; `waitForEvent` timeout 1 s–365 d; 10,000 steps/instance default (Paid) |
| R2 | Multipart via binding; presigned URLs need the S3 API + aws4fetch; $0.015/GB-mo, 10 GB free |
| OpenAI STT | 25 MB file limit; `gpt-transcribe` ~$0.0045/min, no diarization; `whisper-1` and `gpt-4o-*-transcribe` shut down 2027-02-26; Hebrew on `gpt-transcribe` ★ |
| Deepgram | Hebrew on Nova-3 (since 2026-03); URL input; callbacks; ~$0.0048–0.0058/min |
| ElevenLabs Scribe | Hebrew ("Good" tier), diarization up to 32 speakers, `cloud_storage_url` < 2 GB, webhooks, 15 h max; price ★ ($0.20/h on the API pricing page vs $0.40/h elsewhere) |
| ivrit.ai | `whisper-large-v3(-turbo)` + `-ct2` variants on Hugging Face (Apache-2.0); official RunPod serverless worker with diarization; force `language=he` |
| Workers AI Whisper | `@cf/openai/whisper-large-v3-turbo`, ~$0.0005/min; max input size ★ (docs chunk ~1 MB) |
| Google Calendar | Narrowest scope `calendar.events.owned.readonly`; incremental sync via `syncToken`, full resync on 410 |
| Remote MCP on Workers | `createMcpHandler` (agents SDK) + `workers-oauth-provider`; `McpAgent` is marked deprecated |
| Claude (summaries) | `claude-opus-5-6`: $4 / $20 per M tokens, 1M context, structured outputs via `messages.parse()` |
