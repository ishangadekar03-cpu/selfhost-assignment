# linkdrop

A tiny shared reading list. Paste a link (`http://` or `https://`), say why it is worth reading. Everyone with the address sees the 20 newest links, newest first.

One Node.js process and one PostgreSQL table. No framework, one dependency (`pg`).

## Requirements

- Node.js 20 or newer
- PostgreSQL 14 or newer

## Run it locally

```bash
npm install
cp .env.example .env        # then edit PG_URL
export $(cat .env | xargs)
npm start
```

On start the app runs `db/schema.sql` against the database, which creates the `links` table if it is not there yet. If it cannot reach the database it logs the error and exits.

The app listens on port 3000 (set `PORT` to change it). Open http://localhost:3000 and drop a link.

## Configuration

| Variable | What it is |
|---|---|
| `PG_URL` | PostgreSQL connection string, e.g. `postgresql://user:password@host:5432/linkdrop` |
| `PORT` | Port to listen on (optional, default `3000`) |
| `HOST` | Interface to listen on (optional, default `0.0.0.0`, all interfaces) |

## Health check

`GET /healthz` answers `ok` once the process is up.

## Deploy on Selfhost.dev

1. In your project, add a PostgreSQL database and copy its connection string.
2. Add this repository as an app. The default Nixpacks build pack detects Node.js and runs `npm start`.
3. Set the app's port to `3000`.
4. Add one environment variable: `PG_URL` = the connection string from step 1.
5. Deploy. The log should end with `linkdrop listening on http://0.0.0.0:3000`, and the app's public address shows the form.

The app creates its own table on start, so there is nothing to run against the database by hand.
