Alternate Hero Animation Spec
“AI Shelf Control System”
This document defines an alternate homepage hero animation for the Content Agent website.
The goal of this animation is to visualize how Content Agent continuously analyzes signals across the retail ecosystem and dynamically optimizes product content.
The animation should feel intelligent, alive, and system-driven, similar to the experience on fin.ai.
Unlike a chatbot interaction, this animation represents a living optimization system.
The animation should communicate four ideas clearly:
• intelligence (AI reasoning)
• context (retailer + brand rules)
• action (content transformation)
• outcomes (performance impact)
This hero is an alternate option to the main hero defined in:
hero-story.md
hero-animation-spec.md
Claude should evaluate both hero concepts and implement the one that communicates the product most clearly.

Hero Copy
Headline
Win the AI Shelf
Subheadline
Content Agent continuously analyzes shopper intent, retailer rules, and brand guidelines to optimize product content across retailers and AI answers.
Primary CTA
Get your AI Visibility Report
Secondary CTA
See Content Agent in action

Visual System Concept
The animation should resemble a living control system for retail content.
At the center is a Content Agent node that receives signals from multiple sources.
Signals are processed using contextual rules, and the agent then executes product content improvements.
The animation runs continuously in a loop.

Layout Structure
The animation consists of four layers:
Signal Inputs
Context Engine (Reasoning)
Content Execution
Impact Metrics

Layer 1 — Signal Inputs
Signals continuously flow toward the Content Agent.
These signals represent the data sources the agent uses to make decisions.
Six signal types should appear.

Shopper Intent
Floating prompt cards representing shopper questions.
Examples:
"best running shoes for marathon training"
"high protein snacks under $10"
"best moisturizer for dry skin"
"best energy drink for workouts"
These cards appear, drift toward the agent, and fade.

Retail PDP Signals
Cards representing retailer product pages.
Retailers shown as minimal UI cards.
Examples:
Amazon
Walmart
Target
Instacart
Cards include small PDP indicators:
• product title
• star rating
• price
Cards drift toward the agent.

PIM Data Signals
Structured data nodes representing brand product data.
Example nodes:
title
attributes
ingredients
images
claims
dimensions
These should appear as database-style cards.

Competitor Signals
Cards representing competing products.
Example format:
Brand A — Rank #1
Brand B — Rank #2
Brand C — Rank #3
These signals illustrate competitive benchmarking.

Retailer Guidelines
Cards representing retailer-specific rules.
Examples:
Amazon
Title ≤ 200 characters
Walmart
Short titles perform better
Target
Attribute completeness required
Instacart
Nutrition fields required
These rules appear as structured constraint cards.

Brand Guardrails
Cards representing brand constraints.
Examples:
Allowed claims:
Supports hydration
Dermatologist tested
Lightweight cushioning
Not allowed:
Clinically proven cure
Best product on the market
Doctor recommended
These guardrails represent legal and brand tone constraints.

Layer 2 — Context Engine (Reasoning)
At the center is the Content Agent.
This appears as a glowing node or brain-like structure.
Signals enter this node and trigger reasoning steps.
Inside the node, short reasoning phrases appear briefly.
Examples:
Checking content completeness
Detecting PIM vs PDP mismatch
Analyzing competitor keywords
Evaluating retailer rules
Applying brand guardrails
Optimizing for AI answers
These steps should appear as glowing nodes or pulses.

Layer 3 — Content Execution
After reasoning, the agent executes product improvements.
Three transformation types should appear.

Title Rewrite
Example transformation:
Before
Ultra Hydration Face Cream
After
Ultra Hydration Face Cream for Dry Skin and Winter Moisture Repair
Text should smoothly morph.

Bullet Optimization
Before:
Hydrating formula
Lightweight texture
After:
Deep hydration for dry skin
Lightweight daily formula
Dermatologist tested for sensitive skin
New phrases should briefly glow.

Keyword Highlighting
Important keywords should highlight within content.
Examples:
hydration
marathon training
protein snack
sensitive skin
This illustrates SEO / AEO optimization.

Image Update (Optional)
Product image carousel updates to a stronger image.
This represents content optimization beyond text.

Layer 4 — Impact Metrics
After content execution, performance indicators appear.
Metrics animate upward.
Examples:
AI visibility ↑
Search ranking ↑
Traffic ↑
Conversion ↑
These metrics appear briefly before fading.

Shopping Moments Timeline
A thin timeline runs across the top of the animation.
The timeline slowly moves and represents retail events.
Examples:
Valentine’s Day
Prime Day
Back to School
Holiday
When an event appears, product content updates.
Example:
Valentine’s Day → gift messaging added
Prime Day → promotion keywords added
This shows continuous adaptation.

Motion Design
The animation should feel calm and intelligent.
Use:
soft glows
subtle gradients
smooth easing
slow particle movement
Avoid:
fast motion
excessive UI clutter
large text blocks
Animation loop duration:
10–14 seconds.

Interaction
Optional mouse interaction:
Signals subtly shift toward the cursor.
Hovering over nodes slightly highlights them.

Implementation Architecture
Recommended stack:
React
Tailwind CSS
Framer Motion
Optional advanced rendering:
Three.js or WebGL for signal particles.
Component structure:
HeroContainer
SignalStream
ContextNodes
AgentCore
ContentTransform
MetricIndicators
MomentTimeline

Performance Requirements
The animation must remain lightweight.
Guidelines:
• prefer CSS transforms and motion libraries
• limit particle count
• avoid heavy WebGL scenes
• ensure smooth 60fps performance

Mobile Version
Mobile should use a simplified animation.
Layout:
Signals stack vertically above agent.
Content transformations appear below.
Metrics animate briefly.

Loop Behavior
The animation runs continuously.
Flow:
Signals → reasoning → content transformation → metrics → reset.
The cycle should feel seamless.

Goal
Visitors should immediately understand:
Content Agent continuously analyzes shopper intent, retailer rules, and brand guardrails to determine the best product content for every retailer and improve discoverability across the AI shelf.

