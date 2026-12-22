---
name: awesome-design-md
description: Choose and apply a ready-made DESIGN.md visual identity from a bundled library of 134 design systems. Use when starting a new UI, setting an art direction, matching a known visual language, or giving coding agents a concrete design system to follow.
---

# Awesome Design MD

This skill bundles a library of 134 `DESIGN.md` files. Each file captures a complete visual identity: colors, typography, spacing, components, and prose rationale.

## When to use it

Use it when the user wants a specific look or needs a starting design system before building an interface. It works well for landing pages, dashboards, portfolios, documentation sites, and product UI.

## Workflow

1. Open `CATALOG.md` and shortlist two or three design systems that fit the brief.
2. Read the matching `design-md/<name>/DESIGN.md` files, focusing on color tokens, typography, spacing, and component rules.
3. Copy the best match into the target project as `DESIGN.md` at the repository root.
4. Adapt the tokens and rationale to the project's brand, accessibility requirements, and content. Do not present the result as an official product of the referenced brand.
5. Tell the coding agent to read `DESIGN.md` before writing UI code and to use its token values instead of inventing new ones.
6. Verify contrast, responsive behavior, and visual consistency after implementation.

## Rules

- Treat the bundled files as design references, not as templates to copy verbatim without checking fit.
- Never imply affiliation with or endorsement by the brands named in the catalog.
- Keep the chosen token names stable once implementation begins.
- If the project already has a `DESIGN.md`, merge deliberately rather than overwriting it.
