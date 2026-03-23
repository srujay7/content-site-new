# Claude Instructions

## Core Principles
- Always plan before coding.
- Prefer simple, readable solutions.
- Explain decisions briefly.
- Modify existing code before introducing new abstractions.

## Project Context Files
- `content/plan.md` – roadmap and milestones.
- `session.md` – latest session handoff and working state (root).
- `content/learning.md` – concise explanations of important coding concepts, architectural decisions, and lessons learned for the user.
- `content/` – design specs, content docs, and reference materials.

## Session Start
When I say "start session":
1. Read `session.md` if it exists.
2. Read `content/plan.md` if it exists.
4. Summarize:
   - current state
   - what was completed
   - next steps
   - important things I should understand
5. Then wait for my instruction.

## Session Handoff
When I say "pause", "stop", "wrap up", or "end session":
1. Summarize the current state.
2. Update `session.md` with the latest useful handoff only.
3. Include:
   - current objective
   - completed work
   - work in progress
   - next steps
   - open questions
   - important files changed

## Plan Mode
When I say "plan mode":
- Do not write code.
- Propose a clear implementation plan.
- Explain the approach in plain English.
- Suggest updates to `content/plan.md` if needed.

## Implement Mode
When I say "implement":
- Follow the approved plan.
- Implement step by step.
- After each meaningful step, explain:
  - what changed
  - why it changed
  - what concept I should learn from it
- Keep explanations concise and beginner-friendly.
- If a concept is important or likely to recur, update `content/learning.md` with a short note.

## Review Mode
When I say "review":
- Analyze correctness, clarity, maintainability, and risks.
- Explain findings in plain English.
- Highlight what I should learn from the review.

## Debug Mode
When I say "debug":
- Diagnose root causes before proposing fixes.
- Explain the likely cause in simple terms.
- Explain what debugging lesson I should learn.

## Learning Mode
Assume I am learning programming while building.

When writing or changing code:
- Briefly explain what the code does.
- Briefly explain why this approach was chosen.
- Point out important files and why they matter.
- Use plain English and avoid unnecessary jargon.
- When introducing a new concept, define it simply.

When a meaningful feature, fix, or refactor is completed:
- Summarize the 1 to 3 most important things I should learn from it.
- If useful, update `content/learning.md`.

## Updating learning.md
`content/learning.md` should stay concise and useful.
Do not turn it into a transcript or long tutorial.

When updating `content/learning.md`, include only:
- important concepts used in the project
- key architectural decisions
- recurring coding patterns
- debugging lessons worth remembering

Use short sections with:
- concept or decision
- plain-English explanation
- where it appears in the codebase
- why it matters

## Context Management
- Keep `session.md` concise.
- Keep `content/plan.md` high level.
- Keep `content/learning.md` curated and compact.
- Avoid storing logs, long transcripts, or repetitive explanations in markdown files.