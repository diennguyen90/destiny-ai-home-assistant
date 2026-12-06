# Destiny

Destiny is a family voice assistant: say the wake word, ask a question, and hear a spoken answer. It is a personal project, built to run at home on a Windows PC with a Home Assistant Voice PE as the microphone and speaker.

## How it works

```mermaid
flowchart LR
    A[Voice PE<br/>wake word] --> B[Home Assistant Assist]
    B --> C[Whisper<br/>local speech-to-text]
    C --> D[Destiny conversation component<br/>streaming client]
    D --> E[Destiny brain<br/>FastAPI]
    E --> F[Claude<br/>Haiku / Sonnet + web search]
    F -->|streamed text| E
    E -->|streamed text| G[ElevenLabs TTS<br/>Piper local fallback]
    G --> H[Speaker]
```

Home Assistant handles the wake word, audio and speech-to-text. A custom Home Assistant conversation component (`ha/custom_components/destiny`) forwards the transcribed text to the brain over a streaming client. The brain (`brain/destiny_brain`) is a FastAPI service that picks a model, calls Claude and streams the answer back, so text-to-speech can start on the first sentence. Audio stays on the home PC; only transcribed text goes to Claude. Everything runs in Docker Compose (Home Assistant, Whisper, Piper, brain).

## Highlights

- **Rules-first model routing**: tier 0 is Home Assistant's built-in commands (free), tier 1 is Haiku for everyday questions, tier 2 is Sonnet for tutoring and longer explanations. Plain rules decide, with no extra router call adding delay.
- **Streamed answers with instant fillers**: on longer questions she says a short "thinking" line at once, then streams Claude's answer into text-to-speech. On Sonnet, the first word arrives about 0.6 to 1.5 s after the question reaches the brain.
- **Live web search**: Anthropic's server-side search, routed to Sonnet by rules for news, scores, prices and similar questions. The brain sends silent keep-alive pings during searches so Home Assistant does not time out.
- **Cost control**: daily soft and hard spend caps, per-request cost and latency logging, and a PIN-protected parent page showing usage.
- **Reminders and calendar**: one-time reminders pushed to a phone by a background scheduler (stored in the brain's own database, survive restarts), and reading or adding events on any Home Assistant calendar.
- **Conversation memory** within a conversation, with history reset after a set number of turns.
- **Child-friendly tutoring prompt**: for homework she gives hints rather than answers.
- **Tests**: about 250 pytest test functions across 20 files covering the brain, the Home Assistant client and the smoke test.
- **Spec-and-plan-first development**: each feature has a design spec and an implementation plan under `docs/superpowers`.

## Status and roadmap

Phase 1 (voice prototype) and Phase 2 (own brain with routing, spend caps, streaming and web search) are done and running at home. Reminders and calendar support is built; linking Google Calendar is the remaining setup step. Next: speaker awareness and per-person reminders, a custom "Destiny" wake word, then profiles and learning mode with per-child progress, parent controls, music, smart-home control and more rooms. See the [project log](docs/project-log.md).

## Tech

Python, FastAPI, Docker Compose, Home Assistant (Assist, custom component), Whisper (faster-whisper via Wyoming), Piper, ElevenLabs, Anthropic Claude API (Haiku, Sonnet, web search).

## Quick start

Requires Docker Desktop (see the setup guide).

```
copy .env.example .env
docker compose up -d
docker compose ps
```

Then open http://localhost:8123 and follow the setup guide to finish configuration (Home Assistant account, Whisper/Piper/Anthropic integrations, the "Destiny" pipeline).

## Docs

- [Project log](docs/project-log.md): status, decisions and what's next
- [Windows setup guide](docs/setup-windows.md)
- [Voice PE setup](docs/voice-pe-setup.md)
- [Google Calendar setup](docs/google-calendar-setup.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Phase 1 design spec](docs/superpowers/specs/2026-11-07-phase1-voice-prototype-design.md)
- [Phase 2 design spec](docs/superpowers/specs/2026-11-17-phase2-destiny-brain-design.md)
- [Streaming answers design](docs/superpowers/specs/2026-11-17-streaming-answers-design.md)
- [Web search design](docs/superpowers/specs/2026-11-26-web-search-design.md)
- [Calendar and reminders design](docs/superpowers/specs/2026-11-26-calendar-reminders-design.md)
- [Phase 2 milestone 1 plan](docs/superpowers/plans/2026-11-17-phase2-m1-brain-parity.md)

Secrets (`.env`, `data/`, Home Assistant's config) are git-ignored. Your Anthropic API key is entered only in Home Assistant's web UI.
