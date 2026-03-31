# Contributing

Thanks for improving `codex-skills`.

This repository is a reusable decision and execution library, so contributions should make the system clearer, more reliable, and more portable across future projects.

## Project Author

The original project was made by `hichammt`.

Contributions are welcome, but they should respect the structure and intent of the library rather than turning it into a generic notes dump.

## Contribution Principles

- Keep the system modular.
- Keep the decision rules explicit.
- Add the smallest useful change.
- Prefer clarity over novelty.
- Do not create overlapping skills without a strong reason.
- Keep Markdown clean, readable, and easy to scan on GitHub.

## What Good Contributions Look Like

Good contributions usually do one of the following:

- improve the intake process
- make decision logic more precise
- strengthen an existing skill with practical guidance
- add a genuinely distinct new skill
- fix portability, readability, or structure issues
- improve examples so they are more copy-paste ready

## Before Adding a New Skill

Check all of the following first:

- Is the topic already covered by an existing skill?
- Does the new skill change project decisions, or is it just extra advice?
- Can the topic be added to an existing skill without making that skill messy?
- Will the new skill require new activation rules in `decision-rules.md`?

If the answer to the last question is `yes`, update the decision layer in the same change.

## Required Updates for New Skills

If you add a new skill, also update:

- `README.md`
- `decision-rules.md`
- any examples that refer to the active skill set

Do not add a skill file without integrating it into the orchestration system.

## Style Guidelines

- Use clear, direct technical English.
- Prefer operational rules over abstract theory.
- Use Markdown headings with consistent hierarchy.
- Use checkbox format for checklists: `- [ ]`
- Keep examples realistic and copy-ready.
- Avoid filler, vague language, and motivational fluff.

## Pull Request Guidance

Prefer small pull requests.

Ideal PR shape:

1. one focused improvement
2. clear rationale
3. matching updates across docs if structure changes

If you make a structural change, explain:

- what changed
- why it changed
- which files were intentionally updated

## Quality Bar

Before submitting, verify:

- links work with repo-relative paths
- file structure in the README is accurate
- new guidance does not contradict existing decision rules
- examples are syntactically valid
- spelling and formatting are clean

## What to Avoid

- dumping generic advice into skill files
- creating duplicated decision logic
- adding machine-specific paths
- adding legal or licensing changes casually
- making the system broader but less actionable

## Release Hygiene

For meaningful updates:

- add an entry to `CHANGELOG.md`
- use concise release notes
- preserve attribution to `hichammt` unless maintainership intentionally changes

Thanks for helping keep the project sharp and useful.
