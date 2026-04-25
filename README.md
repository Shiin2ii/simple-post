# Simple Blog

A blog application built with Next.js and Supabase. It includes email and GitHub authentication, public posts, comments, a personal dashboard, and an admin area for managing content.

## Stack

- Next.js 16
- React 19
- Supabase Auth + Database
- Tailwind CSS 4
- TypeScript

## Features

- Public blog homepage and post detail pages
- Email/password and GitHub sign-in
- User dashboard
- Markdown post editor
- Comments on posts
- Admin pages for posts, categories, comments, and users
- Seed script for local demo data

## Quick Start

1. Install dependencies:

	```bash
	npm install
	```

2. Create your local environment file from the template:

	```bash
	copy .env.example .env.local
	```

3. Fill in the values in `.env.local`.

4. Start the development server:

	```bash
	npm run dev
	```

5. Open `http://localhost:3000`.

## Environment Variables

The app expects these variables:

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
NEXT_PUBLIC_SITE_URL=http://localhost:3000
SUPABASE_SERVICE_ROLE_KEY=
```

Notes:

- `SUPABASE_SERVICE_ROLE_KEY` is only needed for the seed script.
- Do not commit `.env.local`.
- `.env.example` is safe to commit because it contains placeholders only.

## Useful Commands

```bash
npm run dev
npm run lint
npm run build
npm run seed
```

## Database Setup

- Run `supabase/schema.sql` to create the base schema.
- If you are using the admin features, also apply `supabase/admin_schema_update.sql`.

More detailed onboarding steps are in `SETUP_GUIDE.md`.

## GitHub Checklist

Before pushing this repository publicly:

- Keep `.env.local` out of git.
- Make sure real Supabase keys are only in local or hosting environment settings.
- Review any seeded demo credentials before sharing the repo with others.
- Verify the app starts with `npm run dev` and passes `npm run lint`.
