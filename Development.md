How to run hdpantry from the source code – for trying out changes or contributing.

## What you need

- [Node.js](https://nodejs.org) 24 (the version the Docker image uses)
- Git

## Run it locally

```bash
git clone https://github.com/dvnkln/hdpantry.git
cd hdpantry
npm install
cp .env.example .env
```

Put a random `SECRET` into `.env` (`openssl rand -hex 32`); `ORIGIN` is not needed for the development server. Then start it:

```bash
npm run dev
```

- Open <http://localhost:5173>. Changes to the code show up right away.
- The database is stored in the `data` folder inside the project; that folder is never committed.

## Useful commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server with live reload |
| `npm run check` | Type check |
| `npm test` | Automatic tests (each test file gets its own empty database; no request leaves your machine) |
| `npm run format` | Format the code with Prettier (`npm run lint` only checks) |
| `npm run build` then `node --env-file=.env start.js` | Build and run the production version (port 3000; needs `ORIGIN=http://localhost:3000` in `.env`) |
| `npm run db:generate` | Create a new database migration after changing the schema |

GitHub runs `check`, `lint` and `test` on every push and pull request.

## Build the Docker image from source

```bash
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build
```

- This builds the image from your working copy and starts it as `hdpantry-test` on port 3001, with its own data volume.
- `ORIGIN` in `.env` has to name the address you open it with.

## How the project is built

SvelteKit (Node adapter, Svelte 5), TypeScript, Drizzle ORM with SQLite (`better-sqlite3`) and Tailwind CSS.

- **Nothing from other servers:** no scripts, fonts or images from elsewhere, everything is bundled. The server only sends requests for notification targets the user set up (see [[Privacy and security]]).
- **Database changes** through migrations in `drizzle/` – they run automatically on start. From the first release on, only new migrations that keep existing data.
- **Texts** shown in the app live in `src/lib/i18n/en.ts` and `de.ts`; both files need the same entries.
- **Server-only code** lives in `src/lib/server/`.

Found a bug or have an idea? Open an [issue](https://github.com/dvnkln/hdpantry/issues).
