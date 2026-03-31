# Frontend Design Skill

## Purpose

This skill governs the implementation quality of user-facing frontend code.

It covers:

- visual implementation
- component structure
- CSS architecture
- responsive behavior
- performance-aware styling
- asset handling
- layout stability
- typography systems
- spacing systems
- animation discipline

Use this skill to turn design intent into production-ready frontend code that is stable, maintainable, and fast.

This skill is not just about making screens look good.

It is about making them:

- predictable to build
- consistent to scale
- efficient to render
- resilient across breakpoints
- readable in code review

## What This Skill Owns

This skill owns decisions about:

- how components are structured
- where styles live
- how design tokens are defined
- how layouts adapt from mobile to desktop
- how media is loaded and sized
- how typography scales
- how motion is applied without harming performance
- how theme variance is handled

This skill does not own:

- high-level product flows
- information architecture
- SEO strategy
- backend correctness
- auth and server security

Those belong to other modules.

## When to Use

Use this skill when the project includes a real browser UI and any of the following are true:

- a landing page or marketing site is in scope
- a public website needs polished implementation
- a dashboard or app shell needs structured layout work
- a component library needs cleanup
- responsive behavior needs to be improved
- visual inconsistency is causing maintenance pain
- page speed is being harmed by styling or media choices
- the team needs a tokenized CSS system
- accessibility depends on stable layout and readable styling

Typical project matches:

- landing page
- marketing site
- e-commerce storefront
- blog or content site
- portfolio site
- SaaS dashboard
- internal tool with enough UI surface to justify layout discipline

## When NOT to Use

Skip or minimize this skill when:

- the task is API-only
- the task is backend-only
- the project has no meaningful browser surface
- the work is limited to database, queues, jobs, or infrastructure
- the UI is throwaway and explicitly disposable
- the change is purely editorial content with no layout or style implications

Minimize rather than skip when:

- the project already has a strict design system and the task is small
- the UI is internal and speed of execution matters more than polish
- the surface is a low-fidelity prototype

## Operating Posture

Default posture:

- build components first
- tokenize everything repeated
- keep CSS shallow
- prefer composition over overrides
- ship fewer visual effects
- protect layout stability
- optimize images and fonts early

If a choice improves aesthetics but hurts performance, maintainability, or clarity, reject it.

## Core Rules

### 1. Component-First Architecture Always

Every visible UI unit should map to a clear component boundary.

Use components to isolate:

- markup
- styles
- stateful visual behavior
- variants
- responsive exceptions

Each component should have:

- one clear purpose
- one predictable API
- self-contained styling
- explicit variants
- no hidden layout coupling

Avoid:

- giant page-level CSS files with tightly coupled selectors
- components that depend on DOM structure outside their boundary
- visual behavior that only works because of page-specific hacks

### 2. No Inline Styles in Production Code

Inline styles are acceptable only for:

- dynamic values that cannot be expressed cleanly through classes or variables
- one-off runtime geometry in specialized cases
- CSS custom property injection from JavaScript

Do not use inline styles for:

- standard spacing
- colors
- typography
- repeated layout rules
- hover or focus states

Default to:

- CSS modules
- scoped styles
- a disciplined utility system
- component-level stylesheet colocation

### 3. CSS Custom Properties for All Design Tokens

All reusable design values must become tokens.

Token categories:

- colors
- spacing
- radius
- shadows
- typography sizes
- line heights
- font weights
- container widths
- z-index layers
- motion durations
- easing curves

Never scatter repeated literal values across the codebase.

If a value appears more than twice and represents design intent, promote it to a token.

### 4. Mobile-First Responsive Approach

Write base styles for the smallest supported screen first.

Then enhance upward.

Required checkpoints:

- `320px`
- `768px`
- `1024px`
- `1440px`

Rules:

- base styles must work on `320px`
- do not hide broken layout behind desktop-first overrides
- do not use desktop assumptions in component markup
- test real wrapping behavior, not just theoretical widths

### 5. Respect Max Layout Width

Content should not stretch indefinitely.

Recommended defaults:

- reading content: `65ch` to `75ch`
- general page container: `72rem` to `80rem`
- wide marketing layouts: up to `90rem` if density stays controlled
- dashboards: use bounded content regions even if shell spans wider

Very wide layouts should create breathing room, not simply use extra width.

### 6. Use a Consistent Spacing Scale

Recommended scale:

- `4`
- `8`
- `12`
- `16`
- `24`
- `32`
- `48`
- `64`
- `96`

Rules:

- internal component spacing should come from the scale
- section spacing should come from the scale
- gaps and padding should align to the same system
- exceptions must be rare and justified

### 7. Define a Typography Scale

Typography must be deliberate.

Minimum token set:

- body small
- body default
- body large
- label
- eyebrow
- h6
- h5
- h4
- h3
- h2
- h1
- display

Rules:

- use `clamp()` for major headings when supported
- keep line height generous for paragraphs
- keep headings tight but readable
- avoid tiny legal-text patterns unless absolutely necessary

### 8. Optimize Images by Default

Image requirements:

- prefer `WebP`
- use `AVIF` when supported and practical
- include explicit `width` and `height`
- lazy load below-the-fold content
- avoid shipping giant source images to small slots
- crop intentionally
- keep decorative images out of accessibility tree

Do not:

- use CSS background images for meaningful content
- load full-resolution hero images on mobile if a smaller source exists
- leave aspect ratio undefined

### 9. Animation Must Be Lightweight

Rules:

- respect `prefers-reduced-motion`
- keep common UI transitions at `300ms` max
- prefer opacity and transform
- avoid layout-triggering animation when possible
- reserve large reveal sequences for real value, not decoration

Do not animate:

- large box-shadow changes every frame
- expensive blur filters during interaction
- width or height in dense UI when transform would work

### 10. Font Loading Must Be Intentional

Rules:

- use `font-display: swap`
- preload only truly critical font files
- self-host when possible for control
- subset fonts if large language coverage is not required
- keep weight count minimal

Recommended:

- one primary family
- one accent family only if brand value justifies it
- `2-4` shipped font files on critical path, not `10+`

### 11. CLS Must Be Treated as a Bug

Target:

- `CLS = 0` mindset

Prevent layout shift by:

- reserving image space
- reserving ad, embed, and media slots
- sizing dynamic widgets
- avoiding late font metric surprises
- not injecting banners above existing content without placeholders

### 12. Theme Decisions Must Be Explicit

For every project, one of these must be true:

- dark mode is supported
- dark mode is intentionally deferred

Do not leave theme behavior accidental.

If deferred, note why:

- timeline
- brand constraints
- limited scope

### 13. Print Styles Must Be Considered for Content-Heavy Surfaces

If the page is content-heavy:

- articles
- documentation
- invoices
- reports
- case studies

Then decide explicitly whether print support is:

- required
- limited
- deferred

## Component Structure Rules

Each component should answer these questions:

- what does it render
- what variants does it support
- what states does it support
- what layout assumptions does it make
- what tokens does it consume

Preferred shape:

- component file
- local style file or scoped style block
- test file if logic matters
- story or example file if the project uses them

Keep style ownership close to the component.

Avoid style definitions buried far away unless the project uses a deliberate design system layer.

## CSS Architecture Rules

Choose one main styling approach and use it consistently.

Acceptable options:

- CSS modules
- scoped component CSS
- a disciplined utility-first system
- CSS-in-JS only if already established and runtime cost is acceptable

Rules:

- selectors should be shallow
- specificity should stay low
- state classes should be explicit
- modifiers should be predictable
- overrides should be rare

Avoid:

- selector nesting deeper than `3` levels
- styling by DOM ancestry when a component class would be clearer
- global resets that accidentally style widgets and embeds

## Layout Rules

Use layout primitives consistently:

- stack
- cluster
- grid
- sidebar
- container
- split hero

Every layout should define:

- max width
- horizontal padding
- vertical rhythm
- breakpoint behavior
- overflow handling

Do not build each section from scratch if the same pattern repeats.

## Media Handling Rules

For images:

- define aspect ratio
- compress assets
- serve responsive sizes
- keep `alt` meaningful
- mark purely decorative images with empty alt text

For video:

- do not autoplay with sound
- include poster images
- lazy load embeds
- do not let embeds cause CLS

For icons:

- use SVG where possible
- align stroke weight and sizing to the token system
- do not mix unrelated icon styles in one interface

## Responsive QA Rules

Check each major component at:

- `320px`
- `375px`
- `768px`
- `1024px`
- `1440px`

At each breakpoint verify:

- no horizontal scroll
- readable line lengths
- usable tap targets
- images stay inside bounds
- text wraps gracefully
- cards do not collapse awkwardly
- buttons do not clip text

## Accessibility-Adjacent Design Rules

This skill is not the full accessibility module, but design implementation must support accessibility.

Required:

- visible focus states
- sufficient contrast in chosen tokens
- semantic HTML where styling depends on state
- no text inside images unless unavoidable
- motion fallback via reduced-motion support

Do not hide important information using hover-only patterns.

## Pre-Output Checklist

- [ ] All components are self-contained.
- [ ] No inline styles are used for standard design behavior.
- [ ] No magic numbers remain where tokens or variables should exist.
- [ ] Responsive behavior has been checked at `320px`, `768px`, `1024px`, and `1440px`.
- [ ] Images are optimized and include explicit `width` and `height`.
- [ ] No layout shift risks remain from fonts, media, banners, or embeds.
- [ ] A spacing scale is applied consistently.
- [ ] Typography uses a defined scale rather than ad hoc sizes.
- [ ] Motion respects `prefers-reduced-motion`.
- [ ] UI transitions stay at `300ms` or less unless there is a clear reason.
- [ ] Critical fonts use `font-display: swap`.
- [ ] Dark mode has been considered or intentionally deferred.
- [ ] Print styles have been considered for content-heavy pages.

## Code Pattern: CSS Custom Property Token System Setup

```css
:root {
  --color-bg: #f7f4ee;
  --color-surface: #fffdf9;
  --color-text: #1f1a16;
  --color-text-muted: #6b625b;
  --color-accent: #0f766e;
  --color-accent-strong: #115e59;
  --color-border: #ded6cf;

  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-6: 1.5rem;
  --space-8: 2rem;
  --space-12: 3rem;
  --space-16: 4rem;
  --space-24: 6rem;

  --radius-sm: 0.375rem;
  --radius-md: 0.75rem;
  --radius-lg: 1.25rem;
  --shadow-sm: 0 1px 2px rgba(17, 24, 39, 0.08);
  --shadow-md: 0 10px 30px rgba(17, 24, 39, 0.12);

  --font-body: "Source Sans 3", sans-serif;
  --font-display: "Fraunces", serif;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.375rem;
  --text-2xl: clamp(1.75rem, 1.2rem + 2vw, 2.5rem);
  --text-3xl: clamp(2.25rem, 1.6rem + 3vw, 4rem);

  --container: 76rem;
  --transition-fast: 160ms ease;
  --transition-base: 220ms ease;
}

[data-theme="dark"] {
  --color-bg: #161311;
  --color-surface: #211c19;
  --color-text: #f7f1ea;
  --color-text-muted: #b7ada5;
  --color-border: #3b342f;
}
```

Pattern notes:

- keep raw values only in the token layer
- name tokens semantically, not by hex
- keep scale density reasonable
- avoid token explosion

## Code Pattern: Responsive Container Utility

```css
.container {
  width: min(100% - 2rem, var(--container));
  margin-inline: auto;
}

.container--narrow {
  width: min(100% - 2rem, 65ch);
  margin-inline: auto;
}

.section {
  padding-block: var(--space-12);
}

@media (min-width: 48rem) {
  .section {
    padding-block: var(--space-16);
  }
}
```

Use this when:

- page sections repeat
- content needs consistent gutters
- centered layouts should scale cleanly

## Code Pattern: Mobile-First Media Query Pattern

```css
.feature-grid {
  display: grid;
  gap: var(--space-4);
}

@media (min-width: 48rem) {
  .feature-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: var(--space-6);
  }
}

@media (min-width: 64rem) {
  .feature-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: var(--space-8);
  }
}
```

Pattern rules:

- define the simple base case first
- add columns only when space exists
- avoid writing shrinking overrides later

## Code Pattern: Skeleton Loader Pattern

```css
.skeleton {
  position: relative;
  overflow: hidden;
  background: #ece7e1;
  border-radius: var(--radius-md);
}

.skeleton::after {
  content: "";
  position: absolute;
  inset: 0;
  transform: translateX(-100%);
  background: linear-gradient(
    90deg,
    transparent,
    rgba(255, 255, 255, 0.5),
    transparent
  );
  animation: skeleton-shimmer 1.2s infinite;
}

.skeleton--text {
  height: 1rem;
}

.skeleton--title {
  height: 2rem;
  width: 60%;
}

.skeleton--card {
  min-height: 12rem;
}

@keyframes skeleton-shimmer {
  100% {
    transform: translateX(100%);
  }
}

@media (prefers-reduced-motion: reduce) {
  .skeleton::after {
    animation: none;
  }
}
```

Use skeletons when:

- structure is known
- loading time is noticeable
- reducing perceived latency matters

Use spinners less often for content regions.

## Code Pattern: Fluid Typography with clamp()

```css
.eyebrow {
  font-size: 0.75rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.heading-xl {
  font-family: var(--font-display);
  font-size: clamp(2.25rem, 1.2rem + 4vw, 5rem);
  line-height: 0.95;
  letter-spacing: -0.03em;
}

.heading-lg {
  font-size: clamp(1.75rem, 1.15rem + 2.4vw, 3rem);
  line-height: 1.02;
}

.body-lg {
  font-size: clamp(1rem, 0.96rem + 0.2vw, 1.125rem);
  line-height: 1.65;
}
```

Pattern rules:

- keep line height readable at every stop
- test large headings on very small screens
- do not use huge negative letter spacing on long strings

## Component Review Questions

Before shipping a component, ask:

- can it stand alone
- can it survive a different page context
- does it rely on a brittle parent selector
- are its variants explicit
- are tokens used consistently
- does it collapse well on mobile
- could a designer or engineer find its styling quickly

## Common Mistakes to Avoid

- Over-using `!important`.
- Hardcoding pixel values instead of using the spacing scale.
- Forgetting `alt` attributes.
- Using `vh` units without iOS Safari fallback considerations.
- Nesting CSS selectors more than `3` levels deep.
- Using page-specific hacks instead of reusable layout primitives.
- Preloading too many fonts and hurting first render.
- Animating expensive properties when `transform` or `opacity` would work.
- Creating oversized hero images without smaller responsive sources.
- Letting buttons and inputs use inconsistent heights across the system.
- Leaving dark mode behavior accidental.
- Ignoring print behavior on content-heavy surfaces.
- Mixing unrelated border radius values all over the UI.
- Building one-off utility classes with no naming logic.
- Allowing text lines to become too wide for comfortable reading.

## Output Expectations

Final frontend code produced under this skill should:

- be componentized and easy to review
- use a consistent token system
- avoid inline styling for standard behavior
- render cleanly from `320px` to large desktop
- minimize layout shift
- optimize images and fonts by default
- keep motion tasteful and low-cost
- maintain readable typography and spacing rhythm
- support accessibility rather than fight it
- feel intentional without becoming heavy

## Done Criteria

This skill has been applied well when:

- the visual layer is consistent
- responsive behavior feels planned rather than patched
- styling choices reflect design intent
- performance costs are controlled
- component boundaries are obvious
- the codebase can scale without CSS entropy

That is the standard.
