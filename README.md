# Resurface.AI

Turns the stuff you save on YouTube, Instagram and Chrome into short sessions that fit the time you have.

## Why

People save things all the time and almost never go back to them. With ten free minutes you
don't want a list of ninety saves. You want the one thing worth doing in those ten minutes.

## What it does

- **Brings your saves together.** YouTube playlists (with durations), Chrome bookmarks (through
  the extension) and Instagram saves (from your data export).
- **Builds a session.** You say how much time you have. Each save gets a score based on your
  goals, how long it has been waiting, how much focus it needs, and whether it fits the time.
- **Explains its picks.** Every item shows why it was chosen.

## Run it locally

You need Node.js 20+, pnpm and a Supabase project.

```bash
pnpm install
cp .env.example .env.local   # fill in your Supabase URL and keys
pnpm dev                     # http://localhost:3000
```

Before you sign up, run every SQL file in `supabase/migrations/` (oldest first) in the
Supabase SQL editor.

Checks:

```bash
pnpm lint
pnpm test
pnpm build
```

## Project layout

| Folder | What's in it |
| --- | --- |
| `src/app` | Pages and API routes (Next.js App Router) |
| `src/lib` | Importing, cleaning up and tagging saves, plus the YouTube and Instagram connectors |
| `src/features/recommendations` | Scoring and session building |
| `extension/` | Chrome extension for bookmarks and open tabs |
| `supabase/migrations/` | Database schema |

## Deploying

Deploy to Vercel and add every variable from `.env.example`. See
[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for YouTube OAuth setup. The scheduled jobs
(processing new saves, reminder emails) run from `.github/workflows/maintenance.yml` and
need the `PRODUCTION_APP_URL` and `CRON_SECRET` repository secrets.

## Team

Built at the ACM Hackathon by Anubhav Sharma, Aritra Raychaudhuri, Manav Somani and Tanay Mittal.
