@README.md

The README above covers the stack, commands, content layout and frontmatter.
Keep project facts there; this file is only for rules Claude should follow.

## Working rules
- Use pnpm only, never npm or yarn
- Run `pnpm build` before calling a change done
- Don't upgrade dependencies or loosen their pinned versions unless asked
- Don't remove the cache clearing from the build script

## Writing
- Use kebab-case slugs
- Set `draft: true` on new posts; only I remove it
- When editing, fix grammar and clarity but keep my voice
- Never invent personal experiences, numbers or quotes; ask me instead

## Git
- Conventional commits (`feat:`, `fix:`, `post:`), one logical change per commit
- Don't commit or push unless asked
