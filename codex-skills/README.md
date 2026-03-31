# codex-skills

`codex-skills` is a reusable AI skill library for project intake, decision-making, and execution guidance. It exists so future Codex sessions can classify a project quickly, activate only the right capabilities, and apply consistent senior-level standards without improvising from scratch on every task.

This library is not an app, framework, or website. It is a reference system composed of:

- a project intake layer that identifies what kind of work is in front of us
- a decision layer that determines which skills to activate
- focused skill modules that provide dense, actionable guidance for execution

## Project Status

Status: `v1.0`

This repository is production-ready as a reusable knowledge base and designed to grow through additional skill modules, tighter decision logic, and better project-intake coverage over time.

## Author

This project was made by `hichammt`.

If you publish the repository publicly, keep the attribution visible in this README and in future release notes unless you intentionally change project ownership.

## Why This Exists

Without a structured operating system, AI assistants tend to over-apply best practices, mix incompatible advice, or skip critical context. `codex-skills` prevents that by forcing a repeatable workflow:

1. Read the project context.
2. Assess the project profile.
3. Select the minimum viable set of skills.
4. Apply only the relevant skill modules.

This creates better outcomes because it:

- reduces over-engineering
- keeps recommendations proportional to the project
- preserves performance and simplicity
- makes tradeoffs explicit
- improves consistency across future projects

## How Codex Must Use This Library

Codex must use this library in the following order every time:

1. Open [`project-intake.md`](./project-intake.md).
2. Fill the project profile object before making implementation decisions.
3. Open [`decision-rules.md`](./decision-rules.md).
4. Match the profile against the activation rules.
5. Open only the relevant `SKILL.md` files.
6. Apply the selected skills while respecting conflict-resolution rules.
7. Skip skills that do not fit the current project context.

## Mandatory Operating Rule

Never apply all skills blindly.

Every project must be assessed first. The correct behavior is always:

`read -> assess -> select -> apply`

Never do this:

`open everything -> blend all rules -> hope it fits`

Use the smallest skill set that fully solves the project. In most cases, that means activating only `1-3` skills.

## Navigation Path

When starting a new project or task, navigate the system in this exact order:

1. [`project-intake.md`](./project-intake.md)
2. [`decision-rules.md`](./decision-rules.md)
3. Relevant skill modules inside [`skills/`](./skills/)

Open only the skill files that match the project profile. Do not browse skill modules casually in the middle of implementation unless the project scope changes.

## Available Skill Modules

- [`frontend-design`](./skills/frontend-design/SKILL.md): Visual implementation rules, component structure, CSS systems, responsive layouts, and performance-aware styling.
- [`ui-ux-pro-max`](./skills/ui-ux-pro-max/SKILL.md): User flows, accessibility, interaction design, form behavior, states, feedback systems, and cognitive load control.
- [`seo`](./skills/seo/SKILL.md): Technical SEO, structured data, metadata, crawlability, internal linking, and SEO-related performance requirements.
- [`code-review`](./skills/code-review/SKILL.md): Maintainability, readability, review standards, refactoring guidance, performance checks, and code smell detection.
- [`security`](./skills/security/SKILL.md): Input validation, authentication and authorization, secure defaults, OWASP prevention, headers, secrets, and dependency risk management.

## System Model

The library is organized into three layers.

### 1. Intake Layer

[`project-intake.md`](./project-intake.md) identifies:

- project type
- tech stack
- deployment style
- business goals
- risk level
- operating constraints

It ends in a structured project profile object that Codex must complete before choosing a skill set.

### 2. Decision Layer

[`decision-rules.md`](./decision-rules.md) translates the project profile into action:

- which skills to activate
- which skills to skip
- which skill takes priority in conflicts
- which anti-patterns to avoid

### 3. Execution Layer

Each `SKILL.md` file supplies the working rules, checklists, patterns, and output standards for a specific domain.

## Skill Selection Philosophy

Choose skills based on project reality, not ambition.

Examples:

- A public landing page with acquisition goals usually activates `frontend-design`, `ui-ux-pro-max`, and `seo`.
- An internal admin panel usually activates `code-review` and `security`, with `frontend-design` used lightly and `seo` skipped entirely.
- An API-only backend service primarily activates `code-review` and `security`, with no frontend or SEO skill unless a public developer portal is part of scope.

## Extension Rules

This library is designed to grow over time, but growth must remain disciplined.

When adding a new skill module in the future:

1. Define its purpose clearly.
2. Define when to use and when not to use it.
3. Add activation rules to [`decision-rules.md`](./decision-rules.md).
4. Update the navigation and module list in this README.
5. Ensure the new skill does not duplicate an existing module.

Do not create a new skill just because a topic is interesting. Create one only when it meaningfully changes project decisions or execution quality.

## Intended Use Cases

`codex-skills` is especially useful for:

- fast project triage
- repeated freelance or agency delivery work
- AI-assisted implementation with consistent standards
- cross-project technical reviews
- onboarding future Codex sessions into the same operating model

## Contributing

If you want to improve the library:

1. Start with [`project-intake.md`](./project-intake.md) and [`decision-rules.md`](./decision-rules.md).
2. Keep every skill narrowly scoped and reusable.
3. Update the decision layer whenever a new skill is introduced.
4. Preserve the rule of activating only the minimum viable skill set.
5. Document meaningful changes in [`CHANGELOG.md`](./CHANGELOG.md).

Detailed contribution guidance lives in [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## Versioning

This is `v1.0` of the library.

Version `1.0` is intentionally opinionated, modular, and extensible. It establishes the baseline workflow and the first five reusable skills. Future versions should extend the system without breaking the core operating loop:

`project-intake -> decision-rules -> relevant skill modules`

## Public Repository Notes

This repository is ready to be shared publicly, but there is one intentional omission:

- no license file has been chosen yet

Before broad public reuse, choose a license that matches how you want others to use, modify, and redistribute the project.

## File Structure

```text
codex-skills/
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── README.md
├── project-intake.md
├── decision-rules.md
└── skills/
    ├── frontend-design/
    │   └── SKILL.md
    ├── ui-ux-pro-max/
    │   └── SKILL.md
    ├── seo/
    │   └── SKILL.md
    ├── code-review/
    │   └── SKILL.md
    └── security/
        └── SKILL.md
```

## Quick Start

If a future Codex session needs the shortest correct path:

1. Fill the intake template.
2. Select the project type.
3. Select the primary goal.
4. Check the decision rules.
5. Activate `1-3` matching skills.
6. Execute using the checklists and patterns in those files.

That is the system.
