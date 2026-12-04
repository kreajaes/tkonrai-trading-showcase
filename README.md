# T-Konrai — China Sourcing & Export-Import

![T-Konrai](public/og-image.jpg)

Corporate landing site for **T-Konrai** — a China sourcing and export-import
company. Source smarter from China: direct factory access, quality control,
and global delivery.

Live: https://tkonrai.com/

## Stack

- **Next.js 15** (App Router) + React 19 + TypeScript
- **Tailwind CSS** + `lucide-react` icons
- **next-intl** — multilingual (English, Spanish) with locale routing
- **Supabase** — contact form submissions
- `react-international-phone` for the contact form

## Development

```bash
npm install
npm run dev        # http://localhost:3000
```

## Build & run

```bash
npm run build
npm start
```

## Environment variables

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase public (anon) key |

## Project layout

- `src/app/[locale]/` — localized pages (home, blog, legal)
- `src/components/` — sections & widgets (Hero, About, CoreValues, Products,
  Blog, FAQ, Contact, CookieConsent, FloatingSocialButtons…)
- `src/i18n/` — locale routing and config
- `messages/` — translations (`en.json`, `es.json`)
- `public/` — images, video, `llms.txt`

## SEO

Metadata + Open Graph, `sitemap.ts`, `robots.ts`, `manifest.ts`, `llms.txt`,
and iterative audit reports (`seo-audit-report*.md`).

## Credits

Developed by [Kreaticx](https://kreaticx.com) · [github.com/kreajaes](https://github.com/kreajaes)
