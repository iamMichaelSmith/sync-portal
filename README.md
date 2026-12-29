# Sync Portal

Private music sync catalog for pitching tracks to supervisors, brands, and sync teams — with curated playlists and expiring share links.

## Problem

Music libraries often pitch over scattered Drive folders and generic file links. Sync Portal keeps masters, previews, stems, and clearance metadata in one branded workflow so teams can curate playlists and share controlled access without losing ownership of the catalog.

## Key features

- **Library** — browse track metadata (BPM, key, mood, genre, vocals, clearance, stems)
- **Pitch playlists** — curated packs tagged for briefs (action, drama, brand, etc.)
- **Private share links** — tokenized `/share/:token` pages with configurable TTL
- **Admin console** — create track metadata through validated API routes
- **Storage adapter** — local mode for development; S3-shaped interface for production
- **Ops baseline** — Docker, health check, security headers, GitHub Actions CI, Playwright smoke tests

## Tech stack

| Layer | Choice |
| --- | --- |
| App | Next.js 16 (App Router), React 19, TypeScript |
| UI | Tailwind CSS 4 |
| Validation | Zod |
| Storage | Local adapter (default) / AWS S3 target |
| Optional data | Supabase client wired when env is present |
| Runtime | Node 20, Docker multi-stage image |
| Quality | ESLint, Playwright smoke tests, GitHub Actions |

## Architecture

```mermaid
flowchart LR
  Browser --> NextApp["Next.js App Router"]
  NextApp --> Pages["UI: Library / Playlists / Admin / Share"]
  NextApp --> API["Route Handlers"]
  API --> Store["JSON file store"]
  API --> Storage["Storage adapter"]
  Storage --> Local["Local uploads"]
  Storage --> S3["S3 presign stub"]
  API --> Share["Tokenized share links"]
```

Local development uses an on-disk JSON store under `data/` and `STORAGE_PROVIDER=local`. Switching to S3 is an adapter swap once AWS credentials and bucket policy are in place.

## Screenshots

### Home

![Sync Portal home](docs/screenshots/home.png)

### Library

![Track library](docs/screenshots/library.png)

### Playlists

![Pitch playlists](docs/screenshots/playlists.png)

### Admin

![Admin upload console](docs/screenshots/admin.png)

## Quick start

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Docker

```bash
cp .env.example .env
docker compose up --build
```

- App: [http://localhost:3000](http://localhost:3000)
- Health: [http://localhost:3000/api/health](http://localhost:3000/api/health)

## Usage

| Route | Purpose |
| --- | --- |
| `/` | Product home |
| `/library` | Browse catalog tracks |
| `/playlists` | View playlists and generate private links |
| `/admin` | Create track metadata |
| `/share/:token` | External playlist share page |

### API

| Method | Path | Notes |
| --- | --- | --- |
| `GET` | `/api/health` | Liveness / config sanity |
| `GET`/`POST` | `/api/tracks` | List / create tracks |
| `GET`/`POST` | `/api/playlists` | List / create playlists |
| `POST` | `/api/playlists/:id/link` | Create expiring share link |
| `POST` | `/api/uploads/presign` | Storage adapter upload URL |

### Environment

Copy `.env.example` to `.env` (or `.env.local`). Important variables:

| Variable | Purpose |
| --- | --- |
| `BASE_URL` | Public origin used when building share URLs |
| `SIGNING_SECRET` | Secret for link signing (change for any shared deploy) |
| `LINK_TTL_HOURS` | Share-link lifetime (default `168`) |
| `STORAGE_PROVIDER` | `local` (default) or `s3` |
| `AWS_REGION` / `AWS_S3_BUCKET` / `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | Required when `STORAGE_PROVIDER=s3` |
| `NEXT_PUBLIC_SUPABASE_URL` / `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Optional Supabase client |

Regenerate screenshots (optional):

```bash
npm run dev -- --hostname 127.0.0.1 --port 4012
node scripts/capture-screenshots.mjs
```

## Tests

```bash
npm run lint
npm run build
npm run test:e2e
```

Playwright boots the app on port `3100` by default (`PLAYWRIGHT_PORT`) so it does not collide with a local `npm run dev` on `3000`.

Or run everything:

```bash
npm run check
```

## What I built / learned

- Shipped a DISCO-style sync portal end to end: App Router UI, Zod-validated APIs, tokenized share pages, and a swappable storage adapter.
- Hardened the evaluation path with Docker, security headers, a health endpoint, CI, and Playwright smoke coverage on a dedicated port.
- Kept production concerns explicit: S3 is the intended media store; local mode stays the default until AWS credentials and a real presign path are wired.

## License

MIT — see [LICENSE](LICENSE).
