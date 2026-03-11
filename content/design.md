# Fin.ai-Inspired Design System

Source basis: reverse-engineered from the uploaded compiled CSS bundle for Fin.ai, which exposes Tailwind v4 tokens, custom theme variables, spacing, containers, typography, radii, colors, and motion primitives.

---

## 1. Design Philosophy

### What makes this UI feel premium
- **Dark, cinematic base with restrained accent usage.** The dominant surfaces are deep blue-black (`#020917`, `#080f1e`) with selective high-energy accents like orange (`#ff5600`) and blueprint blue (`#0037fb`). This creates contrast without noise.
- **Editorial typography on top of a product shell.** The system pairs a serif display font for high-impact moments with a clean sans for body, navigation, and UI controls.
- **Large-radius, softened geometry.** Cards, pills, nav surfaces, and overlays rely on `1rem`, `1.5rem`, and `2rem` radii, plus occasional fully rounded pills. This makes the interface feel refined rather than sharp or utilitarian.
- **Layering through opacity, not heavy shadows.** On dark surfaces, hierarchy comes from translucent whites, hairline borders, frosted overlays, and background depth rather than obvious drop shadows.
- **Generous rhythm with selective density.** Hero and marketing sections breathe. UI internals still use a disciplined 4px base scale, so the system feels premium but controlled.

### Spacing philosophy
- The core spacing token is **4px** (`--spacing: .25rem`).
- Most layout choices ladder up from that base: `8, 12, 16, 24, 32, 40, 48, 64, 80`.
- The system favors **large vertical section spacing** and **tight internal alignment**.
- Repeated use of `gap-6`, `gap-8`, `gap-10`, `gap-12`, `px-6`, `lg:px-8`, and `py-24` suggests a rhythm of:
  - **component spacing:** 12–24px
  - **card spacing:** 24–32px
  - **section spacing:** 96px+

### Density level
- Overall density is **premium B2B marketing**, not dense enterprise application UI.
- Think: **enterprise brand front-end**, not operational dashboard.
- If adapted to a product website, keep the landing and brand pages airy while making transactional and data-heavy screens denser.

### Visual weight distribution
- Heavy weight sits in:
  - hero typography
  - dark background planes
  - large rounded containers
  - contrasted CTAs
- Light weight sits in:
  - hairline borders
  - secondary copy
  - sub-navigation
  - panel dividers using low-opacity white or muted borders
- Net effect: **high contrast focal points on low-contrast structure**.

---

## 2. Layout System

### Grid structure
- Base grid is clearly **12-column** (`grid-cols-12`).
- There are also 1, 2, 3, 4, 5, 6, 9 column variants, but the core page layout should assume:
  - **desktop:** 12 columns
  - **tablet:** 6 or 8 derived columns
  - **mobile:** 1 column
- Common content spans suggest modular composition rather than strict newspaper columns.

### Container widths
Observed container tokens:
- `sm`: 24rem = **384px**
- `md`: 28rem = **448px**
- `lg`: 32rem = **512px**
- `xl`: 36rem = **576px**
- `2xl`: 42rem = **672px**
- `3xl`: 48rem = **768px**
- `4xl`: 56rem = **896px**
- `5xl`: 64rem = **1024px**
- `6xl`: 72rem = **1152px**
- `7xl`: 80rem = **1280px**

Recommended implementation:
- **Standard marketing container:** `max-w-7xl` = **1280px**
- **Reading container:** 720–860px
- **Wide media container:** 1280–1600px for visual sections

### Breakpoints
Observed breakpoints:
- `xl`: **1280px**
- `2xl`: **1536px**
- `3xl`: **1920px**

Tailwind container breakpoints also imply:
- 384px
- 640px
- 768px
- 1024px
- 1280px
- 1536px
- 1920px

Recommended working breakpoints for your codebase:
- `sm`: 640
- `md`: 768
- `lg`: 1024
- `xl`: 1280
- `2xl`: 1536

### Section spacing scale
Recommended reusable section scale:
- `section-xs`: 48px
- `section-sm`: 64px
- `section-md`: 96px
- `section-lg`: 120px
- `section-xl`: 160px

Recommended default:
- **mobile sections:** 64–80px
- **desktop sections:** 96–120px
- **hero sections:** 120–160px

### Alignment patterns
- Layout is primarily **centered horizontally** using `mx-auto` and `max-w-*`.
- Content blocks often combine centered outer containers with **left-aligned internal text**.
- Navigation and CTA groupings prefer **horizontal flex alignment** with `items-center` and `gap-3` to `gap-6`.
- Visual sections commonly pair:
  - left: headline and copy
  - right: media or diagram

### Practical layout rules for your site
- Use `max-w-7xl mx-auto px-6 lg:px-8` as your default shell.
- Use `grid grid-cols-12 gap-6 lg:gap-8` for desktop sections.
- Constrain long text to `max-w-[65ch]` or tighter for readability.
- Use asymmetry intentionally, but anchor everything to a predictable container.

---

## 3. Typography System

### Font stack logic
Observed tokens:
- `--font-sans: var(--font-MediumLL), ui-sans-serif, system-ui, sans-serif`
- `--font-serif: var(--font-IvoryLL), ui-serif, Georgia, Cambria`
- `--font-mono: var(--font-AeonikFono), ui-monospace, monospace`

Interpretation:
- **Sans** for product UI, body, nav, metadata
- **Serif** for hero and premium editorial emphasis
- **Mono** for technical or code-like micro-UI

### Font size hierarchy
Observed type tokens:
- `xs`: 12px
- `sm`: 14px
- `base`: 16px
- `lg`: 18px
- `xl`: 20px
- `2xl`: 24px
- `3xl`: 30px
- `4xl`: 36px
- `5xl`: 48px
- `6xl`: 60px
- `7xl`: 72px
- `8xl`: 96px
- `9xl`: 128px

### Heading scale
Recommended practical system:
- **Display XL:** 72–96px, serif, tight tracking
- **Display L / H1:** 60–72px, serif, line-height 1.0
- **H2:** 48px, serif or sans depending on section tone
- **H3:** 36px, usually sans or restrained serif
- **H4:** 24–30px
- **Body L:** 18–20px
- **Body:** 16px
- **Small:** 14px
- **Meta:** 12px

### Weight usage
Observed font weights:
- 300, 400, 500, 600, 700

Recommended usage:
- **300–400:** long-form copy, premium contrast against bold headlines
- **500:** body emphasis, nav, controls
- **600:** buttons, labels, active states
- **700:** use sparingly; this aesthetic relies more on scale than heavy bolding

### Line-height ratios
Observed defaults:
- Tight display sizes often use `1`
- `leading-tight`: 1.25
- `leading-snug`: 1.375
- `leading-normal`: 1.5

Recommended usage:
- **Display:** 1.0–1.08
- **Headings:** 1.1–1.2
- **Body:** 1.5
- **Dense metadata:** 1.3–1.4

### Tracking
Observed tracking tokens:
- tighter: `-0.05em`
- tight: `-0.02em`
- normal: `0`
- wide: `0.025em`

Recommended usage:
- Serif display: `tracking-tighter` or `tracking-tight`
- UI/body: `tracking-normal`
- Eyebrows/meta: slight positive tracking

### Implementation rules
- Reserve serif for **high-leverage moments only**.
- Keep body and UI in sans.
- Avoid stacking too many giant text blocks in sequence; alternate large display with compact explanatory content.

---

## 4. Color System

### Core palette
Observed custom brand tokens:
- `orange`: `#ff5600`
- `deep-blue`: `#080f1e`
- `dark-blue`: `#020917`
- `off-white`: `#f6f6f1`
- `cream`: `#f4f3ec`
- `pale-blue`: `#f3f9ff`
- `midnight-blue`: `#020918`
- `blueprint-blue`: `#0037fb`

### Neutrals
Dark scale:
- black-100 to black-5 from black through warm gray tints

Light scale:
- white-100 to white-5 from white through deep blue-gray darkening

This is important: the system uses **two complementary neutral ramps**:
- a warm black ramp for light-theme usage
- a cool white ramp for dark-theme overlays and text

### Semantic roles
Observed aliases:
- `content-primary`: white-100
- `content-secondary`: white-80
- `content-tertiary`: white-60
- `interactive-primary`: white-100
- `interactive-secondary`: white-60
- `interactive-tertiary`: white-50
- `interactive-control`: black-100
- `background-screen`: dark-blue
- `background-elevated`: deep-blue
- `background-highlight`: white-5
- `background-overlay`: dark translucent overlay
- `border-neutral`: white-50
- `border-decorative`: white-20
- `border-focus`: bright-blue

### Background layering strategy
This is one of the most important parts of the Fin.ai feel.

Use a 4-layer model:
1. **Screen/background:** deep cinematic base (`dark-blue`)
2. **Elevated surface:** slightly lifted dark plane (`deep-blue`)
3. **Highlight surface:** subtle translucent light-on-dark fill (`white-5`, `white/5`, `white/10`)
4. **Overlay/frost:** transparent dark glass (`dark-blue/70`, overlay token)

For light sections:
- alternate `cream`, `off-white`, and `pale-blue`
- keep borders faint and typography darker, not fully black

### Border treatment
Observed border patterns:
- `border-white/10`
- `border-white/20`
- `border-off-white/40`
- `border-black/10`
- `border-border-decorative`

Interpretation:
- Borders are **mostly hairlines**.
- Cards rely on borders more than dramatic shadows.
- Use low-opacity borders to separate surfaces without making them feel boxed.

### Contrast approach
- Main contrast is **text vs ground**, not color vs color.
- Accent colors are for **intentional emphasis**, not general decoration.
- Secondary text uses stepped opacity or toned neutrals instead of smaller, weaker fonts alone.

### Recommended palette for your implementation

```md
Background
- bg.screen: #020917
- bg.elevated: #080f1e
- bg.soft: rgba(255,255,255,0.05)
- bg.overlay: rgba(2,9,23,0.8)
- bg.light: #f6f6f1
- bg.cream: #f4f3ec
- bg.paleBlue: #f3f9ff

Text
- text.primary.dark: #ffffff
- text.secondary.dark: #cecfd2
- text.tertiary.dark: #9c9fa5
- text.primary.light: #191919
- text.secondary.light: #4a4a49

Border
- border.dark.soft: rgba(255,255,255,0.10)
- border.dark.medium: rgba(255,255,255,0.20)
- border.light.soft: rgba(0,0,0,0.10)
- border.focus: #000ce1

Accent
- accent.orange: #ff5600
- accent.blue: #0037fb
```

---

## 5. Component System

### Radius system
Observed tokens:
- xs: 2px
- sm: 4px
- md: 6px
- lg: 8px
- xl: 12px
- `2xl`: 16px
- `3xl`: 24px
- `4xl`: 32px
- full: 9999px

Recommended usage:
- **Buttons / inputs:** 9999px or 16px depending on tone
- **Cards:** 24px
- **Feature panels / modals:** 24–32px
- **Small badges:** full or 12px

### Buttons
#### Primary button
- High-contrast fill
- Usually white or accent against dark background
- Medium to semibold weight
- Pill or soft-rounded shape
- Padding target:
  - `px-5 py-3`
  - `px-6 py-3.5`

#### Secondary button
- Transparent or dark-translucent surface
- 1px decorative border
- Uses border + hover fill rather than shadow

#### Tertiary button / text link
- Minimal chrome
- Often inline with icon/arrow motion

Recommended button tokens:
- height: 44–48px
- radius: full or 16px
- font: 14–16px / 500–600
- gap: 8–10px
- transition: 150–250ms

#### React + Tailwind examples
```tsx
// Primary
className="inline-flex items-center justify-center rounded-full px-6 py-3 text-sm font-semibold bg-white text-dark-blue transition-colors duration-200 hover:bg-white/80 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-bright-blue"

// Secondary
className="inline-flex items-center justify-center rounded-full px-6 py-3 text-sm font-semibold border border-white/20 bg-white/5 text-white transition-colors duration-200 hover:bg-white/10 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-bright-blue"
```

### Cards
- Prefer **border + subtle fill** over drop shadow on dark sections.
- On light sections, use very light shadow only when needed.
- Typical card recipe:
  - background: `bg-white/5` or `bg-background-elevated`
  - border: `border border-white/10`
  - radius: `rounded-3xl`
  - padding: `p-6 lg:p-8`

Recommended card tiers:
- **Glass card:** translucent fill + border
- **Solid elevated card:** deep blue solid surface + border
- **Light card:** cream or white with black/10 border

### Inputs
The CSS includes global form normalization and focus-visible styles, so the intended input model is likely:
- clean sans text
- soft radius
- thin border
- dark or light depending on section theme
- strong focus ring via outline color

Recommended input recipe:
- height: 48px
- radius: 16px
- border: `border-white/20` on dark or `border-black/10` on light
- background: `bg-white/5` on dark, `bg-white` or `bg-cream` on light
- placeholder: use secondary content tone

```tsx
className="h-12 w-full rounded-2xl border border-white/20 bg-white/5 px-4 text-sm text-white placeholder:text-white/60 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-bright-blue"
```

### Navigation patterns
Observed cues:
- sticky positioning
- dark translucent nav surfaces like `bg-dark-blue/70`
- decorative nav border tokens
- large z-index stack for nav and submenu

Interpretation:
- Navigation is **persistent and glassy**, not flat.
- It likely combines:
  - translucent dark background
  - subtle backdrop blur
  - 1px border
  - pill buttons and dropdowns

Recommended nav recipe:
- sticky top 0
- height: 72–88px
- background: `bg-dark-blue/70 backdrop-blur-lg`
- border-bottom: `border-white/10`
- link spacing: 24–32px desktop

### Data tables
No strong evidence that data tables are central to the marketing system. If you adapt this style to your app:
- keep tables simpler and denser than the landing page
- use row separators, not boxed cells
- reserve accent color for sorting, status, and selected states

Recommended table recipe:
- row height: 44–52px
- header text: 12–14px semibold
- border-bottom: subtle neutral line
- hover: slight background tint

---

## 6. Interaction Principles

### Hover states
Observed system clues:
- `--color-button-hover`
- opacity-based dark and light fills
- heavy use of transition timing tokens

Interpretation:
- Hover is subtle, not bouncy.
- Primary behavior is:
  - slight color shift
  - slightly brighter fill
  - soft border change
  - minor translate or icon motion in some cases

Recommended hover patterns:
- buttons: brighten fill or increase opacity
- cards: background from `white/5` to `white/10`
- links: underline, color shift, or arrow nudge

### Focus states
Observed base rule:
- `focus-visible` with 2px outline using `border-focus` / bright blue

This is important and worth copying exactly in spirit:
- Use **visible, clean keyboard focus**.
- Prefer outline over box-shadow clutter.

### Motion philosophy
Observed tokens:
- standard transition duration 150ms
- multiple custom easings
- marquee animation 60s linear infinite
- banner scroll 12s linear infinite
- fade/blur animations with quartic easing

Interpretation:
- Motion is **smooth, premium, and deliberate**.
- There is a mix of:
  - utility-fast UI transitions for controls
  - slower atmospheric motion for banners/marquees/backgrounds
  - blur/fade reveal animations for premium feel

Recommended motion rules:
- UI interactions: 150–250ms
- panel enter/exit: 300–500ms
- marquee/background loops: 12s–60s, linear
- use opacity + blur + small translate, not overscaled springiness

### Feedback patterns
- Hover uses translucency changes
- Focus uses strong outline
- Active/selected states should use stronger border or fill, not loud drop shadows
- Success/error can use the brighter semantic palette, but keep them contained

---

## 7. Reusable Token Set for React + Tailwind

### Tailwind theme recommendations
```js
export default {
  theme: {
    extend: {
      colors: {
        orange: '#ff5600',
        deepBlue: '#080f1e',
        darkBlue: '#020917',
        offWhite: '#f6f6f1',
        cream: '#f4f3ec',
        paleBlue: '#f3f9ff',
        midnightBlue: '#020918',
        blueprintBlue: '#0037fb',
        content: {
          primary: '#ffffff',
          secondary: '#cecfd2',
          tertiary: '#9c9fa5',
        },
        border: {
          soft: 'rgba(255,255,255,0.10)',
          medium: 'rgba(255,255,255,0.20)',
          focus: '#000ce1',
        },
        surface: {
          screen: '#020917',
          elevated: '#080f1e',
          light: '#f6f6f1',
          cream: '#f4f3ec',
          pale: '#f3f9ff',
        },
      },
      borderRadius: {
        xl: '12px',
        '2xl': '16px',
        '3xl': '24px',
        '4xl': '32px',
      },
      maxWidth: {
        shell: '1280px',
        reading: '760px',
        prose: '65ch',
      },
      spacing: {
        4.5: '1.125rem',
        6.5: '1.625rem',
      },
      fontFamily: {
        sans: ['var(--font-sans)', 'ui-sans-serif', 'system-ui'],
        serif: ['var(--font-serif)', 'ui-serif', 'Georgia'],
        mono: ['var(--font-mono)', 'ui-monospace', 'monospace'],
      },
      transitionTimingFunction: {
        premium: 'cubic-bezier(.23,1,.32,1)',
      },
    },
  },
}
```

### Core layout shell
```tsx
className="mx-auto w-full max-w-shell px-6 lg:px-8"
```

### Core section shell
```tsx
className="py-20 lg:py-28"
```

### Core dark card
```tsx
className="rounded-3xl border border-white/10 bg-white/5 p-6 lg:p-8"
```

---

## 8. Adaptation Plan for Your Website

### How to copy this style successfully
1. **Start with the surface system, not the hero.**
   Most people copy the giant typography and miss the real system. Get the background layering, border opacity, and radii right first.

2. **Use serif selectively.**
   Keep 80–90% of UI in sans. Use serif only for hero headlines, key pull-quotes, or section intros.

3. **Adopt the dark-first marketing shell.**
   Use `darkBlue` as the canvas, `deepBlue` as the elevated plane, and `white/5` + `white/10` for glass treatments.

4. **Keep CTAs simple and crisp.**
   One primary, one secondary. Avoid too many visual styles.

5. **Use large rounded panels.**
   This aesthetic depends on softened geometry.

6. **Control your copy widths.**
   Premium feel drops fast when line lengths get too wide.

### Where to reduce visual fluff
- Remove excessive gradients unless they serve depth.
- Avoid large shadows.
- Avoid too many accent colors on the same screen.
- Reduce decorative icon clutter.
- Avoid overanimating cards and buttons.

### Where to increase clarity and density
For your own site, especially if it has product explanation or enterprise value props:
- tighten card copy
- add clearer labels and subheads
- use stronger section structure
- reduce empty vertical space slightly on mid-page sections
- make data or feature comparison blocks more explicit than Fin.ai’s brand-led storytelling

### Best adaptation split
- **Homepage / brand pages:** copy the premium airiness closely
- **Feature pages:** keep the look, but use stronger information hierarchy
- **Product / app pages:** keep the palette and radius system, but increase density by 15–25%

---

## 9. Recommended House Style for Your Version

### Keep
- dark blue cinematic canvas
- serif + sans pairing
- 24px card radii
- low-opacity borders
- pill CTAs
- restrained motion
- alternating cream / pale blue / deep dark sections

### Change
- improve legibility of secondary text
- simplify the number of decorative surfaces per section
- make product explanation more direct
- reduce over-wide hero type if your messaging is more operational than brand-theatrical

### Add for your site
- clearer feature comparison modules
- more structured proof blocks
- more explicit product architecture diagrams
- tighter enterprise content sections for decision-makers

---

## 10. Final Summary

This design system feels premium because it combines:
- **editorial typography**
- **cinematic dark surfaces**
- **soft large-radius geometry**
- **opacity-led layering**
- **precise spacing discipline**
- **restrained but polished motion**

To reproduce it well, do not just copy colors. Copy the deeper rules:
- 4px spacing base
- 1280px shell
- 12-column layout
- serif for impact, sans for utility
- border-led separation over shadow-led separation
- dark layered surfaces with low-opacity white treatment
- motion that feels smooth and expensive, never loud

If you rebuild your site around those principles, it will feel strongly Fin.ai-inspired without looking like a low-fidelity clone.
