# ApexFit — Fitness App Landing Page

> "Train Like You Mean It."

An energetic, dark-mode landing page for a fictional fitness app — workout previews, progress-tracking demo, trainer profiles, and subscription CTAs. Built with Astro and deployed to Cloudflare Workers.

## Stack
- **Astro 7** (static output via `@astrojs/cloudflare`)
- **Cloudflare Workers** (static assets hosting)
- Zero external runtime deps — system fonts, inline SVG, CSS gradients only.

## Develop
```bash
bun install
bun run dev      # http://localhost:4321
bun run build    # outputs to dist/
bunx wrangler deploy
```

## Live
- URL: https://apexfit-landing-2026-07-28.mathew.workers.dev
- Worker name: `apexfit-landing-2026-07-28` (timestamped to keep the URL unique)

## Sections
1. Sticky nav with blurred translucent bar
2. Hero — gradient headline, floating stats
3. Workout preview cards (6 workouts, intensity meters)
4. Progress-tracking demo (animated SVG ring, bar chart, stat tiles)
5. Trainer profiles (4 coaches, gradient avatars)
6. Subscription pricing (3 tiers, "Most Popular" highlighted)
7. Footer

Built 2026-07-28.
