# NiPlex Play — Architecture & Engineering Overview

NiPlex Play is a **source-available**, AMOLED-first YouTube web & PWA client built with Next.js 14 (App Router), React 18, and Tailwind CSS.

## Core Design Principles ("Why We Coded It This Way")

1. **Zero-Key Core First**
   - Ad-free playback, SponsorBlock auto-skip, Return YouTube Dislike, Shorts filtering, **Load More** pagination, local Guest profiles, history, and playlists work with zero API keys and zero backend database.
2. **No Hosted Supabase — Bring Your Own Stack**
   - We provide the code, not a hosted multi-tenant database. Guest Mode uses browser `localStorage`; self-hosters who want personal cross-device sync can plug in their own Supabase project via `.env.local`.
3. **100% Browser-Direct AI (Zero Server Proxy)**
   - Ishani AI, AI Recommended Feed, and Decision Model BS/Spam tagging call the user's configured Gemini or OpenAI-compatible `/v1` endpoint straight from the browser.
   - `next.config.mjs` configures `connect-src 'self' https: wss://*.supabase.co` so custom HTTPS AI gateways are never blocked by CSP.
4. **4-Hour AI Feed Cooldown**
   - Auto AI recommendations cache locally and regenerate only on manual click or after 4 hours since the last run, protecting free-tier API quotas.
5. **Watched Videos Are Never Hidden**
   - Decision Model scoring stamps `BS %` / `Spam` / `Fraud` badges on cards, but any video already in your watch history is never hidden from your feed.
6. **Parallel Multi-Provider Media Failover**
   - `src/lib/media/index.ts` races `youtubei.js`, Piped, Invidious, and oEmbed concurrently with tight timeouts so Watch pages resolve in ~1–2 seconds instead of stalling on sequential fallbacks.
7. **Developer / Full Mode Feature Gating**
   - Power-user controls (such as custom Android package handoff IDs) stay hidden behind Developer / Full customization depth in Settings so everyday users get a clean interface.
8. **Default Port `2112`**
   - Local dev (`npm run dev`) and start (`npm run start`) default to port `2112` so NiPlex Play never clashes with other `localhost:3000` apps.

## Key Routes

- `/` — Home feed with category pills, Continue Watching, AI Recommended row, Decision tags, and **Load More** pagination.
- `/ishani` — Full-screen Ishani AI multimodal chat hub (photo + YouTube link `+` prompt box, Controlled/Auto mode toggle).
- `/watch/[id]` — Unified RVX player, SponsorBlock seekbar markers, RYD counts, **Open in YouTube** handoff, and **Ask Ishani**.
- `/profiles` — Separated **Account** and **Profiles** sections with post-creation workspace settings.
- `/settings` — AMOLED Settings for playback, SponsorBlock, Decision thresholds, Developer mode, and BYOK AI configuration.
- `/docs` — Full in-app documentation, FAQs, architecture rationale, and interactive Contact / Request templates.
- `/selfhost/terms` — Source-Available Self-Hosting & Commercial Terms and Conditions.
