# Project Guidelines — Shopping Cart

> **Stack:** Next.js 16.2 · React 19 · TypeScript 5 (strict) · Tailwind CSS v4 · ESLint v9
>
> These versions have breaking changes vs. common training data. Read `node_modules/next/dist/docs/` before writing any Next.js-specific code.

## Build & Dev Commands

```bash
npm run dev      # Dev server → http://localhost:3000 (Turbopack)
npm run build    # Production build
npm run start    # Serve production build
npm run lint     # ESLint v9 check (no --fix by default)
```

No test runner is configured yet.

## Architecture

### Routing — App Router only
- All routes live under `app/`. There is **no** `pages/` directory.
- New routes: create `app/<segment>/page.tsx`. Layouts: `app/<segment>/layout.tsx`.
- API routes: `app/api/<route>/route.ts` using the `Response` / `NextRequest` API (not the old `req/res` pattern).

### React Server Components (RSC)
- Every component is a **Server Component by default** — no bundle cost, direct data access.
- Add `"use client"` **only** when the component needs: browser APIs, event listeners, React hooks (`useState`, `useEffect`, etc.), or third-party client-only libraries.
- Do **not** put `"use client"` at layout level — push it down to leaf components.

### Path Alias
- `@/` maps to the project root (e.g., `@/app/components/Button`).
- **Never** use deep relative imports (`../../`). Always use `@/`.

## Styling — Tailwind CSS v4

Tailwind v4 is **CSS-first** — there is no `tailwind.config.ts`.

- Imported via `@import "tailwindcss"` in `app/globals.css`.
- Theme tokens are defined with `@theme inline { ... }` in `globals.css`.
- Do **not** create a `tailwind.config.*` file — it is not used.
- PostCSS plugin: `@tailwindcss/postcss` (configured in `postcss.config.mjs`).

### Current theme tokens (from `globals.css`)
```css
--color-background  /* maps to --background: #fff / #0a0a0a dark */
--color-foreground  /* maps to --foreground: #171717 / #ededed dark */
--font-sans         /* Geist Sans via CSS variable --font-geist-sans */
--font-mono         /* Geist Mono via CSS variable --font-geist-mono */
```

Dark mode is driven by `@media (prefers-color-scheme: dark)` — **not** a `.dark` class toggle.

### Existing utility patterns (from `app/page.tsx`)
- Layout: `flex flex-col`, `items-center justify-center`, `gap-*`
- Sizing: `h-12`, `w-full`, `max-w-3xl`, `md:w-[158px]`
- Rounded buttons: `rounded-full`
- Dark mode variants: `dark:bg-black`, `dark:text-zinc-50`, `dark:invert`

## TypeScript

- `"strict": true` — all strict checks enabled.
- `"moduleResolution": "bundler"` — use bare specifiers; do not add `.js` extensions to local imports.
- `"isolatedModules": true` — each file must be independently compilable; avoid `const enum`.
- `"noEmit": true` — TypeScript only type-checks; Next.js handles compilation.

## ESLint — v9 Flat Config

- Config: `eslint.config.mjs` (flat config format).
- Rules: `eslint-config-next/core-web-vitals` + `eslint-config-next/typescript`.
- **Do not** create `.eslintrc`, `.eslintrc.json`, or `.eslintrc.js` — they are ignored in ESLint v9.

## Fonts

Loaded via `next/font/google` in `app/layout.tsx`, zero layout shift guaranteed:

| Font | CSS Variable |
|------|-------------|
| Geist Sans | `--font-geist-sans` → `var(--font-sans)` in Tailwind |
| Geist Mono | `--font-geist-mono` → `var(--font-mono)` in Tailwind |

Applied on `<html>` via className variables; `font-sans` and `font-mono` Tailwind utilities resolve to these.

## Key Files

| File | Purpose |
|------|---------|
| `app/layout.tsx` | Root layout — fonts, metadata, `<html>/<body>` shell |
| `app/page.tsx` | Home page (Server Component) |
| `app/globals.css` | Tailwind v4 import + `@theme` tokens + dark mode |
| `next.config.ts` | Next.js config (default/empty — safe to extend) |
| `postcss.config.mjs` | PostCSS with `@tailwindcss/postcss` plugin |
| `eslint.config.mjs` | ESLint v9 flat config |
| `tsconfig.json` | TypeScript with strict mode + `@/` alias |

## Images & Static Assets

- Use `next/image` (`<Image />`) for all images — never bare `<img>` tags.
- Static files go in `public/`. Reference them as `/filename.ext` (no `public/` prefix).
- Current assets: `next.svg`, `vercel.svg`, `globe.svg`, `file.svg`, `window.svg`.

## Env Variables

- `.env*` files are gitignored — never commit secrets.
- Client-accessible vars must be prefixed `NEXT_PUBLIC_`.
- Server-only vars (no prefix) are available in Server Components and API routes only.
