# Project Guidelines — Shopping Cart (Next.js 16)

<!-- BEGIN:nextjs-agent-rules -->
> **Warning:** Next.js 16 + React 19 may differ significantly from your training data.
> Before writing any code, read the relevant guide in `node_modules/next/dist/docs/`.
> Heed deprecation notices found there.
<!-- END:nextjs-agent-rules -->

## Build & Test

```bash
npm run dev      # Start dev server at http://localhost:3000
npm run build    # Production build
npm run lint     # ESLint v9 check
```

## Architecture

- **App Router only** — all routes live under `app/`. No `pages/` directory.
- **Server Components by default** — add `"use client"` only when you need interactivity, browser APIs, or React hooks.
- **Path alias** — always use `@/` (maps to project root), never relative `../../` imports.

## Conventions

### Tailwind CSS v4
This project uses **Tailwind v4** — there is no `tailwind.config.ts`. Configuration is CSS-first via `app/globals.css` using `@theme` and `@layer`. Do not create a `tailwind.config.*` file.

### ESLint v9 Flat Config
Config lives in `eslint.config.mjs`. Do **not** create `.eslintrc.*` files — they are ignored in ESLint v9.

### TypeScript
- Strict mode is enabled (`"strict": true` in `tsconfig.json`).
- Module resolution: `"bundler"` — use bare specifiers and `@/` alias.

### Fonts
Geist Sans and Geist Mono are loaded via `next/font/google` in `app/layout.tsx` and exposed as CSS variables `--font-geist-sans` / `--font-geist-mono`.

## Key Files

| File | Purpose |
|------|---------|
| `app/layout.tsx` | Root layout — fonts, metadata, global HTML structure |
| `app/globals.css` | Tailwind v4 theme + global styles |
| `next.config.ts` | Next.js config (currently default) |
| `eslint.config.mjs` | ESLint v9 flat config |
