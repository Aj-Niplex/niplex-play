# Contributing to NiPlex Play

Thanks for checking out NiPlex Play! This is a **source-available** project—anyone can read, fork, modify, self-host privately, and open Pull Requests.

## Local Setup (Port `2112`)

```bash
git clone https://github.com/Aj-Niplex/niplex-play.git
cd niplex-play
npm install
npm run dev
```

Open **`http://localhost:2112`** in your browser.
> You do **not** need Supabase, Google OAuth, or any AI keys to work on the UI, player, or feed—browser-only Guest Mode works out of the box with zero env vars.

## Pull Request Guidelines

1. **Keep it clean & AMOLED-first:** Match the `#000000` / `#0f0f0f` surface tokens and test on mobile viewport widths (390×844) as well as desktop.
2. **Never route user AI keys through server API routes:** All Ishani AI and Decision Model calls must stay 100% browser-direct.
3. **Never add slow/rate-limited flagship models as defaults:** Keep `gemini-3.5-flash-lite` as the default.
4. **Verify before opening a PR:**
   ```bash
   npx tsc --noEmit && npm run build
   ```
5. **Respect the License:** NiPlex Play is licensed under the [Source-Available Non-Commercial & Personal Self-Hosting License](./LICENSE). See `/selfhost/terms` for full self-hosting and commercial terms.

## Need Help or Want to Propose a Feature?

- **Proton Mail (Fast & Confirmed):** `aj-niplex@proton.me`
- **Gmail:** `adarsh.jaiswal.2112.aj@gmail.com`
- Or open an Issue / Pull Request on GitHub.
