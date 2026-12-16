# Sillage - Changelog

Newest first. All dates from git commit metadata.

---

## 2026-11-13

### Tabac 28, and the critic's fixes

Merged with the 9 to 12 Nov work below in #6, and #7 on its own.

- Le Labo Tabac 26 is renamed Tabac 28: Le Labo makes no Tabac 26. Name only; the notes and profile are unchanged and the shelf is keyed by number, so scores and diary carry over (#7).
- Opened screens lose the tab bar, and the back control is a round glass button in the top bar. Notes could be dragged wider than the screen, which slid the fixed tab bar off the bottom; it no longer can.
- The score is one full-width gauge you tap or drag, with Clear, in place of eleven small keys ("Your score · slide to score").
- The opened bottle leads with the real bottle in 3D (drag to turn), named beneath; the strip stays as the fallback when WebGL cannot start.
- Chips are words, the chosen one in a glass lens with a gold hairline. The tab bar has its own set of five stroke icons. Every note shows its count, 1 included.
- Labels no longer refract into doubled text at the bottle's edges. The welcome always opens on a bottle with a real design.

---

## 2026-11-12

### The cabinet, the welcome advert, real bottles, accounts and an iOS shell

- **Shelf** is a three.js cabinet: a walnut turntable stocked with your bottles as glass flacons in each juice's colour. Spin it, flick it, tap the front bottle to open it. It draws only while moving and loads as its own chunk. Family chips restock it.
- **The welcome** is a perfume advert: tonight's bottle in 3D rising out of black under travelling studio light, a slow spritz, the wordmark settling letter by letter. A tap skips it.
- **Real bottles:** 14 bottle designs drawn from brand product photos (shape, cap, glass, juice, label layout, no logos), shared by the cabinet and the welcome.
- **Type:** Bodoni Moda for names and headlines, Jost for the interface, bundled for offline use. Fraunces and Archivo are removed.
- **Liquid glass on every control**, a floating tab bar whose chosen tab is a lens of light, one gold-filled action per view. Strip house and family text raised from 3.70:1 to 4.61:1.
- **Notes** float in a physics field: the 20 most carried notes, sized by how many bottles carry them; pick one up and throw it, tap to open. The full list stays underneath.
- **The holographic card** on an opened bottle: top, heart and base notes beside a volatility column, only where the catalogue places that note for that bottle. It leans to a finger.
- **Accounts**, dormant until a Supabase project is configured: email one-time-code sign-in, sync of shelf, scores, diary and added bottles, and in-app account deletion, with owner-only row security proven on real Postgres. App Store mode starts a new person on an empty shelf; the personal web app is unchanged.
- **iOS:** a Capacitor 8 shell (`npm run build:ios`, provisional bundle id).
- A canvas smoke field behind every page replaces the CSS clouds, and pauses when hidden.

---

## 2026-11-09

### Motion: springs, swipes and the strip being dipped

- Tabs swipe 1:1 under the finger and settle on a spring with the flick's momentum; swipe back from a bottle; rubber-banding past the first and last page. Touch and pen only.
- The strip slides in and soaks its stain, the trail draws itself off the tip, and opening a bottle morphs its row into the page (view transition, plain change where unsupported).
- One gold tab mark glides between tabs with overshoot, a tap ripples, the outgoing page recedes. A once-per-session opening, tap to skip.
- All of it is off under reduced motion.
- The old favicon generator and its test are retired: they still wrote the pre-#3 plum mark, so the suite failed on main and the script would have overwritten the PWA icon.

---

## 2026-11-05

### The tab bar is glass

The bar at the foot of the screen is glass now, so a strip shows through as it passes under: its shape, its stain, bent a little at the rim where the slab is thick. Smoked rather than clear: paper under light labels has to dim. Not the frosted sheen that was retired in September. Nothing glows; the only thing the glass adds is what is already behind it.

- It reads what is under it and smokes over when paper slides beneath, so the five labels hold at 4.5:1 or better at every scroll stop measured (worst 5.24:1). Over the bare plum ground it thins back out.
- The rim bends the backdrop and parts red from blue in Chromium. Safari and Firefox get the same glass without the bend.
- **You** has one new setting, "The glass", clear to smoked, kept on the device.
- Asked for reduced transparency, or in a forced-colours mode, the bar is solid.
- No layout moved: 1,662 nodes across 12 screens fingerprinted against main, none changed.
- The numbers, and the lines of the glass spec that were broken and why, are in `docs/superpowers/plans/2026-11-05-liquid-glass.md`. `node scripts/verify-glass.mjs` reruns them.

---

## 2026-09-29

### Atelier: the redesign, and the rest of the app

The "living aura" direction read as a toy: blurred colour blobs standing in for imagery we do not have, smoke, iridescent sheen. Every bottle is now a **smelling strip**: paper, the name pencilled on it, and the juice's stain soaked into the dipped tip (the scent's authored `color`, so the only colour a scent brings is real data). The ground is the brand plum at night; gold is the liquid, for scores and choices only. Fraunces for names, Archivo for the rest; no tracked-caps eyebrows, no phone frame, no splash.

- Five tabs: **Tonight** (the strip for tonight, its trail, and choose-by-the-evening), **Shelf** (the rack, with your score and the profile as a line of gold density), **Lab**, **Notes** (explorer by note, from your bottles), **You** (your nose, most worn, add a bottle, download your data).
- **The scent page**: full page per bottle, the trail it leaves (length = longevity, spread = projection, from the profile), status, **your 0-10 score**, **a wear diary** ("wore it today"), its profile as bars, how to wear it, and the best layering partner already on your shelf.
- **Add a bottle** the collection does not have: stored unprofiled, so it sits out of every score, trail and pairing until it has a real profile. Nothing is ever guessed or scraped.
- Everything stays on the device; "Download my data" exports it as JSON.
- Retired and deleted: Smoke, Splash, Material, the Wheel's orbit, the fake Daily reminder toggle.

---

## 2026-09-28

### Your shelf is yours (roadmap P1 + P2)

- Each open bottle on the Shelf gets **This bottle: Shelf / Finished / Wishlist**. The state is written through the typed domain wardrobe (`localStorage`, key `sillage.wardrobe.v1`) and survives a reload; a bottle with no entry is on the shelf.
- The Shelf header counts what is where ("14 on the shelf · 1 finished"), a status filter row sits under the season row, and a finished or wishlist bottle says so in words on its row.
- Home (Scent of the Day, From your shelf, the wardrobe ledger), Daily and Nose read only the bottles on the shelf; an empty shelf says so instead of crashing or inventing a number.
- Settings (Shimmer, Background, Daily reminder) persist, and a stored value the app does not recognise is ignored.
- A refused storage write (private mode, full quota) no longer freezes the UI.
- Home moved out of `SillageApp.tsx` into `Home.tsx`. 57 tests green (7 new).

---

## 2026-06-25

### Full brainstormed app (commit 67915bf)

Built the complete brainstormed vision after the 25 Jun intermediate shell:

- **Splash screen** (`Splash.tsx`) - smoke curls, gold serif SILLAGE wordmark draws in under a sheen sweep, palette auras bloom, then the whole thing dissolves into Home. Skippable on tap.
- **Breathing Home** - contextual greeting driven by live time and season; Scent of the Day aura hero with a one-line reason built from real scent fields; From-your-shelf aura card row.
- **Living Scent Wheel** (`Wheel.tsx`, `families.ts`) - 9 families orbit a glowing hub; tap to crown a family and filter the shelf. Family membership is derived from real profile axes (warmth, freshness, woody etc.), not hand-coded; counts reflect actual catalogue data.
- **Nose (profile) tab** - dominant families, signature notes, and anchor scent all computed live from the shelf contents.
- **Settings** - functional Shimmer toggle, Smoke/Aurora background selector, replay-open button.
- Aura cards are `radial-gradient` from each scent's real `color` field, not hotlinked stock imagery.
- 45 tests green at ship.
- Split `SillageApp.tsx` (now 390 lines) into `Smoke.tsx`, `Splash.tsx`, `Wheel.tsx`, `families.ts` to stay under 500 lines per file.

### Vertical phone shell (commit c196fbb)

- Phone-framed immersive layout with ambient smoke canvas rising behind the app.
- Crafted SVG bottom nav (7 tabs: Home, Wheel, Shelf, Perfumery, Daily, Nose, Settings) with a gliding indicator that springs across tabs with overshoot.
- Shelf gains search, family-filter chips, and sort (newest/rating).
- Daily tab runs on mood + occasion inputs via `scoreScent` / `rankDaily` from `src/domain/selector.ts`.
- Perfumery Lab wired to `chemistryOf` from `src/domain/chemistry.ts`; displays a glowing Chemistry Score and `getLayerPartner` suggestions.

### Cache headers fix (commit c391ea6)

- Netlify config forces revalidation of `index.html` so no client stays pinned to a stale build after a deploy.

---

## 2026-06-20

### Phase 1 and 1.5 go live (commits e944b5f, 24a57fb, e3c9d39, merges)

- Restored the real typed Sillage (Phase 1 + 1.5 engines) as the live Netlify app, replacing the prior placeholder.
- Netlify build config (`netlify.toml`) added; SPA redirect fallback (`/* -> /index.html 200`) so deep links work.
- Page title and meta description set.
- Phase 1.5 domain-depth implementation plan committed to `docs/superpowers/plans/`.

---

## 2026-06-16

### Phase 1.5 - Domain depth (commits 9a5b43d, d215be8, 8494a49, 906b575)

- **Chemistry engine** (`src/domain/chemistry.ts`) - `calcChemistry(scents)` ported from the original `App.jsx` `FRAGRANCES` array. Returns a `ChemistryResult` with weighted-axis blending. Fully typed, unit-tested.
- **Daily Selector engine** (`src/domain/selector.ts`) - `scoreScent`, `rankDaily`, `getLayerPartner` ported verbatim from legacy source. Physics-style scoring against time-of-day, season, weather, and recency. Fully typed, unit-tested.
- **Enriched seed catalogue** (`src/domain/catalogue.seed.ts`) - all 15 Phase 1 scents given real numeric profiles (11 axes: warmth, freshness, sweet, dark, floral, spicy, green, woody, smoky, musky, resinous, plus projection/longevity/weight). Numbers transcribed from the original source, nothing invented. 3 legacy-only scents added (`iaq-spanishtobacco`, `lelabo-tabac26`, `tomford-noirextreme`). Total: 18 scents. 4 scents with no legacy equivalent left without a `profile` by design.
- **Chemistry pairings** (`src/domain/pairings.ts`) - `chemistryPairings(target, owned)` added alongside the existing `suggestPairings`.
- `Scent` type extended with optional `ScentProfile`, `ScentTags`, `season`, `mood`, `aura`, `application`, `effect`.

---

## 2026-06-15

### Phase 1 - Foundation (commits 7c3b910 through 2fdaa7e6)

- Vite + React 18 + TypeScript scaffold; Vitest + @testing-library/react test runner.
- **Domain types** (`src/domain/types.ts`) - `Scent`, `Note`, `Accord`, `Family`, `WardrobeEntry`, `Ownership`.
- **Catalogue service** (`src/domain/catalogue.ts`) - `getAll`, `getById`, `search`, `filter`, `sort`; pure functions, zero framework imports.
- **15-scent seed catalogue** (`src/domain/catalogue.seed.ts`) - real scent data, no invented values.
- **Local-first wardrobe store** (`src/domain/wardrobe.ts`) - `localStorage` persistence behind a repository interface with subscribe for UI reactivity.
- **Wardrobe-based pairing suggestions** (`src/domain/pairings.ts`).
- **UI primitives** - `GlassCard.tsx`, `RatingMeter.tsx` (0-10 scale), `ScentCard.tsx` (layered notes display).
- **Shelf page** - search, family filter, sort.
- **Scent detail page** - accords, note pyramid (top/heart/base), Sillage Score, pairings.
- **App shell** - react-router-dom v6 routes, Fraunces + Archivo fonts, design tokens in `tokens.css`.
- Design tokens system (`src/ui/tokens.css`).

---

## Pre-June 2026

- Original Sillage SPA deployed to `sillagefragrance.netlify.app` with no recoverable source code, no persistence.
- v2 scoring engine, darker metallic aesthetic, 15 fragrances (commits d18f022, e15710b).
- Luxury app icon + PWA manifest (a6556e4, f0b30da).
- Design specs and brand mark spec committed (commits 0b0e790 through 5d76e41).
