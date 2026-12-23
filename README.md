# Richup — multiplayer Monopoly

A browser Monopoly where the server, not the browser, owns the game. Every action — a dice roll,
a property purchase, an auction bid, a trade, a bankruptcy — is a request that one server function
validates against the current state and applies. A tampered client cannot cheat, because it is
never trusted to change the game on its own.

Built with Next.js 15, TypeScript and Supabase (Postgres + Realtime + Edge Functions).

## How it stays honest

- The whole game lives in Postgres. **Row-level security** lets only the players in a room read it.
- `supabase/functions/game-action` is the single authority: it checks every move server-side before
  writing it, so rules can't be bypassed from the front end.
- Supabase Realtime pushes each committed change to every player; presence shows who's in the room.
- The rules themselves — rent, property groups, turns, bankruptcy, bot play — live in
  `src/lib/game/`.

## Run it

```bash
npm install
cp .env.local.example .env.local      # fill in your Supabase project
npm run dev                           # http://localhost:3000
```

Apply `supabase/migrations/` to your project and deploy the `game-action` edge function.

| Variable | |
|----------|--|
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | the Supabase project |
| `NEXT_PUBLIC_APP_URL` | the app's own URL, for auth redirects |

Live demo: https://monopoly-navy-one.vercel.app
