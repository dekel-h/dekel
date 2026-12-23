# Research: similar projects

Reviewed 2026-12-23. The code of Meetily and Minutes was read directly. The other rows are based on web search results only. No code was copied.

| Project | License | What it is | Basis |
|---|---|---|---|
| [Meetily](https://github.com/Zackriya-Solutions/meetily) | MIT | Desktop app (Tauri, Rust, Next.js) with on-device Whisper/Parakeet | Code |
| [Minutes](https://github.com/silverstein/minutes) | MIT | Local-first, Markdown files, MCP server, CLI and desktop | Code |
| [Anarlog](https://github.com/fastrepl/anarlog) (formerly Hyprnote) | MIT community edition, per its README | Notepad that builds summaries from the user's notes. The closest to Granola | Search only |
| [Scriberr](https://github.com/rishikanthc/Scriberr) | Not checked | Self-hosted web transcription with pyannote speaker separation | Search only |
| [Vexa](https://github.com/Vexa-ai/vexa) | Apache 2.0 | Bot that joins Meet, Teams and Zoom | Search only |
| Granola | Commercial | The reference: user's text in black, AI additions in grey, templates, source links | [Granola docs](https://docs.granola.ai/help-center/taking-notes/ai-enhanced-notes) and reviews, through search |

## What we took

| Lesson | Source | Where it is used |
|---|---|---|
| User notes are the signal for what matters; note lines carry a timestamp | Minutes, Granola | Completion prompt, note timestamps |
| AI may not edit the user's notes, and its claims need citations | Minutes (Live Meeting Doc) | Notes referenced by number, source on every AI line |
| Templates are data: sections, each with an instruction | Meetily | Template list and user templates |
| Transcript text is never an instruction | Both | Completion and question prompts |
| Empty sections are left out; a negative decision is real information | Minutes | Prompt rules |
| The transcript, not the notes, decides the language | Minutes | Output language |
| Long transcripts are split and combined | Both | Condensing step that keeps line numbers |
| Regenerating must not destroy the previous result | Meetily (backup columns), Minutes | Previous versions |
| When it is unclear who spoke, say so instead of guessing | Minutes (`UNKNOWN`) | To apply in Milestone 2, with automatic speakers |

## What we do differently

- Both apps we read are installed on the computer, so they can capture the call's audio as well. A web page records only the microphone. Capturing both sides is the main gap from Granola, and it needs desktop capture (Phase 2+).
- Neither project was checked for Hebrew quality. Hebrew stays our own benchmark (Milestone 4).
