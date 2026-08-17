---
name: sye-hms-design-language
description: Apply the source-backed SYE HMS visual language and page patterns to healthcare operations UI while preserving Patient context, task execution, permissions, and responsive web boundaries.
user-invocable: true
---

# SYE HMS design-language skill

## What is inside

This package contains the design rules in `DESIGN.md`, usage and ownership
guidance in `README.md` and `USAGE.md`, the Open Design color/type compatibility
mirror in `colors_and_type.css`, the full light/orange/compact token mirror in
`tokens.css`, focused preview cards under `preview/`, an applied multi-page
launcher under `ui_kits/app/`, and provenance under `source/`.

## Source context

The authoritative product is the original SYE HMS frontend project recorded in
`context/source-context.md`. Within that repository, theme values come from
`packages/theme/manifest/tokens.json`, generic components come from
`packages/ui`, and page composition comes from `apps/hms-web`. This package is
derived documentation and must not become a production dependency.

## When to use this skill

Use it when designing or reviewing an HMS task, Patient, document, registry,
template, notification, MCP, or responsive web surface. Use it to keep a new
page visually and structurally aligned before implementing it in the owning
production location.

Do not use it as evidence that backend integration, permissions, native apps,
desktop installers, accessibility, or clinical approval workflows are complete.

## How to use

1. Read `source/evidence.md`, `README.md`, `DESIGN.md`, and `USAGE.md`.
2. Inspect `tokens.css` and the foundation/component preview cards.
3. Inspect the closest product preview and `ui_kits/app/index.html`.
4. Identify the authoritative production owner before proposing code.
5. Reuse production components and tokens; never copy TSX into this package or
   import this package into production.
6. Preserve Patient identity, permissions, explicit status text, confirmation,
   contained scrolling, keyboard order, and responsive composition.
7. Verify changes at desktop, iPad-width, and mobile web sizes. Keep native
   platform claims separate.

## Design system highlights

- Light near-white planes with charcoal text and quiet grey borders.
- Orange primary action and focus; warm selection tint.
- Gradient 64 px product rail with a 244 px optional context sidebar.
- Compact 32 px table rows, 35 px list rows, and 24/28/32 px controls.
- 44 px touch targets at touch-oriented web widths.
- Patient-centered context, task-centered execution, restrained clinical color.
- Multiple focused page specimens, each labeled with its production source.

## Provenance

Formalized by Open Design from candidate 8f617689-da7d-4f6f-bde1-bba00e0a4479.
