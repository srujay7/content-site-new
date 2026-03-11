# Content Data Schema

This document defines how marketing content should be structured for the Content Agent website.

Content should not be hardcoded directly inside React components.

Instead it should be stored in structured objects inside a data folder.

---

# Folder Structure

/data

heroContent.ts  
pricingContent.ts  
caseStudies.ts  
agencyContent.ts  

---

# Hero Signals

These represent the signals analyzed by the Content Agent.

Example structure:

export const heroSignals = [
"Shopper prompts",
"Retail PDP signals",
"PIM data",
"Competitor signals",
"Retailer guidelines",
"Brand guardrails"
]

---

# Moments of Purchase

export const retailMoments = [

"Valentine's Day",

"Prime Day",

"Back to School",

"Holiday",

"Promotional campaigns"

]

---

# Pricing Plans

export const pricingPlans = [

{

name: "AI Visibility Audit",

price: "$1000 / month / retailer",

keywordsTracked: 100,

promptsTracked: 100,

features: [

"AI visibility report",

"competitor benchmark",

"prompt analysis",

"SKU deep dive"

]

},

{

name: "Content Agent",

price: "Contact us",

features: [

"AI content optimization",

"PIM integration",

"continuous monitoring",

"brand and retailer rule governance"

]

},

{

name: "AI Content Agency",

price: "Contact us",

features: [

"humans + AI agents",

"content strategy",

"brand compliance review",

"continuous catalog optimization"

]

}

]

---

# Case Studies

export const caseStudies = [

{

company: "Newell",

metrics: [

"40× faster content updates",

"100% PIM compliance",

"1 minute time to action"

]

}

]

---

# AI Agency Comparison

export const agencyComparison = [

{

dimension: "Coverage",

agency: "Top SKUs only",

aiAgency: "Full catalog monitoring"

},

{

dimension: "Execution speed",

agency: "Weeks",

aiAgency: "Minutes"

},

{

dimension: "Retailer coverage",

agency: "1–3 retailers",

aiAgency: "All retailers"

}

]