# Gassa's Blog

Personal blog of Gassa Yan, restarting in 2027.
Live at [blog.gassayy.com](https://blog.gassayy.com/).

Built with [Astro](https://astro.build) (Astro Cactus theme), deployed as static
assets via Cloudflare (`wrangler.toml`).

## Develop

```sh
pnpm install
pnpm dev      # local dev server
pnpm build    # production build to dist/ (+ pagefind search index)
pnpm check    # astro check
```

## Writing

- Posts: `src/content/post/<slug>.md` (or `<slug>/index.md` with co-located images)
- Notes: `src/content/note/<slug>.md`
- Tag pages: optional overrides in `src/content/tag/<tag>.md`

Post frontmatter:

```yaml
---
title: "Post title"          # max 60 chars
description: "One-liner"
publishDate: "01 Jan 2027"
tags: ["example"]
draft: true                  # remove / set false to publish
# pinned: true
# updatedDate: "02 Jan 2027"
# coverImage: { src: "./cover.png", alt: "..." }
---
```

Site-wide settings (title, author, URL, menu) live in `src/site.config.ts`.
