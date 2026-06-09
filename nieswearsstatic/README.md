# Nie's Wears

Storefront for Nie's Wears — Nigerian handcrafted leather goods (Lagos).

Self-contained single-page app: the full product catalogue is bundled into
the build, so the site runs entirely on Vercel with no backend. Orders are
placed directly with Nie by email or WhatsApp.

## Develop
```
npm install
npm run dev
```

## Build
```
npm run build
```
Output is in `dist/`. Deploys to Vercel as a static site (SPA rewrite in `vercel.json`).
