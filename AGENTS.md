# AGENTS.md — samualvarez

Personal portfolio and specialty coffee blog for **Ian Samuel Álvarez (Samu Alvarez)** — SCA-certified barista (Basic & Intermediate) and Business Administration student at Universidad de Antioquia (Medellín, Colombia). Built with Astro 5 based on the *Quiet Bar* template.

## Stack & Commands

- **Framework**: Astro `^5.16.3` (static output), plain CSS (`src/styles/global.css`)
- **Production container**: Multi-stage `Dockerfile` (`node:22-alpine` builder → `nginx:alpine` serving `/usr/share/nginx/html` with `nginx.conf` on port `80`)

```bash
npm install
npm run dev      # Astro dev server (--host)
npm run build    # Production build to dist/
npm run preview  # Astro preview
npm run start    # Static server via npx serve dist -l 4321
```

## Architecture & Content

- `src/data/site.json`: Single source of truth for profile metadata, contact info, certifications/skills (`menu`), languages (`transit`), photo `gallery` (`/images/gallery/...`), `press` quotes, `notices`, `seo`, `about`, and `articles` index metadata.
- `src/content.config.ts`: Defines the `articles` content collection (`src/content/articles/*.md`):
  - `mi-experiencia-certificacion-sca.md`
  - `el-arte-del-latte.md`
  - `cafe-administracion-perfecta-combinacion.md`
- `src/pages/`:
  - `index.astro` — Main portfolio landing page.
  - `sobre-mi.astro` — Full bio / about page.
  - `articles/index.astro` & `articles/[slug].astro` — Blog listing and article detail pages.
  - `404.astro` — Custom 404 page.
- `src/components/`: `Navbar`, `Header`, `InfoBar`, `Tagline`, `Menu`, `Gallery`, `Hours`, `Location`, `Press`, `Contact`, `Footer`, `ArticleCard`, `ArticleHeader`, `ArticleContent`.
- Note: Root-level `cv.md`, `hero.jpg`, `Profile.jpg`, `logo.svg`, and `gallery/` are source assets; served static assets live in `public/`.

## Deployment & Repo Status

- **Deploy**: Containerized static build (`Dockerfile` + `nginx.conf`) ready for Coolify / Docker on Hetzner Colossus. Note `astro.config.mjs` currently has an empty `defineConfig({})` (add `site` if canonical URLs or sitemap are added later).
- **GitHub remote**: `git@github.com:tekodan/samualvarez.git` (`master`).
