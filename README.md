# Дневник Авантюриста (swade-character-creator)

Mobile-first offline PWA character sheet for Savage Worlds Adventure Edition with optional Deadlands content. Russian UI, single character, all data in `localStorage`, no backend.

The full product spec is in [`SPEC.md`](SPEC.md). Read it before changing behavior.

## ⚠️ Required: rulebook PDFs

**Development absolutely requires the rulebook PDFs. They are not in this repository and must be obtained separately.**

All game content in `src/data/*.json` (skills, edges, hindrances, powers, equipment, arcane backgrounds) is copied verbatim from the Russian SWADE rulebook or translated from the English Deadlands book. Any work on rules, data, requirements, costs or descriptions must be checked against the source books. Without them, you can't verify or extend the data correctly.

Place these files in the repository root, using exactly these names:

| File | Contents |
|---|---|
| `SWADE_RUS_v1.06.pdf` | Russian SWADE core rulebook, v1.06 |
| `Deadlands SWADE.pdf` | Deadlands: The Weird West (SWADE edition), English |

`*.pdf` is gitignored. **Never commit the PDFs**: they are copyrighted and this repository is public. Copy them between machines privately, for example through personal cloud storage.

## Setup

Requirements: Node 24+ and pnpm 10+.

```sh
git clone git@github.com:Jeaciaz/adventurer-diary.git swade-character-creator
cd swade-character-creator
pnpm install
# copy the rulebook PDFs into the repo root (see above)
pnpm dev
```

`pnpm dev` runs Vite with `--host`, so the app is also reachable from a phone on the same network.

## Scripts

| Command | What it does |
|---|---|
| `pnpm dev` | Start the dev server |
| `pnpm test` | Compile the store/storage modules and run `tests/*.test.cjs` with `node --test` |
| `pnpm typecheck` | Type-check without emitting |
| `pnpm build` | Type-check and build to `dist/` |
| `pnpm preview` | Serve the production build locally |
| `pnpm deploy:pages` | Build with the `/adventurer-diary/` base and force-push `dist/` to the `gh-pages` branch |

`deploy:pages` refuses to run if the working tree has uncommitted or untracked changes.

## Project layout

```
src/
  data/        rulebook-derived JSON content (+ index.ts loader)
  store/       character state, promotions, backfill logic
  storage/     localStorage persistence and schema migrations
  tabs/        one component per app tab
  components/  app-specific components
  ui/          shared UI primitives on top of daisyUI
  validation.ts  valibot schemas for import/persisted data
tests/         node:test suites (CommonJS, run against compiled output)
scripts/       test runner and GitHub Pages deploy
```

Stack: SolidJS, TypeScript, Vite, Tailwind with daisyUI, lucide-solid, valibot, vite-plugin-pwa.

## Persistence and migrations

Storage keys and the schema version are documented in `SPEC.md` under "Storage". When you change the persisted character shape, bump the schema version and add a migration in `src/storage/`, so that existing users' saves keep loading.
