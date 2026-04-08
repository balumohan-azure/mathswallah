# 8th Standard Math Tuition App

Interactive tuition sessions (teaching → assessment → homework) powered by **Groq**, **Supabase**, and a **React (CRA) + Express** stack. Deploy the API to **Render**; host the static client on **Render Static Sites** or **GitHub Pages**.

## Prerequisites

- **Node.js 20+** recommended (Supabase client deprecates Node 18; may avoid `fetch` issues on some networks)
- A [Groq](https://console.groq.com) API key
- A [Supabase](https://supabase.com) project: run `supabase/migrations/20260406120000_init.sql` in the SQL Editor (creates tables, RLS, and seed org/student rows). **Class flows require a working Supabase connection** and these rows for tenant routes.

## Setup

1. **Install dependencies**

   ```bash
   npm run install-all
   ```

   Or: `npm install` at repo root (for PDF extraction), `cd server && npm install`, `cd ../client && npm install`.

2. **Environment — server** (`server/.env` from `server/.env.example`)

   - The server loads `server/.env` with **override: true**, so values in the file replace empty or placeholder variables from the shell (e.g. a blank `GROQ_API_KEY` in an IDE run configuration will not block the key from `.env`).
   - `GROQ_API_KEY` — required for chat, quiz, homework generation
   - `SUPABASE_URL` — project URL (same env pattern as the badminton-tournament Express server)
   - `SUPABASE_ANON_KEY` — optional if you use service role only; badminton uses this as the primary key
   - `SUPABASE_SERVICE_ROLE_KEY` — **recommended** for this app (server-only secret; bypasses RLS so Express can insert sessions). Get it from Supabase → Settings → API.
   - `DEFAULT_ORG_ID` / `DEFAULT_STUDENT_ID` — must match seeded UUIDs in the migration

3. **Environment — client** (`client/.env.local` from `client/.env.example`)

   - `REACT_APP_API_URL` — your API origin, e.g. `http://localhost:3044` (must match the port where Express runs). **Restart `npm start` after changing `.env.local`.** If this variable is unset, Create React App forwards `/api` to the `proxy` field in `client/package.json` — keep that port in sync with your server or always set `REACT_APP_API_URL`.
   - Optional: `REACT_APP_DEFAULT_ORG_ID` and `REACT_APP_DEFAULT_STUDENT_ID` (same as server defaults)

4. **Chapter content**

   - Placeholder JSON lives under `content/chapters/`. To extract text from your PDFs (e.g. `hemh101.pdf`–`hemh113.pdf`):

     ```bash
     export PDF_DIR=/path/to/hemh1dd
     npm run extract-pdfs
     ```

   - Answer-key PDFs (`hemh1an`, `hemh1ps`) are **not** used by the extractor script.

## Run locally

```bash
# Terminal 1 — use the same port as client/.env.local REACT_APP_API_URL and client/package.json "proxy"
cd server && PORT=3044 npm run dev

# Terminal 2 — restart after editing client/.env.local so REACT_APP_* are picked up
cd client && npm start
```

Open the app, pick a chapter, and start a class session.

If the UI shows API errors (e.g. about `GROQ_API_KEY`) while server logs show the key loaded, the browser is usually talking to a **different port** than your API: set `REACT_APP_API_URL` to that API’s URL, align `proxy` in `client/package.json`, and restart the React dev server.

### Supabase checklist (tenant / session errors)

1. Run the migration SQL so `organizations` and `students` contain the default UUIDs.
2. Set `SUPABASE_URL` and **`SUPABASE_SERVICE_ROLE_KEY`** in `server/.env` (service role is required for server writes with current RLS).
3. Use **Node 20+** if you see `fetch failed` or Supabase deprecation warnings.
4. Ensure your network can reach `https://<project>.ref.supabase.co` (try disabling VPN or adjusting firewall/proxy).

## Deploy on Render

1. Push this repo to GitHub (or GitLab/Bitbucket).
2. **Web Service**: connect the repo, set **Root Directory** to `server`, build `npm install`, start `npm start`. Add env vars from `server/.env.example` in the Render dashboard (use **Sync: false** secrets for keys).
3. **Static Site** (optional): root `client`, build `npm install && npm run build` with `REACT_APP_API_URL=https://<your-web-service>.onrender.com` set in the environment. Publish directory `client/build`.

## API

Versioned routes under `/api/v1`, e.g.:

- `GET /api/v1/bootstrap`
- `GET /api/v1/chapters`
- `POST /api/v1/organizations/:orgId/students/:studentId/sessions`
- `POST /api/v1/organizations/:orgId/students/:studentId/chat`
- `POST .../quiz/generate`, `POST .../quiz/submit`
- `POST .../homework/generate`, `POST .../assignments`

## License

Private / educational use. Ensure you have rights to any textbook PDFs you process.
