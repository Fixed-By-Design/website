# Fixed by Design

The official website for [Fixed by Design](https://github.com/Fixed-By-Design), an opinionated Fabric modpack that redesigns Minecraft Survival.

The site is the project's understanding and decision layer. GitHub stays the development layer, Minecraft the playtesting layer, Modrinth the distribution layer.

## Stack

Nuxt 4 with TypeScript strict mode, Nuxt UI 4 on Tailwind CSS 4, Nuxt Content 3 for Git-based documentation, Drizzle ORM on PostgreSQL for runtime data, and nuxt-auth-utils for GitHub OAuth.

## Where things live

Anything a maintainer authors as prose lives in Git under `content/` and is edited by opening a pull request. Anything the application mutates at runtime lives in PostgreSQL.

| Content | Where |
| :-- | :-- |
| Features | `content/features/*.md` |
| Wiki | `content/wiki/*.md` |
| Design decisions | `content/design/*.md` |
| Changelog | `content/changelog/*.md` |
| Standalone pages | `content/pages/*.md` |
| Feedback, problems, roadmap, users, API keys | PostgreSQL |

Collection schemas are defined in `content.config.ts`. The database schema is `server/database/schema.ts`.

## Running it

```bash
pnpm install
cp .env.example .env          # then fill it in
createdb fixed_by_design
pnpm db:migrate
pnpm db:seed
pnpm dev
```

`.env` needs a `NUXT_SESSION_PASSWORD` of at least 32 characters, a `NUXT_DATABASE_URL`, and a GitHub OAuth application with `http://localhost:3000/auth/github` as its callback URL.

`NUXT_ADMIN_GITHUB_LOGINS` must contain your GitHub login before you sign in for the first time, otherwise the account is created as `player` and the dashboard stays locked. It accepts a comma-separated list and is re-checked on every sign-in, so setting it later and signing in again also works.

`NUXT_PUBLIC_DISCORD_URL` is optional. Every Discord link on the site is hidden while it is empty.

The seed script prints a development server API key you can use against the Minecraft endpoint.

## Commands

| | |
| :-- | :-- |
| `pnpm dev` | Development server |
| `pnpm build` | Production build |
| `pnpm test` | Unit tests |
| `pnpm lint` | ESLint |
| `pnpm typecheck` | Type check |
| `pnpm db:generate` | Generate a migration from the schema |
| `pnpm db:migrate` | Apply migrations |
| `pnpm db:seed` | Reset and reseed the database |
| `pnpm db:studio` | Drizzle Studio |

## Adding content

**A wiki page.** Create `content/wiki/<order>.<slug>.md` with `title`, `description`, `section` and `order` in the frontmatter. The numeric prefix sets ordering and is stripped from the URL. The sidebar groups by `section` automatically.

**A feature.** Create `content/features/<slug>.md`. Required frontmatter: `title`, `summary`, `category`, `pillar`, `mod`, `status`, `vanilla`, `problem`, `solution`. Setting `featured: true` puts it on the homepage. No application code changes.

**A design decision.** Create `content/design/<slug>.md` with `title`, `summary` and `decidedOn`. Follow the Problem, Evidence, Constraints, Considered solutions, Decision, Consequences structure.

**A roadmap item.** Roadmap items live in the database. In this version the seed script is the editor; edit `server/database/seed.ts` and re-run `pnpm db:seed`.

## The Minecraft feedback API

```
POST /api/v1/feedback
Authorization: Bearer <server api key>
```

```json
{
  "message": "Villages feel too common",
  "player": "PlayerName",
  "playerUuid": "...",
  "version": "1.8.0",
  "server": "playtest",
  "dimension": "minecraft:overworld",
  "x": 120.5,
  "y": 68,
  "z": -348.2
}
```

`id`, `createdAt`, `status` and `source` are generated server-side. Keys are stored as a SHA-256 hash plus a lookup prefix, verified in constant time, rate limited per key, and revocable through the `revoked_at` column.

## Roles

`visitor`, `player`, `contributor`, `maintainer`, `admin`. Every check runs server-side through `requireRole` in `server/utils/auth.ts`. Frontend visibility is a convenience, never the boundary.

## Object boundaries

These are deliberately separate and should stay that way.

**Feature** is something that exists in the game. **Wiki page** is documentation for using it. **Feedback** is a raw player observation. **Problem** is a structured synthesis of an actual design problem, built from many feedback entries. **Proposal** is one possible solution. **Design decision** is the accepted solution and its reasoning. **Roadmap item** is a public initiative. **GitHub issue** is concrete development work, and lives on GitHub.

Feedback never becomes a GitHub issue automatically, and one problem is never one feedback entry.

## Credits

The first elytra rework of Exploration Reloaded, and its Cloudskipper enchantment, are a port of **[Aileron](https://github.com/LodestarMC/Aileron)** by ryanhcode and Violunae and its Fabric rewrite **[Eleron](https://codeberg.org/sindercube/eleron)** by sindercube, both LGPL-3.0-only. Exploration Reloaded is licensed LGPL-3.0-only so it can carry that code. Several exploration systems also derive from **[Fixed Minecraft](https://github.com/GreenJAB/fixed-minecraft)** by green_jab, MIT-licensed and used with permission.

## What is deliberately not built

No Discord clone, no GitHub Issues clone, no Modrinth clone, no generic CMS. External systems are referenced, not rebuilt.

## Not yet implemented

GitHub issue synchronisation, automatic Modrinth release fetching, a proposal and design decision editor, and contributor assignment. The schema and routing are prepared for all of them; the current implementation uses external links and Git-based content.

## English and French

English URLs stay unchanged; French pages live under `/fr`. The language switch keeps the current page. Set `NUXT_PUBLIC_SITE_URL=https://fixedbydesign.com` in production for canonical URLs, language alternatives and the sitemap.

Every document has a counterpart at `content/fr/<collection>/<same-file>.md`. Keep the filename, mod names, IDs, enum fields and commands identical; translate editorial fields and the body. Internal Markdown links can use the original English path: `ProseA` selects the current language. Add the French document whenever publishing or updating English content.

Interface copy lives in `shared/i18n/fr.json`, keyed by its English source. Use `useSiteLocale().t()` in components and `translate()` on the server. Public roadmap titles, summaries, domains and link labels also use this dictionary, so add or update their French entries when publishing database content. Player feedback and other user-authored text remain as submitted. Unknown source text falls back to English.

The French teleportation diagrams are generated from the original SVGs with `python3 scripts/localize-teleportation-diagrams.py`; their wording lives in `scripts/teleportation-fr.json`. Regenerate them after changing the English diagrams.

`pnpm test` checks document parity, translation placeholders, language navigation and accent-insensitive search. Also run `pnpm lint`, `pnpm typecheck` and `pnpm build` before publishing.
