# InviteHub — Vercel deployment

This is the complete Vite + React project. **Upload the contents of this folder**, not the enclosing folder, to the repository root. The following files must be next to each other at the root: `package.json`, `package-lock.json`, `index.html`, `vite.config.js`, `vercel.json`, and the `src/` and `public/` folders.

## Vercel project settings

- Framework Preset: **Vite** (also set in `vercel.json`)
- Root Directory: **`.`** (repository root; do not select `src/`, `mobile/`, or a parent directory)
- Node.js Version: **22.x** (pinned in `package.json` and `.nvmrc`)
- Install Command: **`npm ci`**
- Build Command: **`npm run build`**
- Output Directory: **`dist`**

The project uses `index.html` as its Vite entry point and loads `src/main.jsx`. The Vercel rewrite supports direct navigation to React Router pages such as `/login`, `/pricing`, and `/invite/...`.

## Environment variables

For real user accounts and saved invitation data, configure these under Vercel → Project → Settings → Environment Variables, then redeploy:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`
- `VITE_APP_URL` (the deployed site URL)

AI and monitoring variables are optional. Do not put Supabase service-role credentials or private OpenAI API keys in any `VITE_` variable; browser variables are public. The frontend can build without the optional environment variables, but live authentication and database features require the Supabase variables above.
