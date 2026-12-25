# Gassa's Blog

Personal blog at blog.gassayy.com. Astro 7 with the astro-erudite theme,
deployed as static assets through Cloudflare Workers Builds.
See README.md for the post frontmatter template.

## Commands
- `pnpm dev`: local server
- `pnpm build`: type check and production build; run before calling a change done
- `pnpm format`: format with Biome
- Use pnpm only, never npm or yarn

## Gotchas
- Dependencies are pinned to exact versions. Don't upgrade them or add `^`/`~`
  unless asked: the satteri markdown pipeline breaks on minor version drift.
- Keep the cache clearing in the build script, or deleted posts reappear.

## Content
- Posts: `src/content/blog/<slug>/index.md`, with kebab-case slugs
- Extra `.md` files in a post's folder become subposts
- Site-wide settings: `src/consts.ts`
- Set `draft: true` on new posts; only I remove it

## Writing style
- When editing, fix grammar and clarity but keep my voice
- Never invent personal experiences, numbers or quotes; ask me instead

## Git
- Conventional commits (`feat:`, `fix:`, `post:`), one logical change per commit
- Don't commit or push unless asked
