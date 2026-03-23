# Learning Notes

## Next.js 15 Async searchParams
- In Next.js 15, `searchParams` in page components is a `Promise` — you must `await` it.
- The page function must be `async` to use `await`.
- Type: `Promise<{ [key: string]: string | string[] | undefined }>`.
- Where: `content-agent-site/app/page.tsx`
- Why: Used for the `?hero=v1` query parameter to switch hero versions.

## Component Versioning via Folder Copy
- To preserve a working version of a component while iterating on a new one, copy the entire folder (e.g., `hero/` → `hero-v1/`).
- Relative imports (`./`) resolve within each folder automatically — no changes needed.
- Shared dependencies (`@/data/`, `@/hooks/`, `@/lib/`) stay in one place and are used by both versions.
- Where: `components/hero/` (v2) and `components/hero-v1/` (v1)
- Why: Lets you A/B test or roll back without losing work.

## "use client" Directive
- Next.js components are server components by default. Adding `"use client"` at the top makes them client components.
- Required when using React hooks (`useState`, `useEffect`), browser APIs, or animation libraries like Framer Motion.
- Where: All hero components, hook files.
- Why: Hero animations rely on client-side state and DOM interactions.

## Project Structure
- `content/` — project docs, specs, content copy (not code).
- `content-agent-site/` — the actual Next.js app.
- `CLAUDE.md` — at root so Claude Code auto-loads it every session.
- `session.md` — at root for quick session handoff access.
