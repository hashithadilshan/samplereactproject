# Railway + Postgres + React Sample App

Same todo-list app as before, but the frontend is now built with **React (via Vite)**
instead of plain HTML. The backend (Express + Postgres) is unchanged.

## How it fits together

- `client/` — a Vite + React app. `npm run build` compiles it into `client/dist/`
  (static HTML/JS/CSS).
- `server.js` — Express serves the API (`/api/todos`) **and** serves the built
  React files from `client/dist/` as static content. One process, one Railway
  service — no separate frontend deployment needed.
- Root `package.json` has a `build` script that installs and builds the client,
  and a `postinstall` hook so it happens automatically after `npm install`.

## 1. Local development

Two options:

**A. Run backend + frontend together (closest to production):**
```bash
npm install        # installs root deps AND builds client/dist via postinstall
npm start           # serves everything on http://localhost:3000
```

**B. Run with hot-reload for frontend dev (two terminals):**
```bash
# Terminal 1 - backend
npm install
node server.js       # runs on :3000

# Terminal 2 - frontend with hot reload
cd client
npm install
npm run dev           # runs on :5173, proxies /api to :3000
```

You'll need a local Postgres instance (or a `DATABASE_URL` pointing to one) for
the backend to start — see `.env.example`.

## 2. Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

## 3. Deploy on Railway

1. **New Project → Deploy from GitHub repo** → select your repo.
2. Railway detects Node.js and runs `npm install`, which triggers the
   `postinstall` script that builds the React app, then runs `npm start`.
   No extra build configuration needed.
3. **+ New → Database → Add PostgreSQL** in the same project.
4. On your app service → **Variables** → **New Variable** → **Add Reference**
   → select the Postgres service → `DATABASE_URL`. This links the database
   to your app.
5. Under **Settings → Networking**, generate a public domain if you don't
   have one yet. Make sure the target port matches what your app logs show
   (Railway sets `PORT` itself — check your deploy logs for the actual
   value, e.g. "Server running on port 8080", and make sure Networking is
   pointed at that same port).
6. Visit your `*.up.railway.app` domain — you should see the React todo app.
   Check `/api/health` to confirm the database connected.

## Things worth knowing

- **One service, not two.** Because Express serves the built React files
  directly, you don't need a separate Railway service for the frontend —
  simpler to deploy and debug than splitting frontend/backend into two
  services.
- **The `postinstall` hook does the React build.** If you ever see the app
  running but showing old/blank content, it usually means the build step
  didn't run — check your deploy logs for the `vite build` output.
- **`client/dist/` is gitignored** — it's generated on every deploy, not
  committed. Don't be surprised it's missing locally until you run a build.
- **API routes vs. React routes:** any request to `/api/*` is handled by
  Express directly; everything else falls through to `index.html` so
  React can handle client-side routing if you add any later.
