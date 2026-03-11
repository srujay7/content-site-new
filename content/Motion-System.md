Motion System
This document defines the motion design system used across the Content Agent website.
The goal is to create a motion style that feels premium, calm, and intelligent, similar to high-end SaaS sites such as fin.ai, Linear, and Vercel.
Animations should reinforce the idea that the system is continuously analyzing signals and optimizing the AI shelf.
Motion should never feel decorative. It should always communicate system behavior.

Motion Principles
All animations should follow four principles.
Calm
Animations should feel smooth and deliberate.
Avoid sudden or fast transitions.
Use slow easing curves and soft motion.

Systemic
Motion should suggest a living system rather than isolated UI elements.
Examples:
• signals flowing into an agent
• content transforming
• metrics updating

Minimal
Animations should be subtle.
Avoid large movements or dramatic transitions.
Small movements with depth feel more premium.

Meaningful
Animations should communicate:
• reasoning
• data flow
• content change
• business impact

Animation Categories
The site uses four primary motion patterns.

Signal Motion
Used in hero animations.
Represents data flowing into the Content Agent.
Examples of signals:
• shopper prompts
• competitor data
• PIM fields
• retailer guidelines
• brand guardrails
Behavior:
Signals drift slowly toward the central agent.
Movement should feel like particles or data packets.
Animation duration:
6–8 seconds.
Easing:
ease-in-out.

Content Transformation
Used when product content changes.
Examples:
• title rewrite
• bullet improvement
• keyword highlighting
Behavior:
Text morphs smoothly from old state to new state.
New elements briefly glow.
Animation duration:
600–900 ms.
Easing:
ease-in-out.

Metric Growth
Used to show performance improvements.
Examples:
AI visibility
Search ranking
Traffic
Conversion
Behavior:
Numbers animate upward.
Small arrow indicators appear.
Animation duration:
900–1200 ms.
Easing:
ease-out.

Section Transitions
Used when scrolling between sections.
Behavior:
Elements fade in and slide upward slightly.
Avoid large slide animations.
Movement distance:
16–32px.
Animation duration:
500–700 ms.
Easing:
ease-out.

Hero Animation Behavior
The homepage hero should feel like a living system.
Signals continuously flow into the Content Agent.
The agent processes signals and transforms content.
Metrics briefly appear showing improvement.
The animation loop should run continuously.
Loop duration:
10–14 seconds.

Cursor Interaction
The hero animation may include subtle cursor interaction.
Behavior:
Signals slightly shift toward the cursor.
Nodes highlight softly when hovered.
Movement should remain subtle.

Scroll Motion
Use scroll-based motion to reveal sections.
Examples:
feature cards
case studies
pricing tables
Recommended approach:
Intersection Observer or motion library triggers.
Animations should occur once per section, not repeatedly.

Motion Tokens
Define shared timing tokens for consistent animation.
Fast
300 ms
Used for small UI interactions.

Normal
600 ms
Used for text changes and hover effects.

Slow
900 ms
Used for content transformations.

Loop
10–14 seconds
Used for hero system animation.

Motion Libraries
Recommended tools:
Framer Motion
or
GSAP
Prefer Framer Motion for simplicity with React.

Performance Guidelines
Animations must remain lightweight.
Rules:
Avoid large WebGL scenes unless optimized.
Limit particle counts.
Prefer CSS transforms over layout changes.
Maintain 60fps animation performance.

Mobile Motion
Animations should simplify on mobile.
Rules:
Reduce particle effects.
Simplify hero animation.
Avoid heavy motion loops.
Focus on content transformations.

Motion Consistency
Every animated component should feel like part of the same system.
Signals flow.
Content adapts.
Metrics improve.
This reinforces the concept of AI Shelf Optimization.

