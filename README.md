<div align="center">
  <img src="./public/icons/logo.svg" alt="NiPlex Play Logo" width="88" height="88" />
  <h1>NiPlex Play</h1>
  <p><strong>AMOLED-first, ad-free YouTube web &amp; PWA client with SponsorBlock, Return YouTube Dislike, and optional BYOK Ishani AI.</strong></p>

  <p>
    <a href="https://github.com/Aj-Niplex/niplex-play/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Source--Available-111111?style=for-the-badge" alt="Source-Available License" /></a>
    <img src="https://img.shields.io/badge/Next.js-14.2-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 14" />
    <img src="https://img.shields.io/badge/Default_Port-2112-000000?style=for-the-badge" alt="Port 2112" />
  </p>

  <p>
    <a href="#quick-start-port-2112"><strong>Self-Host Locally</strong></a> •
    <a href="#what-works-without-any-api-key"><strong>Zero-Key Mode</strong></a> •
    <a href="#ishani-ai-byok"><strong>Ishani AI</strong></a> •
    <a href="./docs/OVERVIEW.md"><strong>Architecture &amp; Docs</strong></a> •
    <a href="./agents.md"><strong>agents.md</strong></a> •
    <a href="#license--self-hosting-terms"><strong>Self-Host T&amp;C</strong></a>
  </p>
</div>

> **AI Coding Agents & Contributors:** Read [`agents.md`](./agents.md) before making changes — it defines the architecture, strict Supabase RLS/security rules, AI/TTS model policies, and build checks.

---

## What Works Without Any API Key?

You do **not** need an AI key, a Supabase project, or an account to use NiPlex Play. We give you the code—bring your own keys only if you want optional AI or personal cloud sync.

| Tier | What You Get | What You Need |
| :--- | :--- | :--- |
| **1. Zero-Key Core (Default)** | Ad-free playback, AMOLED UI (browser & PWA), custom RVX player gestures, SponsorBlock auto-skip, Return YouTube Dislike, Shorts toggle, **Load More** feed, local Guest profile, watch history, playlists, and one-tap **Open in YouTube** handoff | **Nothing** — clone and run on `http://localhost:2112` |
| **2. Optional BYOK Ishani AI** | **Ishani** (built-in video & photo chat assistant, Gemini TTS Listen/Auto-Speak, Mermaid & rich Markdown rendering, configurable Server/Browser chat history), AI Recommended feed, and Decision Model **BS % / Spam / Fraud** tags (watched videos are never hidden) | Your own **Google AI Studio key** or any **OpenAI-compatible `/v1` endpoint** pasted directly in Settings (browser-only `localStorage`) |
| **3. Optional BYO Supabase (Self-Hosted)** | Cross-device sync for your own profiles, watch history, playlists, subscriptions, and Ishani chat history | **Your own Supabase project** (`NEXT_PUBLIC_SUPABASE_URL` + `NEXT_PUBLIC_SUPABASE_ANON_KEY`) — NiPlex Play does **not** provide hosted Supabase accounts |

---

## Ishani AI (BYOK)

- **What is Ishani?** NiPlex Play's built-in video assistant, centered in the 5-slot mobile bottom navigation bar (`Home`, `Subs`, `Ishani`, `Library`, `Settings`). It is **not** a third-party paid service or separate sign-up.
- **Stateless BYOK Privacy:** Your API key lives only in your browser's `localStorage` and is never stored or logged on any backend. Requests route through the stateless `/api/ai/proxy` relay (avoiding mobile browser CORS/TLS issues) using your own key.
- **Supported Models (Fast & Lightweight):**
  - **Chat Chain:** `gemini-3.5-flash-lite` (default), `gemini-3.1-flash-lite`, `gemini-3.6-flash`, `gemini-3.8-flash`, `gemini-2.5-flash-lite`. Rate-limited flagship models and non-chat/embedding models are excluded by design.
  - **TTS Voices:** `gemini-3.8-flash-lite-tts` (default), `gemini-3.8-flash-tts`, plus instant offline browser voice fallback.
- **BS % / Spam / Fraud Tags:** Optional lightweight metadata scoring. You can adjust thresholds or toggle it completely off in Settings, and videos you have already watched are **never hidden** (they stay visible with their tags).

---

## Honest Notes on Playback Reliability

NiPlex Play is an unofficial YouTube frontend built on `youtubei.js` plus Piped/Invidious fallback pools. Like every unofficial client, YouTube occasionally rotates signatures or throttles public instances. To keep playback reliable:

- **Parallel Race:** The Watch API races Innertube, Piped, Invidious, and oEmbed concurrently (~1–2s load instead of 10s sequential timeouts).
- **Clean Fallback:** If direct streams stall, playback falls back to `youtube-nocookie.com` with the unified RVX overlay, and every watch page includes a one-tap **Open in YouTube** handoff.

---

## Quick Start (Port `2112`)

```bash
git clone https://github.com/Aj-Niplex/niplex-play.git
cd niplex-play
npm install
npm run dev
```

Open **`http://localhost:2112`** in your browser. Zero `.env` setup is required for Guest Mode.

### Optional Environment Variables (`.env.example`)

Copy `.env.example` to `.env.local` **only** if you want to connect your own services:

| Variable | Required? | Purpose |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_APP_URL` | Optional | Base URL of your instance (defaults to `http://localhost:2112`) |
| `NEXT_PUBLIC_SUPABASE_URL` | Optional | **Your own** Supabase project URL for personal multi-profile sync |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Optional | **Your own** Supabase anon / publishable key |
| `PIPED_API_URL` | Optional | Your own self-hosted Piped instance URL |
| `NEXT_PUBLIC_AI_GATEWAY_URL` | Optional | Optional custom OpenAI-compatible `/v1` gateway preset |

> For full self-hosting steps and architecture rationale, see [`docs/LOCAL_SETUP.md`](./docs/LOCAL_SETUP.md), [`docs/OVERVIEW.md`](./docs/OVERVIEW.md), [`agents.md`](./agents.md), or open `/docs` inside the running app.

---

## License & Self-Hosting Terms

NiPlex Play is **source-available** software under the [**NiPlex Play Source-Available Non-Commercial & Personal Self-Hosting License (v1.0)**](./LICENSE) (not an OSI open-source license).

- **Allowed for free:** View, fork, edit, contribute Pull Requests, and self-host privately for your own personal non-commercial use (including `localhost:2112` or a private personal deployment used solely by you).
- **Requires prior written approval:** Public/shared hosting for other users or any commercial/company use. Read the full Self-Hosting T&C at `/selfhost/terms` inside the app.

### Contact, Commercial Licensing & Feature Requests

- **Proton Mail (Fast & Confirmed Reply):** `aj-niplex@proton.me`
- **Gmail:** `adarsh.jaiswal.2112.aj@gmail.com`
- **In-App Templates:** Visit `/docs#contact` in the app for pre-filled Self-Host, Developer/PR, Company/Commercial, Feature Request, and Bug Report email templates.
