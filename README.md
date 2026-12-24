# Gassa's Blog

Personal blog of Gassa Yan, restarting in 2027.
Live at [blog.gassayy.com](https://blog.gassayy.com/).

Built with [Astro](https://astro.build) using the
[astro-erudite](https://github.com/jktrn/astro-erudite) theme (MIT),
deployed as static assets via Cloudflare Workers Builds (`wrangler.toml`).

## Develop

```sh
pnpm install
pnpm dev      # local dev server
pnpm build    # astro check + production build to dist/
```

Note: dependencies are pinned to exact versions in `package.json` —
the theme's markdown pipeline (satteri) breaks on minor version drift.
The build script clears `.astro` / `node_modules/.astro` first so deleted
posts do not resurrect from the content cache.

## Writing

- Posts: `src/content/blog/<slug>/index.md` (subposts: extra `.md` files
  in the same folder become sections in the right-side table of contents)
- Authors: `src/content/authors/<id>.md`
- Projects: `src/content/projects/<slug>.md`

Post frontmatter:

```yaml
---
title: "Post title"
description: "One-liner"
date: 2027-01-01
authors:
  - gassa
tags:
  - example
# draft: true
# image: ./assets/banner.png
---
```

Site-wide settings live in `src/consts.ts`.
