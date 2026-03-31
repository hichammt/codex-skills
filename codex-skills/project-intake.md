# Project Intake

Use this file before selecting any skill module. The purpose of intake is to classify the project accurately enough that skill selection becomes obvious and proportionate.

Never skip intake.

If the project is ambiguous, make the best supported classification using available evidence from:

- repository structure
- framework files
- routes and page types
- CMS configuration
- deployment targets
- user stories
- issue descriptions
- screenshots or design assets

## Intake Workflow

Follow this process in order:

1. Detect the project type.
2. Detect the stack.
3. Detect the primary goal.
4. Detect secondary goals and constraints.
5. Determine whether the artifact is public or private.
6. Assess risk level.
7. Fill the profile object.
8. Only then open [`decision-rules.md`](./decision-rules.md).

## Project Type Detection

Use the following rules to classify the project.

### Landing Page / Marketing Site

Classify as a landing page or marketing site when most of the following are true:

- the site is public
- the primary purpose is persuasion, acquisition, or lead generation
- there are hero sections, feature blocks, testimonials, pricing, FAQs, or CTAs
- SEO and brand perception matter
- conversion is more important than complex application workflows
- pages are mostly content and marketing components, not data-dense app screens

Signals:

- sections like `Hero`, `Features`, `Pricing`, `Testimonials`, `CTA`
- route structure with public pages such as `/`, `/pricing`, `/about`, `/contact`
- analytics, A/B testing, or form capture integrations

### SaaS Dashboard or Web App

Classify as a SaaS dashboard or web app when most of the following are true:

- authenticated user flows are central
- the product contains dashboards, settings, tables, filters, forms, or workflows
- users return repeatedly to complete tasks
- data density and productivity matter more than storytelling
- correctness, performance, and usability matter more than organic search

Signals:

- auth middleware
- protected routes
- components like `Table`, `FilterBar`, `Sidebar`, `Chart`, `Modal`, `Settings`
- API clients, state management, and role-based views

### E-commerce Store

Classify as e-commerce when most of the following are true:

- products, categories, carts, checkouts, and transactions exist
- product discovery and purchase flow are core
- SEO matters for category and product pages
- trust signals and performance directly affect revenue
- structured data is likely required

Signals:

- routes like `/products`, `/collections`, `/cart`, `/checkout`
- payment provider integrations
- inventory, variants, shipping, promotions, reviews

### Blog / Content Site

Classify as a blog or content site when most of the following are true:

- the site is content-first
- articles, categories, tags, authors, and archives are present
- editorial velocity and discoverability matter
- SEO and readability are primary concerns
- interaction complexity is low

Signals:

- routes like `/blog`, `/articles`, `/category`, `/tag`
- markdown or CMS-driven content
- templates for posts and archives

### Portfolio Site

Classify as a portfolio when most of the following are true:

- the primary purpose is credibility, case studies, and personal or studio branding
- there are project showcases, about pages, contact forms, and selected work
- conversion is softer than e-commerce and less structured than SaaS
- storytelling and presentation matter more than operational complexity

Signals:

- routes like `/work`, `/projects`, `/about`, `/contact`
- case-study layouts
- image-heavy presentation

### Internal Tool / Admin Panel

Classify as an internal tool or admin panel when most of the following are true:

- access is restricted to staff or a specific organization
- SEO has no business value
- workflows prioritize efficiency, correctness, permissions, and auditability
- UI polish matters less than clarity and reliability
- sensitive data or operational actions may be involved

Signals:

- admin routes
- role checks
- internal-only deployment
- dashboards for support, ops, finance, moderation, or content ops

### API or Backend Service

Classify as an API or backend service when most of the following are true:

- no significant browser UI is in scope
- the product exposes endpoints, jobs, queues, or background processing
- reliability, correctness, observability, and security dominate
- developer consumers are more important than end users

Signals:

- controllers, routers, workers, queues, schemas, migrations
- OpenAPI specs
- minimal frontend footprint

## Stack Detection

Use repository evidence first, then config files, then dependency manifests.

### React / Next.js / Vue / Svelte

Detect via:

- `package.json` dependencies
- framework config files such as `next.config.*`, `vite.config.*`, `nuxt.config.*`, `svelte.config.*`
- file extensions and component structure

Rules:

- classify as `Next.js` if file-based routing, `app/`, `pages/`, or Next-specific packages exist
- classify as `React` if JSX/TSX exists without Next conventions
- classify as `Vue` if `.vue` files and Vue toolchain are present
- classify as `Svelte` or `SvelteKit` if `.svelte` files or Svelte configs exist

### WordPress / Webflow / No-Code

Detect via:

- WordPress themes, plugins, `wp-content`, PHP templates
- exported Webflow HTML or CMS-specific markers
- repo artifacts that indicate low-code or no-code integrations

Rules:

- if editing theme templates, SEO and content structure often matter
- if the platform constrains layout or code access, choose recommendations that fit the environment

### Custom HTML / CSS / JS

Detect via:

- plain `.html`, `.css`, `.js` files
- no framework runtime
- static hosting structure

Rules:

- prioritize simplicity
- avoid architecture patterns that assume component tooling when it does not exist

### Node.js / Python / Other Backend

Detect via:

- `package.json`, `pnpm-lock.yaml`, `yarn.lock`, `requirements.txt`, `pyproject.toml`, `Pipfile`
- server directories such as `api/`, `server/`, `backend/`, `src/routes`, `app.py`

Rules:

- if backend exists, security and code-review requirements increase
- if auth, billing, file uploads, or admin capabilities exist, security weight increases further

### Headless CMS

Detect via:

- Sanity, Contentful, Strapi, Ghost, Hygraph, Prismic, Directus, or custom CMS clients
- schema folders, content models, or CMS SDKs

Rules:

- headless CMS often means content structure, SEO, preview, and publishing workflows matter
- pair `seo` with `frontend-design` or `ui-ux-pro-max` depending on the user-facing surface

## Goal Detection

Identify the dominant goal first. Secondary goals should still be noted, but the dominant goal drives the initial skill choice.

### Conversion Rate Optimization

Signals:

- lead capture
- demo booking
- checkout completion
- pricing experiments
- CTA redesign
- funnel drop-off concerns

Default implications:

- strong `frontend-design`
- strong `ui-ux-pro-max`
- often `seo` if traffic acquisition matters

### SEO and Organic Traffic

Signals:

- traffic growth
- rankings
- content discoverability
- metadata, schema, sitemap, crawlability concerns

Default implications:

- strong `seo`
- often `frontend-design` for performance and page structure
- often `ui-ux-pro-max` for readability and navigation clarity

### Brand Perception and Trust

Signals:

- premium feel
- credibility gaps
- weak storytelling
- inconsistent visual language
- poor presentation of testimonials, proof, or authority

Default implications:

- `frontend-design`
- `ui-ux-pro-max`
- `seo` only if public discoverability is part of the objective

### Developer Experience

Signals:

- messy codebase
- hard-to-review changes
- maintenance pain
- architecture drift
- inconsistent patterns

Default implications:

- strong `code-review`
- `security` if the system is complex or handles sensitive flows

### Performance and Speed

Signals:

- slow load time
- poor Core Web Vitals
- bloated bundles
- sluggish dashboards
- render thrashing
- expensive queries

Default implications:

- `frontend-design` for browser-facing layout and asset efficiency
- `code-review` for implementation discipline
- `seo` if public site performance affects discoverability

### Security and Compliance

Signals:

- auth concerns
- PII
- payments
- admin actions
- audit requirements
- insecure dependencies
- exposed endpoints

Default implications:

- strong `security`
- strong `code-review`
- sometimes lighter `frontend-design` or `ui-ux-pro-max` if secure UX patterns matter

## Public vs Private Detection

Determine visibility because it affects SEO and UX priorities.

Public:

- reachable by unauthenticated users
- intended for discovery, acquisition, content consumption, or commerce

Private:

- auth-gated
- internal-only
- customer-only product surface
- back-office or operational tooling

Rule:

- never prioritize SEO on private surfaces unless a public documentation or marketing layer is explicitly in scope

## Risk Detection

Assign a risk level:

- `low`: static content, prototype, simple brochure site
- `medium`: public marketing site with forms, CMS, or limited auth
- `high`: SaaS app, e-commerce, admin panel, API service, payments, PII, file uploads, or privileged actions

Risk should influence how strongly `security` and `code-review` are activated.

## Constraint Detection

Capture constraints that affect which advice is appropriate:

- fixed design system
- CMS limitations
- no build step
- strict performance budget
- legacy browser support
- rapid MVP timeline
- accessibility requirements
- compliance requirements
- hosting restrictions

## Skill Selection Hints

These are not final rules. They are quick orientation cues:

- public marketing page: likely `frontend-design`, `ui-ux-pro-max`, `seo`
- internal admin panel: likely `code-review`, `security`, light `frontend-design`
- backend service: likely `code-review`, `security`
- content site: likely `seo`, `frontend-design`, `ui-ux-pro-max`

Final selection must happen in [`decision-rules.md`](./decision-rules.md).

## Fillable Project Profile Template

Copy and fill this object before activating any skills.

```md
# Project Profile

## 1. Basic Identification
- Project name:
- Repository or workspace:
- Date of assessment:
- Assessor:

## 2. Project Type
- Primary type:
- Secondary type, if any:
- Confidence level:
- Evidence used for classification:

## 3. Visibility
- Visibility: public | private | mixed
- Public routes or surfaces:
- Private routes or surfaces:

## 4. Stack Detection
- Frontend stack:
- Backend stack:
- CMS or content system:
- Hosting or deployment clues:
- Key dependencies or frameworks detected:

## 5. Primary Goal
- Primary goal:
- Secondary goals:
- Success metric:
- Business outcome tied to this work:

## 6. Risk and Sensitivity
- Risk level: low | medium | high
- Sensitive data involved:
- Auth or permission model present:
- Payments, uploads, or privileged actions:

## 7. Constraints
- Performance constraints:
- Accessibility constraints:
- Design system or brand constraints:
- Timeline or delivery constraints:
- Platform limitations:

## 8. Recommended Skill Candidates
- Likely skills to activate:
- Likely skills to skip:
- Reasoning:

## 9. Final Activation Decision
- Activated skills:
- Deferred skills:
- Conflict considerations:
- Notes before execution:
```

## Fast Classification Prompt

If time is limited, answer these questions quickly:

1. Is the project public or private?
2. Is the main job persuasion, task completion, content delivery, commerce, or backend processing?
3. What framework or platform is present?
4. What is the single primary goal?
5. What is the risk level?

If those five answers are clear, skill selection should be straightforward.
