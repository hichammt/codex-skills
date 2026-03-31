# UI UX Pro Max Skill

## Purpose

This skill governs how users move through an interface and how the interface responds to them.

It covers:

- user flows
- interaction design
- accessibility
- cognitive load
- feedback systems
- state design
- form behavior
- CTA hierarchy
- navigation clarity
- micro-interactions

Use this skill to make interfaces understandable, usable, and trustworthy.

This skill is not decoration.

It is about reducing friction.

It is about making the next step obvious.

It is about helping users recover from mistakes without stress.

## What This Skill Owns

This skill owns decisions about:

- how a user completes a task
- how interactive states are expressed
- how forms validate and recover
- how loading, success, and error states behave
- how empty states teach and guide
- how navigation is structured
- how actions are prioritized
- how accessibility is preserved during interaction

This skill does not replace visual implementation rules from `frontend-design`.

It also does not replace `security`.

When secure behavior adds friction, this skill shapes the least confusing safe path.

## When to Use

Use this skill when any of the following are in scope:

- forms
- sign-in or sign-up
- onboarding
- checkout
- search
- filters
- dashboards
- settings
- task flows
- dialogs
- notifications
- empty states
- error handling
- accessibility-sensitive interaction

Typical project matches:

- SaaS dashboard
- web app
- e-commerce storefront
- landing page with strong conversion goals
- internal tool
- content site with important search, navigation, or subscription flows

## When NOT to Use

Skip or minimize this skill when:

- the task is backend-only
- the surface is a simple static page with no real interaction
- the change is purely visual polish with no flow impact
- the project is a throwaway mock with no intended usability pass

Minimize rather than skip when:

- the UI is heavily constrained by an existing enterprise system
- the task is narrow technical SEO
- the scope is an isolated content correction

## Operating Posture

Default posture:

- make the primary action obvious
- remove unnecessary choices
- provide immediate feedback
- keep wording concrete
- support keyboard users
- prevent avoidable errors
- design for recovery, not blame

Good UX is not more steps.

Good UX is the minimum number of clear steps.

## Core UX Rules

### 1. Every Interactive Element Must Have 3 States

Minimum state coverage:

- default
- hover or focus
- active or disabled

For touch-only contexts, hover may be absent, but focus and pressed behavior still matter.

Rules:

- state changes must be visible
- disabled states must explain why if the action matters
- focus styles must not be removed without replacement

### 2. No Action Without Feedback

Every meaningful action must show one of the following:

- loading
- success
- error
- progress
- queued state

Users should never wonder:

- did it click
- did it save
- is it still loading
- did it fail silently

### 3. Forms Must Validate Inline

Do not wait until submit to reveal preventable errors.

Preferred behavior:

- validate required presence at the right moment
- validate format once the user has provided enough input
- validate cross-field rules clearly
- preserve the user’s entered values on error

Avoid punitive validation that fires too early.

### 4. Error Messages Must Explain the Problem and the Fix

Every error should answer:

- what went wrong
- where it happened
- how to fix it

Bad:

- `Invalid input`

Better:

- `Enter a valid work email address like name@company.com.`

### 5. CTA Hierarchy Must Stay Simple

Per screen:

- one primary CTA
- one secondary CTA maximum

Additional actions should be:

- tertiary
- grouped in menus
- visually quieter

Do not let five buttons compete equally.

### 6. Touch Targets Must Be at Least 44x44px

This applies to:

- buttons
- icon buttons
- toggles
- tabs
- pagination controls
- close actions

If visual size must stay smaller, increase the hit area invisibly.

### 7. Reading Flow Must Match the Screen’s Job

Use:

- F-pattern for content-heavy pages
- Z-pattern for short persuasive layouts with one major CTA path

Rules:

- keep headings scannable
- front-load meaningful words
- use grouping to reduce visual noise

### 8. Navigation Must Stay Cognitively Light

Do not put more than `7` top-level items in a navigation menu unless there is a compelling structural reason.

If there are more:

- group them
- collapse them
- redesign the IA

### 9. Modals Are for Critical Decisions, Not General Information

Use modals when:

- the user must confirm a destructive action
- the task is short and isolated
- context switch cost is low

Do not use modals for:

- long-form reading
- complex multi-step tasks
- information that could live inline

### 10. Empty States Are Design Surfaces

Every empty state should do at least one of the following:

- explain why the area is empty
- teach the next step
- encourage setup
- provide a relevant action
- reduce anxiety

Do not ship blank containers with a lonely icon and no guidance.

## Flow Design Rules

Every user flow must answer:

- what starts the flow
- what the user is trying to accomplish
- what can block them
- how success is confirmed
- how failure is handled
- how they leave the flow safely

Map happy path and unhappy path.

Do not design only for the ideal case.

## Navigation Rules

Navigation should reflect user mental models, not org charts.

Rules:

- label destinations by outcome, not internal terminology
- keep top-level items stable
- show current location clearly
- avoid burying critical tasks more than `3` levels deep
- use search when item volume is too large for simple browsing

For sidebars:

- group related items
- keep labels concise
- avoid equal visual weight for every item

For mobile navigation:

- keep the primary action visible
- do not hide essential account or cart actions
- avoid giant accordion menus with unclear depth

## Form Design Rules

Forms should feel progressive, not adversarial.

Rules:

- ask only for required information
- use a single-column layout unless a short, obvious pair belongs together
- place labels outside fields, not as placeholder-only labels
- keep helper text near the field
- show validation near the relevant input
- preserve data after validation failure
- support paste, autocomplete, and password managers

For multi-step forms:

- show progress
- let users move back safely
- save drafts when the flow is long
- keep each step meaningful

## Feedback System Rules

Feedback should be:

- immediate
- specific
- proportionate
- dismissible when appropriate
- persistent when the consequence matters

Use:

- inline feedback for field-level issues
- toasts for lightweight confirmation
- banners for broader system states
- dialogs only when a decision is required

## State Design Rules

Every significant screen should define:

- default state
- loading state
- empty state
- partial-data state
- error state
- success state where relevant

Do not treat these as afterthoughts.

They are part of the product.

## Accessibility Rules

Accessibility must shape interaction from the beginning.

Required interaction support:

- keyboard navigation
- visible focus order
- semantic controls
- meaningful labels
- clear error association
- non-color-only feedback
- appropriate motion reduction

Do not use ARIA as a substitute for semantic HTML.

Use ARIA only when native semantics are insufficient.

## Accessibility Checklist

- [ ] WCAG 2.1 AA is treated as the minimum standard.
- [ ] All images have descriptive alt text when informative.
- [ ] Decorative images use empty alt text.
- [ ] Color contrast is at least `4.5:1` for normal text.
- [ ] Color contrast is at least `3:1` for large text and UI indicators where applicable.
- [ ] Keyboard navigation is fully functional.
- [ ] Focus indicators are visible and clear.
- [ ] ARIA roles are used correctly and not overused.
- [ ] No information is conveyed by color alone.
- [ ] A skip navigation link is present on long or content-heavy pages.
- [ ] Error states are announced accessibly when relevant.
- [ ] Form fields have associated labels and descriptions.

## Interaction Design Pattern: Optimistic UI Updates

Use optimistic UI when:

- the action is common
- the success rate is high
- rollback is manageable
- fast perception matters

Examples:

- liking an item
- marking a task complete
- reordering lightweight data

Rules:

- update the UI instantly
- preserve the previous state for rollback
- show pending status subtly
- revert clearly on failure

Do not use optimistic UI for:

- destructive operations with high risk
- payments
- permission changes
- anything that would create trust damage if reverted often

## Interaction Design Pattern: Skeleton Screens vs Spinners

Use skeleton screens when:

- layout is known
- content blocks are predictable
- loading takes more than a brief moment

Use spinners when:

- the waiting area is small
- structure is unknown
- there is a short blocking action

Rules:

- do not show both skeleton and spinner for the same region
- do not keep a spinner forever without timeout messaging
- if loading exceeds expectation, escalate to text that explains delay

## Interaction Design Pattern: Toast Notifications

Use toasts for:

- lightweight confirmations
- non-blocking status updates
- reversible actions with undo

Rules:

- keep copy short
- place them consistently
- auto-dismiss only low-risk notices
- allow manual dismissal
- never hide critical errors only in a toast

Good toast:

- `Project saved.`

Better toast with action:

- `Project archived. Undo`

## Interaction Design Pattern: Confirmation Dialogs

Use confirmation dialogs for:

- destructive actions
- irreversible actions
- high-impact changes

Rules:

- state the consequence clearly
- label the destructive action directly
- keep the safe action obvious
- do not ask users to confirm routine actions repeatedly

Bad:

- `Are you sure?`

Better:

- `Delete this invoice permanently? This cannot be undone.`

## Interaction Design Pattern: Infinite Scroll vs Pagination

Choose infinite scroll when:

- the user is browsing casually
- discovery matters more than exact location
- items are homogeneous
- position memory is acceptable

Choose pagination when:

- users need orientation
- results need sharable URLs
- users compare across pages
- footer access matters
- performance needs tighter control

Choose load more when:

- you want simpler implementation than infinite scroll
- users benefit from progressive disclosure
- the list is long but not endless

## Decision Matrix: Infinite Scroll vs Pagination

| Context | Best Choice | Why |
| --- | --- | --- |
| Social feed | Infinite scroll | Continuous browsing is expected |
| Product listing with filters | Pagination or load more | Users need location and control |
| Search results | Pagination | URL state and result position matter |
| Activity history | Pagination | Reference and orientation matter |
| Simple gallery | Load more | Good compromise between speed and control |

## Content and Copy Rules

Interaction quality depends on copy quality.

Rules:

- use verbs for actions
- make button text specific
- avoid vague labels like `Submit` when a more precise action exists
- keep helper text anticipatory
- keep error text calm and instructive

Examples:

- prefer `Create account` over `Continue`
- prefer `Send invoice` over `Submit`
- prefer `Try again` over `Error`

## Cognitive Load Rules

Reduce cognitive load by:

- grouping related choices
- revealing complexity progressively
- removing redundant actions
- keeping visual hierarchy obvious
- making status legible at a glance

Do not overload a screen with:

- too many equal-weight cards
- repeated icons with no labels
- stacked banners
- multiple simultaneous prompts

## Empty, Loading, and Error State Rules

For empty states:

- explain why it is empty
- tell the user what they can do next
- offer one relevant action

For loading states:

- indicate that work is happening
- show structure when possible
- avoid layout jumping

For error states:

- explain what failed
- provide retry when appropriate
- preserve user work when possible

## Common UX Anti-Patterns to Avoid

### 1. Mystery Meat Navigation

Navigation uses icons or labels that are unclear without guesswork.

Fix:

- use recognizable labels
- pair icons with text when needed

### 2. Placeholder-as-Label

The only label lives inside the field and disappears when typing.

Fix:

- use persistent external labels

### 3. Modal Abuse

Every secondary task opens a dialog.

Fix:

- keep modals for short critical tasks only

### 4. Dead-End Empty State

The screen is empty and offers no explanation or next step.

Fix:

- add reason, guidance, and one action

### 5. Silent Failure

The action fails but the interface provides no explanation.

Fix:

- show clear error feedback with recovery guidance

### 6. Button Soup

Too many actions compete equally on one screen.

Fix:

- establish one primary CTA and quiet the rest

### 7. Hover-Only Disclosure

Important controls or content appear only on hover.

Fix:

- expose critical actions in accessible, touch-safe ways

### 8. Spinner Prison

Users stare at a spinner with no context or timeout guidance.

Fix:

- use skeletons when structure is known and escalate long waits with text

### 9. Form Hostility

Validation punishes users after submit or wipes their entries.

Fix:

- validate inline and preserve entered values

### 10. Color-Only Status

Success, warning, and error depend only on color.

Fix:

- add text, iconography, and structural cues

### 11. False Primary Action

Secondary actions visually outweigh the most important task.

Fix:

- realign visual hierarchy to user intent

### 12. Ambiguous Success

The system completes an action but the user is not sure what changed.

Fix:

- confirm outcome and update the relevant region visibly

## Review Questions

Before shipping a flow, ask:

- what is the primary user goal here
- is the next step obvious
- what happens if the network is slow
- what happens if the action fails
- can a keyboard user complete the flow
- is the primary CTA unmistakable
- is there any avoidable cognitive clutter
- would a first-time user know what to do

## Output Expectations

Final UX output produced under this skill should:

- make the primary path obvious
- keep the number of decisions low
- provide feedback for every meaningful action
- support keyboard and assistive tech use
- validate forms clearly and inline
- offer calm, instructive error recovery
- use empty states as guidance surfaces
- maintain a clean CTA hierarchy
- avoid modal abuse
- feel confident without being flashy

## Done Criteria

This skill has been applied well when:

- users can complete key tasks without hesitation
- errors are recoverable
- state transitions are clear
- accessibility survives real interaction
- the interface feels lighter and more trustworthy

That is the standard.
