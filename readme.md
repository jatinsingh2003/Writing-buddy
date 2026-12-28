# DocSync

A Google Docs–style editor built as a full-stack YouTube tutorial. Sign in, open a letter-sized page, type with someone else in real time, and share a view-only link — all on Next.js, with no custom WebSocket server.

<p align="center">
  <img src="public/login-page.png" alt="DocSync sign-in screen with Google and email" width="920" />
</p>

<p align="center">
  <img src="public/dashboard-page.png" alt="DocSync dashboard with new document card and recent documents" width="920" />
</p>



## Run it locally

**Need:** Node.js 20+, a [Supabase](https://supabase.com) project (Postgres only), a [Liveblocks](https://liveblocks.io) secret key, and optional Google OAuth credentials.

```bash
git clone <your-fork-or-this-repo>
cd google-docs-clone
npm install
cp .env.example .env
```

Fill `.env`, then:

```bash
npx prisma migrate deploy
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Environment variables

Copy from `.env.example`. Never commit `.env`.

Do **not** turn on Google inside Supabase Auth. Google sign-in is handled entirely by Auth.js.

### Scripts

```bash
npm run dev          # Next.js dev server
npm run build        # prisma generate && next build
npm start            # production server
npx prisma migrate deploy
```

