# Mindloop Next.js demo

The original template files and attribution are unchanged. This package adds a Next.js App Router shell, Tailwind CSS theme mappings, and the dependencies imported by the template.

## Local development

```sh
npm install
npm run dev
```

## Vercel

Framework: Next.js. Root: repository root. Node.js: 22.x. Install: `npm install`. Build: `npm run build`. Production branch: `main`.

## Media and functionality

The template references remote videos in `hero.tsx`, `mission.tsx`, `solution.tsx`, and `cta.tsx`. No source video binaries were included in the supplied archive. If remote URLs fail, add replacement media under `public/media` and update the corresponding constants. The CTA uses HLS, while the other three use MP4. The subscription form is a UI demo; it does not submit to a backend.
