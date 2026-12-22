# agents.md — NiPlex Play

Instructions for AI coding agents working on **NiPlex Play** (`private-niplex-play` and public source-available `niplex-play`).

---

## 1. Project Overview & License Rules
- **App**: NiPlex Play — AMOLED-first, mobile-first YouTube client with Netflix-style multi-profiles, RVX Extended settings, SponsorBlock/RYD, Token Vault rewards, and **Ishani AI** (video Q&A, multimodal image analysis, Gemini TTS, Mermaid/rich Markdown, and configurable chat history).
- **License**: **Source-available (NOT open-source)**. Never describe the project as "open-source". Personal/non-commercial self-hosting is permitted; public/shared or commercial hosting requires prior written permission from Adarsh Jaiswal (`aj-niplex@proton.me`).
- **Default Port**: `2112` (configured in `package.json`).

---

## 2. Tech Stack & Verification Commands
- **Framework**: Next.js `14.2.28` (App Router, React 18, TypeScript, Tailwind CSS, `lucide-react`)
- **Auth & Database**: Supabase (`@supabase/ssr`, `@supabase/supabase-js`) with Postgres Row Level Security (RLS)
- **Commands**:
  - Dev server: `npm run dev` (runs on port `2112`)
  - Typecheck + production build (run before every push):
    ```bash
    npx tsc --noEmit && npm run build
    ```

---

## 3. Repository Structure
- `src/app/` — App Router pages (`/`, `/watch`, `/ishani`, `/profiles`, `/auth`, `/rewards`, `/settings`, `/docs`, `/selfhost/terms`, `/library`, `/subscriptions`, `/search`, `/channel/[id]`, `/playlist/[id]`, `/share`)
- `src/app/api/` — Route handlers:
  - `ai/proxy/route.ts` — Stateless BYOK relay for Gemini Chat, Gemini TTS, key validation, and OpenAI-compatible gateways
  - `ishani/history/route.ts` — Authenticated per-profile Ishani chat history sync (`preferences.custom_settings.ishaniChatHistory`)
  - `media/*` & `rvx/*` — YouTube/Piped metadata, audio, comments, SponsorBlock, and Return YouTube Dislike proxies
  - `auth/*` & `youtube/sync/route.ts` — Supabase auth callback, verified sign-out, and read-only YouTube subscription sync
- `src/components/` — UI components (`IshaniChatHub.tsx`, `MarkdownRenderer.tsx`, `VideoPlayer.tsx`, `AppShell.tsx`, `ProfileSwitcherModal.tsx`, etc.)
- `src/lib/` — Core libraries:
  - `ai/` — `client.ts` (chat + fallback chain), `tts.ts` (Gemini TTS + browser fallback), `history.ts` (Server/Browser storage), `decision.ts`, `watchguard.ts` (secret scanner + safe settings allowlist), `provider.ts`
  - `rvx/` — `defaults.ts`, `filter.ts`, `importer.ts`, `deepLink.ts`
  - `supabase/` — `client.ts`, `server.ts`, `middleware.ts`
  - `security.ts`, `sanitize-html.ts`, `tokens.ts`, `professions.ts`, `taste.ts`
- `public/icons/` — Official brand vector logo (`logo.svg`, `icon.svg`)
- `supabase/migrations/` — `001_initial_schema.sql`, `002_custom_profile_logo.sql`, `003_security_hardening.sql`

---

## 4. Non-Negotiable Security & Data Isolation Rules
1. **No `service_role` keys or admin backdoors**: Never introduce `SUPABASE_SERVICE_ROLE_KEY`, admin bypass routes, or hardcoded credentials anywhere in the repo. All DB access must use `NEXT_PUBLIC_SUPABASE_ANON_KEY` with the authenticated user's JWT session.
2. **Strict Row Level Security (RLS)**: Every user table (`profiles`, `watch_history`, `preferences`, `custom_rows`, `subscriptions`, `saved_videos`, `playlists`) must enforce per-user ownership via `account_id = auth.uid()` and `public.is_profile_owner(profile_id)` (`SECURITY INVOKER`, locked `search_path`, revoked from `public` and `anon`).
3. **Verify profile ownership on server routes**: Any API route accepting a `profileId` must call `supabase.auth.getUser()` and confirm `profiles.account_id === user.id` before reading or writing.
4. **Stateless BYOK AI Relay (`/api/ai/proxy`)**: Never store, log, or persist user API keys on the server. Preserve SSRF protections blocking cloud metadata (`169.254.169.254`, `metadata.google.internal`) and private LAN ranges (`10.x`, `192.168.x`, `172.16-31.x`).
5. **WatchGuard Secret Firewall**: Keep `scanForSecrets()` active in Ishani chat so pasted API keys/tokens are blocked before leaving the client.
6. **No secrets in Git**: Never commit `.env`, `.env.local`, OAuth client secrets, or personal tokens.

---

## 5. AI & TTS Model Policy
- **Chat Fallback Chain** (`src/lib/ai/client.ts`):
  - `gemini-3.5-flash-lite`, `gemini-3.1-flash-lite`, `gemini-3.6-flash`, `gemini-3.8-flash`, `gemini-2.5-flash-lite`.
  - **Blocked in chat `generate`**: Never route chat requests to embedding, decision, image, video, TTS, or live models (`/(embed|embedding|decision|imagen|veo|tts|transcribe|live|aqa|robotics|computer-use)/i`).
  - **Do not add** rate-limited flagship models (`gemini-helium`, `gemini-4-hydrogen`) to default chat chains.
- **TTS Allowlist** (`/api/ai/proxy` with `action: 'tts'`):
  - `gemini-3.8-flash-lite-tts` (default), `gemini-3.8-flash-tts`, `gemini-3.1-flash-tts-preview`, with instant offline `browser` (`speechSynthesis`) fallback.
- **Chat History Storage**:
  - Defaults to `server` (`/api/ishani/history` -> Supabase `preferences.custom_settings.ishaniChatHistory`, auto-falling back to `browser` for Guest accounts) and supports switching to `browser` (`localStorage` only, zero server writes).

---

## 6. UI & Code Conventions
- **AMOLED-first & mobile-first**: Base surface `#000000`, card surfaces `#0B0B0E` / `#0D0D11`, crisp subtle `border-white/[0.08]` hairlines.
- **Keep Ishani's upper UI clean**: Place secondary toggles (Voice/TTS model & voice, Auto-Speak, Controlled/Auto settings mode, History storage mode) inside the `+` menu and keep Chat History in its compact icon button next to `+`.
- **Rich Markdown (`src/components/MarkdownRenderer.tsx`)**: Maintain support for Mermaid diagrams (lazy-loaded `mermaid@11`), safe inline SVG previews (sanitized), Obsidian/GitHub callouts, checklists, tables, and math rendering.
- **Brand Assets**: Use `public/icons/logo.svg` (512×512 pure vector) as the canonical logo mark.
