---
name: design-md
description: Author, review, and apply DESIGN.md files that describe a visual identity to coding agents using YAML design tokens and Markdown rationale. Use when creating or updating a DESIGN.md, translating a brand guide into tokens, or making an interface follow an existing DESIGN.md.
---

# DESIGN.md

DESIGN.md is a plain-text format that gives coding agents a persistent understanding of a design system. It combines machine-readable YAML tokens with human-readable Markdown guidance.

## When to use it

Use it when a project needs a durable design source of truth, when translating an existing brand or Figma system into agent-readable rules, or when auditing whether generated UI follows the declared design system.

## Workflow

1. Read `spec.md` for the schema and rules. Skim `PHILOSOPHY.md` for the reasoning behind the format.
2. Start from one of the complete examples under `examples/` when the brief matches its direction.
3. Write the document with a short metadata header, then token groups for color, typography, spacing, radius, elevation, and motion as needed.
4. Add concise rationale after each token group explaining how and when to apply it.
5. Keep token names consistent across references, CSS variables, and component guidance.
6. Check for missing sections, broken token references, duplicate top-level keys, and contrast problems before shipping.
7. Instruct the coding agent to read `DESIGN.md` before changing UI and to update it when the design system changes.

## Rules

- Token values are authoritative; prose explains intent and usage.
- Use one top-level definition per schema key across front matter and interleaved YAML blocks.
- Prefer semantic roles (`primary`, `surface`, `body-muted`) over raw color names inside components.
- Do not invent brand affiliations or copy third-party assets without permission.
