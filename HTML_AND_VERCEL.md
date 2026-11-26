# InviteHub — HTML/Vercel deployment

This project is delivered as a Vite static-site application. `index.html` is the HTML entry point; Vite converts the existing page components, styles, and interaction code into deployable HTML, CSS, and JavaScript assets in `dist/`.

The original UI and application behavior are preserved. The interactive features (routing, login, invitation editor, RSVP, upload, and AI controls) require JavaScript, so removing JavaScript or replacing the React components with static markup would remove functionality and change behavior.

## Vercel settings

- Framework preset: Vite
- Root directory: `.`
- Node.js: 22.x
- Install command: `npm ci`
- Build command: `npm run build`
- Output directory: `dist`

`vercel.json` already contains the SPA rewrite so direct links such as `/invite/example` resolve to the app.

## Important production setting

Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in Vercel → Project → Settings → Environment Variables for the environments where real accounts, invitations, RSVPs, and stored images must work. Use the values from your own Supabase project. Never put a Supabase service-role key in frontend variables.

## Local commands

```bash
npm ci
npm run dev
npm run build
npm run preview
```
