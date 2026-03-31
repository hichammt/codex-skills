# Decision Rules

This file is the orchestration brain of `codex-skills`. Read the completed project profile first. Then use the rules in this document to determine the minimum viable set of skills to activate.

## Core Principles

### 1. Think Before Acting

Always read the project profile first.

Never activate a skill based on assumption alone if the repository, route structure, stack, or business goal indicates a different reality.

### 2. Apply the Minimum Viable Skill Set

Use only what the project needs.

Target:

- `1-2` skills for narrow tasks
- `2-3` skills for most real projects
- more than `3` only when the project genuinely spans multiple public, technical, and risk-heavy domains

### 3. Prefer Simplicity Over Complexity

When two solutions solve the same problem, prefer the one that is:

- simpler to implement
- simpler to maintain
- faster to load
- easier to review
- harder to misuse

### 4. Never Over-Engineer

Do not import enterprise-grade process into lightweight work. A static prototype does not need production-grade hardening. A private admin table does not need landing-page-grade storytelling. A backend worker does not need visual design guidance.

### 5. Priority Order

When tradeoffs appear, prioritize in this order:

1. performance
2. UX
3. correctness
4. style

This order applies only when basic security and safety requirements are already satisfied. Security overrides all convenience-driven decisions.

## Skill Definitions

- `frontend-design`: visual implementation, layout systems, responsive behavior, styling architecture, design token usage, media handling, and rendering discipline
- `ui-ux-pro-max`: user flows, feedback states, form behavior, accessibility, information hierarchy, interaction patterns, and cognitive load management
- `seo`: technical SEO, metadata, structured data, crawlability, public discoverability, and SEO-driven performance requirements
- `code-review`: code quality, maintainability, refactoring, readability, testability, dependency discipline, and reviewability
- `security`: secure defaults, validation, auth patterns, secret handling, dependency risk, HTTP security, and OWASP prevention

## Selection Algorithm

Use this exact sequence:

1. Determine if the surface is public, private, or mixed.
2. Determine the primary project type.
3. Determine the primary goal.
4. Determine the risk level.
5. Start with the project-type default skills.
6. Apply goal-based modifiers.
7. Apply risk-based modifiers.
8. Remove skills that do not fit the surface.
9. Resolve conflicts using the conflict rules below.
10. Finalize the smallest skill set that fully covers the work.

## Project-Type Default Matrix

The following table defines the default starting point before goal modifiers are applied.

| Project Type | frontend-design | ui-ux-pro-max | seo | code-review | security | Default Activation Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Landing page / marketing site | Strong | Strong | Strong | Light | Medium | Public persuasion surface; performance, trust, and discoverability matter |
| SaaS dashboard / web app | Medium | Strong | Skip by default | Strong | Strong | Workflow-heavy product surface; SEO usually irrelevant unless marketing/docs are in scope |
| E-commerce store | Strong | Strong | Strong | Medium | Strong | Conversion, trust, and security all matter at once |
| Blog / content site | Medium | Medium | Strong | Light | Medium | Content discoverability and reading quality dominate |
| Portfolio site | Strong | Medium | Medium | Light | Medium | Presentation and credibility matter; SEO is helpful but lighter than blog/e-commerce |
| Internal tool / admin panel | Light | Medium | Skip | Strong | Strong | Operational clarity, permissions, and maintainability dominate |
| API / backend service | Skip | Skip | Skip | Strong | Strong | No meaningful frontend surface unless docs or portal are explicitly included |

## Goal-Based Activation Modifiers

After applying the default project-type mapping, use the primary goal to strengthen, weaken, add, or remove skills.

### If Primary Goal Is Conversion Rate Optimization

Activate or strengthen:

- `frontend-design`
- `ui-ux-pro-max`
- `seo` if the surface is public and traffic acquisition matters

De-emphasize:

- `code-review` unless maintainability debt is blocking delivery

Rules:

- landing page + conversion -> `frontend-design`, `ui-ux-pro-max`, `seo`
- e-commerce + conversion -> `frontend-design`, `ui-ux-pro-max`, `seo`, `security`
- SaaS marketing page + conversion -> `frontend-design`, `ui-ux-pro-max`, `seo`
- internal tool + conversion -> usually reinterpret as workflow efficiency, not marketing conversion

### If Primary Goal Is SEO and Organic Traffic

Activate or strengthen:

- `seo`
- `frontend-design`
- `ui-ux-pro-max` when readability, content hierarchy, or navigation clarity affects discoverability

De-emphasize:

- `ui-ux-pro-max` for low-interaction content pages if the scope is purely technical SEO repair

Rules:

- blog + SEO -> `seo`, `frontend-design`, `ui-ux-pro-max`
- marketing site + SEO -> `seo`, `frontend-design`, `ui-ux-pro-max`
- e-commerce + SEO -> `seo`, `frontend-design`, `security`
- internal tool + SEO -> invalid combination; skip SEO

### If Primary Goal Is Brand Perception and Trust

Activate or strengthen:

- `frontend-design`
- `ui-ux-pro-max`
- `seo` only when the brand surface is public and search matters

Rules:

- portfolio + brand trust -> `frontend-design`, `ui-ux-pro-max`
- marketing site + brand trust -> `frontend-design`, `ui-ux-pro-max`, `seo`
- e-commerce + trust -> `frontend-design`, `ui-ux-pro-max`, `security`

### If Primary Goal Is Developer Experience

Activate or strengthen:

- `code-review`
- `security` if auth, sensitive data, or production systems are involved

De-emphasize:

- `frontend-design`
- `ui-ux-pro-max`
- `seo`

Rules:

- web app + developer experience -> `code-review`, `security`
- admin panel + developer experience -> `code-review`, `security`
- backend service + developer experience -> `code-review`, `security`

### If Primary Goal Is Performance and Speed

Activate or strengthen:

- `frontend-design` for UI surfaces
- `code-review`
- `seo` if public web performance influences discoverability

Conditional:

- `ui-ux-pro-max` if interaction friction is caused by slow, unclear, or blocking UX patterns

Rules:

- marketing site + performance -> `frontend-design`, `seo`, `code-review`
- SaaS app + performance -> `code-review`, `frontend-design`, optionally `ui-ux-pro-max`
- API + performance -> `code-review`, `security`

### If Primary Goal Is Security and Compliance

Activate or strengthen:

- `security`
- `code-review`

Conditional:

- `ui-ux-pro-max` if secure flows depend on good error handling, auth UX, or permission clarity
- `frontend-design` only when frontend implementation details directly affect secure behavior

Rules:

- admin panel + security -> `security`, `code-review`, optionally `ui-ux-pro-max`
- backend service + security -> `security`, `code-review`
- e-commerce + security -> `security`, `code-review`, `ui-ux-pro-max`

## Project Type x Goal Activation Guide

Use the rows below as the final shortcut matrix for the most common combinations.

| Project Type | Conversion | SEO | Brand / Trust | Developer Experience | Performance | Security / Compliance |
| --- | --- | --- | --- | --- | --- | --- |
| Landing page / marketing site | frontend-design, ui-ux-pro-max, seo | seo, frontend-design, ui-ux-pro-max | frontend-design, ui-ux-pro-max, seo | code-review, frontend-design | frontend-design, seo, code-review | security, code-review, frontend-design |
| SaaS dashboard / web app | ui-ux-pro-max, frontend-design, code-review | seo only if a public marketing/docs layer exists; otherwise skip and use code-review + frontend-design | ui-ux-pro-max, frontend-design | code-review, security | code-review, frontend-design, ui-ux-pro-max | security, code-review, ui-ux-pro-max |
| E-commerce store | frontend-design, ui-ux-pro-max, seo, security | seo, frontend-design, security | frontend-design, ui-ux-pro-max, security | code-review, security, frontend-design | frontend-design, seo, code-review, security | security, code-review, ui-ux-pro-max |
| Blog / content site | frontend-design, ui-ux-pro-max, seo | seo, frontend-design, ui-ux-pro-max | frontend-design, ui-ux-pro-max, seo | code-review, seo | seo, frontend-design, code-review | security, code-review, seo |
| Portfolio site | frontend-design, ui-ux-pro-max | seo, frontend-design | frontend-design, ui-ux-pro-max, seo | code-review, frontend-design | frontend-design, code-review | security, code-review, frontend-design |
| Internal tool / admin panel | ui-ux-pro-max, code-review, security | invalid; skip seo and use code-review + ui-ux-pro-max only if navigation/searchability is a local UX problem | ui-ux-pro-max, frontend-design light, code-review | code-review, security | code-review, frontend-design light | security, code-review, ui-ux-pro-max |
| API / backend service | code-review, security | invalid unless public docs portal exists | usually not applicable; if docs portal exists, add seo separately on that public layer | code-review, security | code-review, security | security, code-review |

## Skill-by-Skill Activation Rules

Use these rules to decide whether each skill should be active.

### Activate `frontend-design` When

- there is a user-facing browser UI
- layout quality, responsiveness, or rendering performance matter
- visual hierarchy affects trust or conversion
- CSS architecture or component styling is part of scope

Skip or minimize `frontend-design` when:

- the project is API-only
- the task is purely backend or infra
- the UI is incidental and already constrained by a fixed enterprise design system

### Activate `ui-ux-pro-max` When

- interaction quality matters
- forms, states, flows, empty states, or feedback patterns are in scope
- accessibility is material to usability
- the project includes dashboard or conversion-critical flows

Skip or minimize `ui-ux-pro-max` when:

- the surface is static and purely informational with no meaningful interactions
- the task is narrow technical SEO with no IA or interaction implications
- the project is backend-only

### Activate `seo` When

- the site is public
- organic traffic matters
- content discoverability matters
- product or category pages need schema and crawlability
- metadata, sitemap, canonicals, and indexation are in scope

Skip `seo` when:

- the surface is private or auth-gated
- the project is an internal tool or backend service
- the task has no discoverability component

### Activate `code-review` When

- code quality and maintainability matter
- the system has real production complexity
- the change set affects logic, async flows, performance, or future maintenance
- the project involves teams, reviews, or scaling concerns

Skip or minimize `code-review` only when:

- the task is a throwaway prototype with no production intent

Even then, keep basic readability and safety standards.

### Activate `security` When

- there is auth, user input, file upload, payments, PII, admin access, or privileged actions
- the system is public and dynamic
- the project is an API or backend service
- the task changes request handling, data access, or session/auth logic

Minimize `security` when:

- the project is a low-risk static prototype with no backend, no forms, and no sensitive handling

Do not fully skip security thinking. Just keep it proportional.

## Visibility Overrides

These overrides apply after initial skill selection.

### Public Surface

Public surfaces:

- increase the likelihood of `seo`
- increase the weight of performance and UX clarity
- require stronger trust signals

### Private Surface

Private surfaces:

- usually remove `seo`
- increase the importance of `code-review` and `security`
- prioritize task efficiency over storytelling

### Mixed Surface

If the product has both public and private surfaces:

- split the system mentally into public and private layers
- apply `seo` only to the public layer
- apply `security` strongly to the private layer
- apply `frontend-design` and `ui-ux-pro-max` according to each surface’s needs

## Risk Overrides

### Low Risk

Examples:

- static portfolio
- brochure site
- lightweight prototype

Rules:

- `security` may be light
- `code-review` may be light
- do not add enterprise controls unless there is a real reason

### Medium Risk

Examples:

- marketing site with forms
- CMS-backed public site
- content platform with user input

Rules:

- use `security` proportionally
- keep `seo` active if public
- maintain performance discipline

### High Risk

Examples:

- e-commerce
- SaaS app
- admin panel
- API service
- any system handling PII, payments, uploads, or permissions

Rules:

- `security` becomes mandatory
- `code-review` becomes mandatory
- frontend and UX decisions must support safe behavior, not just visual quality

## Conflict Resolution Rules

When skill guidance appears contradictory, use these rules.

### Rule 1: Security Beats Convenience

If `security` conflicts with `ui-ux-pro-max`, `frontend-design`, or implementation convenience:

- choose the secure solution
- then design the least painful user experience around it

### Rule 2: Simpler and Faster Wins

If `frontend-design` suggests a richer treatment but performance suffers:

- simplify the implementation
- remove non-essential visual complexity

### Rule 3: UX Beats Aesthetics

If `ui-ux-pro-max` and `frontend-design` disagree:

- choose the option that makes the product clearer, more usable, and more accessible

### Rule 4: Public Discoverability Does Not Override Product Logic

If `seo` requests a structural pattern that harms application clarity or creates maintenance debt:

- keep the simpler and more correct structure
- apply SEO within that boundary

### Rule 5: Maintainability Beats Cleverness

If `code-review` flags a pattern as too clever, too large, too implicit, or too fragile:

- refactor toward readability even if the original is shorter

## Anti-Pattern Rules

Codex must never do the following.

- Never apply SEO rules to a private internal tool.
- Never apply full security hardening to a static prototype with no backend, no auth, and no sensitive handling.
- Never use complex animation patterns on a performance-critical page.
- Never add accessibility rules as an afterthought; integrate them from the start.
- Never apply heavy marketing storytelling patterns to operational admin tools.
- Never turn a content site into a JavaScript-heavy app when a simpler render path works.
- Never keep `seo` active just because a site is public if the current task is isolated to backend internals.
- Never ignore `security` on e-commerce, auth, upload, billing, or admin work.
- Never use `frontend-design` to justify layout decisions that reduce task efficiency in dashboards.
- Never let `code-review` become performative bureaucracy on simple, low-risk edits.

## Practical Selection Examples

### Example 1: Public SaaS Homepage

Profile:

- type: landing page / marketing site
- goal: conversion
- visibility: public
- risk: medium

Activate:

- `frontend-design`
- `ui-ux-pro-max`
- `seo`

Use `security` only if forms, auth handoff, or data capture details are in scope.

### Example 2: Customer Dashboard

Profile:

- type: SaaS dashboard
- goal: performance
- visibility: private
- risk: high

Activate:

- `code-review`
- `frontend-design`
- `ui-ux-pro-max`

Also keep `security` active if auth, permissions, or sensitive data are touched.

### Example 3: Internal Moderation Tool

Profile:

- type: internal tool / admin panel
- goal: security and compliance
- visibility: private
- risk: high

Activate:

- `security`
- `code-review`
- `ui-ux-pro-max`

Skip:

- `seo`

Use `frontend-design` only lightly for clarity and layout stability.

### Example 4: Blog Replatform

Profile:

- type: blog / content site
- goal: SEO and organic traffic
- visibility: public
- risk: medium

Activate:

- `seo`
- `frontend-design`
- `ui-ux-pro-max`

### Example 5: Node API With Auth

Profile:

- type: API / backend service
- goal: security
- visibility: private or machine-facing
- risk: high

Activate:

- `security`
- `code-review`

Skip:

- `frontend-design`
- `ui-ux-pro-max`
- `seo`

## Final Sanity Check Before Execution

Before opening any skill file, verify:

- the project profile is filled
- the project type is clear
- the primary goal is explicit
- the visibility is clear
- the risk level is assigned
- the activated skill list is no larger than necessary

If that check passes, open only the relevant `SKILL.md` files and execute.
