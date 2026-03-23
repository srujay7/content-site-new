# Session Handoff

## Current Objective
Hero version switcher — allow toggling between v1 and v2 hero animations via query parameter.

## Completed Work
- Copied `components/hero/` to `components/hero-v1/` and restored original v1 hero code (brain network diagram with AllyBrainFrame, 6 ContextModuleCards, ConnectorPulse connectors, 9-step animation cycle)
- Edited `app/page.tsx` to conditionally render hero based on `?hero=v1` query parameter using Next.js 15 async `searchParams`
- Removed v2-only files (MomentDial.tsx, PDPViewport.tsx) from `hero-v1/`
- Created `.gitignore`, initialized git repo, and pushed to GitHub: https://github.com/himanshuj18/content-site (private)

## Work in Progress
None.

## Next Steps
- Verify both hero versions render correctly at `/` (v2) and `/?hero=v1` (v1)
- Continue iterating on v2 hero animation
- If v2 needs different data/hooks, create new files rather than modifying shared ones (to avoid breaking v1)

## Open Questions
- None currently.

## Important Files Changed
- `content-agent-site/app/page.tsx` — added v1 import, async searchParams, conditional hero render
- `content-agent-site/components/hero-v1/HeroSection.tsx` — restored original v1 (3-layer: grid + animation + copy overlay)
- `content-agent-site/components/hero-v1/HeroAnimation.tsx` — restored original v1 (brain network layout using `useHeroAnimation` hook)
- `content-agent-site/components/hero-v1/HeroCopy.tsx` — restored original v1 (bottom-anchored text overlay)
- `.gitignore` — created
