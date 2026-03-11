Component Architecture

This document defines the React component architecture for the Content Agent website.

The goal is to ensure the site is built as a clean, reusable, scalable React + Tailwind codebase rather than a set of one-off sections.

The architecture should support:

a premium long-form scroll homepage

reusable marketing sections

a sophisticated animated hero

comparison and pricing sections

case study storytelling

future expansion into additional pages

The website should feel cohesive, modern, and maintainable.

Architecture Principles
Reusable

Avoid building one-off UI blocks where possible.

Shared section shells, cards, headings, buttons, and layout primitives should be reused across pages.

Composable

Large sections should be composed from smaller UI primitives.

Example:

A case study section should combine:

section wrapper

heading

metrics grid

testimonial block

Narrative-First

This is a storytelling marketing site, not an application dashboard.

Component architecture should prioritize clarity and flow.

Motion-Aware

Components must allow animation to be added easily using Framer Motion.

Avoid mixing layout and animation logic.

Folder Structure

/components
  /layout
    SiteHeader.tsx
    SiteFooter.tsx
    SectionShell.tsx
    ContentContainer.tsx

  /ui
    Button.tsx
    Eyebrow.tsx
    SectionHeading.tsx
    MetricCard.tsx
    ComparisonTable.tsx
    Tag.tsx

  /hero
    HeroSection.tsx
    HeroCopy.tsx
    HeroAnimation.tsx
    HeroAnimationAlt.tsx
    SignalStream.tsx
    AgentCore.tsx
    ContextNodes.tsx
    ContentTransform.tsx
    MetricIndicators.tsx
    MomentTimeline.tsx

  /sections
    AIShelfRealitySection.tsx
    HowItWorksSection.tsx
    MomentsOfPurchaseSection.tsx
    ProductDemoSection.tsx
    CaseStudySection.tsx
    AIAgencySection.tsx
    PricingSection.tsx
    FinalCTASection.tsx

  /pricing
    PricingTable.tsx
    PricingCard.tsx
    GuaranteeSection.tsx

  /agency
    AgencyComparisonGraphic.tsx
    WorkflowComparison.tsx
    RetailerCoverageGraphic.tsx

Core Layout Components
SiteHeader

Responsibilities:

navigation

CTA button

mobile menu

sticky header

Navigation should remain minimal.

Example:

Product
AI Agency
Customers
Book Demo

SiteFooter

Contains:

navigation links

legal links

final CTA

short product description

SectionShell

Reusable section wrapper controlling:

vertical spacing

background

container width

section anchors

ContentContainer

Controls maximum width.

Variants:

narrow

standard

wide

full width

Hero Architecture

Hero must be modular.

HeroSection
  HeroCopy
  HeroAnimation OR HeroAnimationAlt

Hero Animation Components

HeroAnimation contains:

SignalStream
AgentCore
ContextNodes
ContentTransform
MetricIndicators
MomentTimeline

Signal Types

Signals flowing into the Content Agent:

Shopper prompts

Retail PDP signals

PIM data

Competitor signals

Retailer guidelines

Brand guardrails

These should animate toward the central agent node.

Content Transformations

These visually prove the product works.

Transformations include:

Title rewrite
Bullet optimization
Keyword highlight
Image update

Homepage Sections

Hero

AI Shelf Reality

How It Works

Moments of Purchase

Product Demo

Case Study

AI Agency Comparison

Pricing

Final CTA

Data Layer

Content should be separated from UI.

Create a data folder:

/data
  heroContent.ts
  pricingContent.ts
  caseStudies.ts
  agencyContent.ts

Example data structure:

export const heroSignals = [
"Shopper prompts",
"Retail PDP signals",
"PIM data",
"Competitor signals",
"Retailer guidelines",
"Brand guardrails"
]

Goal

The site should feel like one coherent system.

Every component should reinforce the same narrative:

AI agents helping brands win the AI shelf through continuous content optimization.

