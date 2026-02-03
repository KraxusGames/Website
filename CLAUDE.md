# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Kraxus is the marketing website for an independent game studio. It is a fully static React + TypeScript SPA with English/French internationalization, deployed to GitHub Pages.

## Commands

- `npm run dev` — Start Vite dev server with hot reload
- `npm run build` — Production build (also copies `dist/index.html` to `dist/404.html` for SPA routing on static hosts)
- `npm run preview` — Preview production build locally

There are no lint or test commands configured. Before pushing, run `npm run build` to verify the build succeeds, and `npm run preview` to manually smoke-test.

## Architecture

**Single-file app structure:** All routing and page components live in `src/App.tsx`. Pages (Home, Privacy, Terms, About) are defined inline, not in separate files.

**Routing:** React Router v7 with `/:lang/` prefix pattern. Only `en` and `fr` are valid language segments. The root `/` redirects to `/en`. The `LangLayout` component wraps all pages with header, nav, footer, and handles language validation.

**i18n:** `src/i18n.ts` configures i18next with a custom URL path language detector. All UI strings live in `src/locales/en.json` and `src/locales/fr.json`. Never hardcode English strings in components — always use translation keys.

**Styling:** Tailwind CSS 3 utility classes only, dark theme (slate palette on `bg-slate-950`). No custom CSS beyond Tailwind directives in `src/index.css`.

## Git Policy

- **Never add `Co-Authored-By` trailers to commit messages.** Claude must not appear as a contributor on GitHub.
- **After cloning, run:** `git config core.hooksPath .githooks` to activate the commit-msg hook that strips Co-Authored-By trailers.

## Key Conventions

- **Internationalization is mandatory.** All new UI text must be added to both `en.json` and `fr.json`. The language switcher must preserve the current route.
- **Route structure:** `/{lang}/...` — keep clean URLs, no hash routing.
- **Commit format:** `type: summary` (e.g., `feat: add legal pages`).
- **Design:** Bold, intentional UI — avoid generic/template-like layouts. Mobile-first, minimum 14px body text, sufficient contrast.
- **Content tone:** Confident, minimal, premium. Avoid clichés and filler.
- **Responsive checks:** If touching layout, verify at 375px (mobile) and 1440px (desktop).

## Deployment

GitHub Actions workflow (`.github/workflows/deploy.yml`) builds and deploys to GitHub Pages on push to `main`.
