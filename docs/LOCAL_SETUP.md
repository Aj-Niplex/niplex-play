# Local Setup & Personal Self-Hosting Guide

NiPlex Play is **source-available** and free to run privately for your own personal non-commercial use. Public/shared hosting for others or commercial use requires prior written approval—see [`LICENSE`](../LICENSE) and `/selfhost/terms`.

## 1. Run Locally in 60 Seconds (Port `2112`)

**Requirements:** Node.js 18+ (Node 20 LTS recommended) and `npm`.

```bash
git clone https://github.com/Aj-Niplex/niplex-play.git
cd niplex-play
npm install
npm run dev
```

Open **`http://localhost:2112`** in your browser.

- **Zero env vars needed:** Guest Mode works immediately using browser `localStorage`.
- **Production build:**
  ```bash
  npm run build
  npm run start
  ```
  Runs on `http://localhost:2112` by default.

## 2. Optional Environment Variables (`.env.local`)

NiPlex Play does **not** offer hosted Supabase or shared AI keys—bring your own accounts and keys if you want optional sync or custom presets:

```bash
cp .env.example .env.local
```

| Variable | Required? | Description |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_APP_URL` | Optional | Your instance URL (defaults to `http://localhost:2112`) |
| `NEXT_PUBLIC_SUPABASE_URL` | Optional | Your own Supabase project URL for personal multi-profile sync |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Optional | Your own Supabase anon / publishable key |
| `PIPED_API_URL` | Optional | Your own self-hosted Piped instance URL |
| `NEXT_PUBLIC_AI_GATEWAY_URL` | Optional | Optional default OpenAI-compatible `/v1` gateway preset |

### Optional: Your Own Supabase Migration

If you connect your own Supabase project for personal cross-device sync, run `supabase/migrations/001_initial_schema.sql` in your Supabase SQL Editor.

## 3. Enabling Ishani AI (Browser-Direct BYOK)

1. Open **Settings** (`/settings`) inside your running app.
2. Paste your **Google AI Studio API key** (defaults to `gemini-3.5-flash-lite`) or your own **OpenAI-compatible `/v1` endpoint + Bearer key**.
3. Keys stay strictly in your browser's `localStorage` and requests go directly from your browser to your AI server.

## 4. Public / Commercial Hosting Inquiries

- **Proton Mail (Fast & Confirmed):** `aj-niplex@proton.me`
- **Gmail:** `adarsh.jaiswal.2112.aj@gmail.com`
