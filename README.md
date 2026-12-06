# SalesQuest — Netlify starter

Responsive React + Vite web foundation for SalesQuest. Includes a character-centred home hub, 11-world quest overview, interactive sample boss battle, profile placeholder, Supabase client setup and Netlify SPA routing.

## Run locally
Requires Node.js 20+.

```bash
npm install
cp .env.example .env.local
```

Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in `.env.local`, then:

```bash
npm run dev
```

## Deploy to Netlify
1. Create a GitHub repository and upload the contents of this folder to its root.
2. In Netlify choose **Add new site → Import an existing project** and connect GitHub.
3. Build command: `npm run build`; publish directory: `dist`.
4. Add environment variables `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in Netlify site configuration.
5. Deploy. `netlify.toml` already contains the SPA redirect.

Only use the Supabase publishable/anon key in the browser. Never put a service-role/secret key in a `VITE_*` variable.

## Scope and next work
This is a deployable starter, not the complete 110-level product. Battle rewards are local demo state. Authentication, cloud saves, server-validated XP/progression, full lessons, character art/animation, all mini-games, customer simulator, leaderboards, admin portal, security policies and native app packaging remain to be implemented and tested.
