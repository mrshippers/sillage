# Sillage

A wardrobe for the way you actually wear scent.

## About

Sillage is a single-page web app for keeping your fragrances. Five tabs (Tonight, Shelf, Lab, Notes, You), a page per bottle with a 0 to 10 score and a wear diary, and bottles marked as on the shelf, finished or wishlist. The data stays on the device.

Built with React 19, TypeScript, Vite and three.js. A Capacitor project in `ios/` wraps the same build as an iOS app.

Accounts are optional and off unless the build has Supabase settings. The tables and row level security are in `supabase/migrations/`.

| path | what it holds |
|---|---|
| `src/domain/` | catalogue, chemistry, pairing and selection logic |
| `src/sillage/` | the screens and 3D scenes |
| `src/cloud/` | account sync and its tests |
| `docs/` | changelog, roadmap, design spec and plans |

## Setup

You need Node 22 (Netlify builds the web app on Node 20, which also builds it; the iOS tooling needs 22).

```bash
git clone https://github.com/mrshippers/sillage.git
cd sillage
npm ci
```

No `.env` file is needed. Optional build variables:

| name | effect |
|---|---|
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | turn accounts on (use the public anon key only) |
| `VITE_PERSONAL` | set to `0` to start with an empty shelf |

## Running

```bash
npm run dev        # http://localhost:5173
npm run build      # type check, then build into dist/
npm run preview    # serve dist/ on http://localhost:4173
```

Checks:

```bash
npm run lint
npm test
node scripts/audit-motion.mjs   # motion rules over the stylesheet
```

The tests include a row level security check that runs the migration on an in-process Postgres, so no database is needed.

iOS web assets, built and synced into the Xcode project:

```bash
npm run build:ios
```

Netlify builds with `npm run build` and publishes `dist/` (see `netlify.toml`).
