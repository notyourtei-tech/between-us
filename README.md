# Between Us

**English**  ·  [日本語](README.ja.md)  ·  [简体中文](README.zh-CN.md)

Two people are saving for the same trip, one in yen and the other in dollars. Between Us puts the countdown, shared memories and contributions in one place. Each entry keeps its original currency while both partners can track the same goal.

**[Open the app](https://between-us-vercel.vercel.app)**　·　React 19 · TypeScript · Vite · Supabase

## Follow a contribution

1. In the local preview, set a meeting date and a savings target.
2. Add a contribution in JPY and another in USD. Compare each person's subtotal with the combined progress.
3. Refresh the rates. The estimate can change while the original amounts stay the same.

## How two people share one record

- [Currency conversion](src/lib/exchange-rates.ts) uses CNY as the common base for CNY, JPY, USD and BYN. The app starts from cached or built-in rates and fetches updates from ExchangeRate-API. Totals are estimates.
- The [data gateway](src/lib/data-gateway.ts) gives the UI one interface for a browser-only preview and a shared Supabase space. The preview stores edits locally and cannot accept invitations.
- The [PostgreSQL schema](supabase/schema.sql) defines membership, invite codes and row-level security. Members can append savings and memories. [Realtime subscriptions](src/App.tsx) refresh the shared view when either partner makes a change.

## Run the preview

With Node.js 22.12+ and npm, leave the Supabase variables unset to use sample data.

```sh
git clone https://github.com/notyourtei-tech/between-us.git
cd between-us
npm ci
npm run dev
```

Open the local URL printed by Vite. Run `npm run lint` and `npm run build` to check the frontend.

## Enable a shared space

Apply [schema.sql](supabase/schema.sql) to a new Supabase project, enable email authentication and register your redirect URL. Copy [.env.example](.env.example) to `.env.local` and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`. Use only a browser-safe public key. Restart Vite and join from a second account using the invitation code.

[Deployment guide](DEPLOYMENT.md) · [Optional Render service](render.yaml)
