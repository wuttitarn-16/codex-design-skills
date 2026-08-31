---
name: design-system-spec
description: Create implementation-ready design system specs for websites, apps, dashboards, and interactive tools, including tokens, components, states, responsive rules, and dev handoff criteria.
---

# Design System Spec

Use this skill when the user asks for a design system, UI kit, frontend design spec, component spec, design tokens, app/website visual system, or a handoff document that helps developers build polished UI without relying on a designer for every decision.

## Goal

Produce a practical design system specification that can guide implementation. It should make visual and interaction choices explicit enough for a developer to build consistent screens, while leaving room to adapt to the user's product, brand, audience, and existing codebase.

## Operating Principles

- Start from the product type and audience: marketing website, SaaS app, CRM, dashboard, mobile app, portfolio, game, or interactive tool should not share the same density, tone, or component emphasis.
- Prefer implementation-ready rules over taste-only language. Convert "make it clean" into sizes, states, spacing, variants, and acceptance criteria.
- Match any existing project conventions first: component library, CSS framework, tokens, icons, breakpoints, typography, and naming patterns.
- Include the minimum useful component set for the requested surface. Do not invent a giant enterprise design system unless the user asks for one.
- Design for real states: default, hover, focus, active, disabled, loading, selected, empty, success, warning, error, and long-content cases.
- Keep accessibility and responsive behavior in the spec, not as afterthoughts.
- Write the output in the user's language unless they request otherwise.

## Workflow

1. Determine the deliverable: full design system spec, tokens only, component specs, page-level UI rules, audit of an existing system, or dev handoff.
2. If building a full implementation-ready spec, read [references/spec-blueprint.md](references/spec-blueprint.md) and use it as the structure.
3. Inspect any provided code, mockups, screenshots, brand notes, or existing guidelines before inventing new rules.
4. Define foundations first: typography, color, spacing, radius, elevation, grid, icons, imagery, motion, and accessibility.
5. Define components with variants, anatomy, states, sizing, responsive behavior, and usage rules.
6. Define page patterns and acceptance criteria that QA/dev can verify.
7. End with a clear implementation checklist and any open decisions that still need a human product/design call.

## Output Expectations

For a full spec, include product context, design tokens, typography, color, spacing, radius, elevation, layout, icon and media rules, component specs, forms, tables, navigation, responsive rules, accessibility, page patterns, QA criteria, and dev acceptance checklists.

For a narrower request, include only the relevant sections and state what was intentionally left out.

## Important Constraints

- Do not create a decorative one-note palette. Include functional color roles and enough contrast for real UI work.
- Do not specify card-heavy layouts for operational SaaS, CRM, admin, or dashboard tools unless the content genuinely benefits from cards.
- Do not put cards inside cards in recommended layouts.
- Do not rely on oversized hero typography inside compact app panels, dashboards, cards, or sidebars.
- Do not use visible UI text to explain basic functionality that should be communicated by layout, controls, or states.
- Do not treat mobile as a shrunken desktop. Specify behavior for navigation, tables, toolbars, dense panels, and long text.
- Prefer standard controls and icons over custom metaphors when the task is common.

