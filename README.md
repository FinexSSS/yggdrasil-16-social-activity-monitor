# Personal Yggdrasil

Social-media activity shown as a growing 3D world tree. Connect a data source (Facebook), and the
activity becomes a tree you can explore, set in the nine realms of Norse myth.

**Live:** https://yggdrasil-16-social-activity-monito.vercel.app

## What's in it

| Page | What it does |
| --- | --- |
| `/` | The 3D tree scene (Three.js through Threlte), with realm effects, weather, milestones and a leaf progress meter |
| `/garden` | The garden of trees you have grown, with its history |
| `/shop` | A tree shop and a realm shop |
| `/control-panel` | Connected data sources (Facebook) and adding new ones |

Other parts: onboarding and goal selection, a realm journal, and per-realm visual effects for
Asgard, Midgard, Vanaheim, Alfheim, Svartalfheim, Muspelheim, Niflheim and Helheim.

## Tech stack

SvelteKit, Vite, Three.js via Threlte, Tailwind CSS, Supabase (`@supabase/supabase-js`), deployed
on Vercel. The database schema is in [`supabase/schema.sql`](supabase/schema.sql).

## Run locally

The 3D models in `static/model/` are stored with Git LFS, so install
[Git LFS](https://git-lfs.com) before cloning.

```sh
npm install
npm run dev
```

Create a `.env` file (it is git-ignored) with:

```sh
PUBLIC_SUPABASE_URL=        # from your Supabase project settings
PUBLIC_SUPABASE_ANON_KEY=   # Supabase anon key (public by design; protect data with RLS)
PUBLIC_FACEBOOK_APP_ID=     # from developers.facebook.com
```

## Scripts

- `npm run dev`: start the dev server
- `npm run build`: build for production
- `npm run preview`: preview the production build
- `npm run check`: type-check with svelte-check
