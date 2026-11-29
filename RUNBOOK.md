# linkdrop, Part 1: what's broken, and how to fix it while you deploy

There are seven real bugs. Each one has its own patch in `patches/`, in the order you'll hit them on Selfhost.dev, plus an eighth patch that adds deploy steps to the README. `linkdrop-fixed/` is the end state, for reference. Every patch was tested against PostgreSQL 16 here. See "Tested" at the bottom.

**Important:** Selfhost.dev grades against its own record of your deploys and logs. Deploy the **unmodified** fork first. Apply each patch only **after** you've seen its problem on the platform. In your write-up, use the log lines and pages Selfhost.dev actually shows you. The "you should see" lines below are what the code printed when I ran it here. If the platform shows something different, use what the platform showed.

---

## Setup (do this once)

1. Start your build log now: one line per action, with the time.
2. Fork linkdrop from the link in the email, then:
   ```bash
   git clone https://github.com/<you>/linkdrop.git && cd linkdrop
   ```
3. In console.selfhost.dev: create one project on the **smallest** server size.
4. Add a **PostgreSQL** database to the project. Copy its connection string.
5. Add an app from your fork (Nixpacks, the default). Set the port to **3000**, because that's what the README says. Add an env var `PG_URL` = the connection string.
6. Deploy the fork **as it is**.

## Applying a patch

```bash
git am /path/to/patches/0001-*.patch
git commit --amend --no-edit --reset-author   # you become the author; the Co-Authored-By: Claude line stays
git push                                      # auto-deploy picks it up (or press Deploy)
```

Then record in your build log what the new deploy shows, and move to the next problem.

---

## The problems

### 1. Public address never answers → `0001`
- **You should see:** an error page at the public address instead of the form (screenshot it). The runtime log says `linkdrop listening on http://localhost:8080`.
- **Cause:** `config.js` defaults `HOST` to `localhost`. In a container, only the container itself can reach localhost, so the platform's router can't.
- **Fix:** default `HOST` to `0.0.0.0`.

### 2. Still doesn't answer → `0002`
- **You should see:** the same error page. The log now says `listening on http://0.0.0.0:8080`, but the console port is 3000.
- **Cause:** the port is hard-coded to `8080` while the README says `3000`. The code also ignores `PORT`, which selfhost.dev describes as "the port your container listens on, mapped to the public URL for you" (on /deploy/docker/).
- **Fix:** `port: Number(process.env.PORT) || 3000`.

### 3. "Something went wrong." → `0003`
- **You should see:** the page shows `Something went wrong.` and the log shows `Error: connect ECONNREFUSED 127.0.0.1:5432`. Note that `/healthz` still says `ok`.
- **Cause:** `config.js` reads `DATABASE_URL`, but the README and `.env.example` say `PG_URL`. With `DATABASE_URL` unset, `pg` silently falls back to `localhost:5432`, which is the app's own container.
- **Fix:** read `PG_URL`.
- **⚠ Check first:** open the app's env vars after you add the database. If Selfhost.dev already put a `DATABASE_URL` there itself, you won't see this error. In that case, don't apply 0003. The right fix is then to change the README and `.env.example` to `DATABASE_URL`. Tell me and I'll swap the patch.

### 4. Still "Something went wrong." → `0004`
- **You should see:** `error: relation "links" does not exist` (code `42P01`).
- **Cause:** the author created the table once by hand with `psql -f db/schema.sql`. Nothing does that on a fresh project database.
- **Worth trying first and logging if it fails:** selfhost.dev says its SQL editor is read-only ("Run read-only SQL from the browser", /databases/postgres/), so you can't create the table there.
- **Fix:** run `db/schema.sql` at startup, before listening. It's `CREATE TABLE IF NOT EXISTS`, so running it on every boot is safe. If the database can't be reached, the app exits, so the deploy fails loudly instead of serving 500s.

### 5. New links stop appearing after the 20th → `0005`
- **How to see it:** add 21 links, then reload. Link 21 is saved but never shows.
  ```bash
  for i in $(seq 1 21); do curl -s -o /dev/null -X POST \
    --data-urlencode "url=https://example.com/order-test-$i" \
    --data-urlencode "note=ordering test $i" https://<your-linkdrop-address>/links; done
  ```
- **Cause:** `ORDER BY created_at` is ascending, so the page shows the 20 *oldest* links. The README says newest first.
- **Fix:** `ORDER BY created_at DESC, id DESC`. The `id` breaks ties so the order stays stable.

### 6. Whatever people type is treated as HTML → `0006`
- **How to see it:** drop a link with the note `<b>bold?</b> Tom & Jerry`. The note renders in bold. Screenshot it. (Don't put a `<script>` on the live app. The bold tag proves the point.)
- **Cause:** `render()` pastes `url` and `note` into the HTML without escaping. A note with `</ol>` breaks the page, a `<script>` runs for every visitor, and a `"` in a URL cuts the link short.
- **Fix:** escape `& < > " '` before rendering.

### 7. `javascript:` links are accepted → `0007`
- **How to see it:**
  ```bash
  curl -i -X POST --data-urlencode 'url=javascript:alert(1)' --data-urlencode 'note=scheme test' https://<your-linkdrop-address>/links
  ```
  This returns `303`, and the entry shows up as a clickable link. Escaping doesn't help, because the browser runs a `javascript:` href on linkdrop's own origin. The form's `type="url"` accepts any scheme, and curl skips the form entirely.
- **Fix:** the server rejects anything that isn't `http(s)` with `400 A link needs to start with http:// or https://.` Your earlier test row stays in the database, but now shows as plain text, not a link.

### 8. README → `0008`
Adds a "Deploy on Selfhost.dev" section. **Edit the wording so it matches the buttons you actually clicked.**

---

## Looks odd, but fine (left alone on purpose)
- **`/healthz` doesn't touch the database.** The README says it answers "once the process is up". A database blip shouldn't get the app killed.
- **`CREATE TABLE IF NOT EXISTS`** is what makes running the schema on every start safe.
- **Pool `max: 5`:** 30 parallel posts and 50 parallel page loads all succeeded here.
- **The 10,000-byte body cap**, the **303 after POST** (so a refresh doesn't re-post), **times in UTC**, and the **exact match on `/`** are all deliberate or harmless.
- **`package-lock.json` pins `pg` 8.23.1.** `npm ci` installs it cleanly.
- **`export $(cat .env | xargs)`** in the README is crude, but works for these values.

## Watch for (not fixed, because you haven't seen it)
- No `pool.on('error')` handler. If the database restarts while the app holds an idle connection, Node crashes with `Connection terminated unexpectedly`. The platform should restart it. If that line shows up in your logs, it's a one-line fix. Tell me and I'll write the patch.

## Tested (locally, Node 22 + PostgreSQL 16)
- The original reproduces bugs 1–7 exactly as described above.
- After all patches: reachable from a non-loopback address on 3000. The table is created on first boot, and a restart is a no-op. With the database unreachable at boot, the app logs `Could not apply db/schema.sql` and exits.
- 60 parallel posts all saved, 300 parallel page loads returned 200, and the page shows exactly the newest 20, in order.
- HTML in notes is escaped. `javascript:`, `hello` and empty URLs get 400. Unicode notes and URLs round-trip. SIGTERM shuts down cleanly.
