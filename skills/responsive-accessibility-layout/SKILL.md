---
name: responsive-accessibility-layout
description: Specify responsive behavior, stable layout rules, text fitting, and accessibility basics for frontend UI.
---

# Responsive Accessibility Layout

Use this skill when a task involves responsive design, mobile layout, layout stability, accessibility, or UI overlap issues.

## Stable Layout

Fixed-format UI elements such as boards, grids, toolbars, icon buttons, counters, tiles, previews, and canvases should define stable dimensions.

Use constraints such as:

- `aspect-ratio`
- `min-width` and `max-width`
- predictable grid tracks
- container-relative sizing
- fixed toolbar heights where appropriate

Hover states, labels, icons, loading text, and dynamic content should not resize or shift the layout unexpectedly.

## Text Fitting

Text must not overflow, overlap, or hide nearby content on desktop or mobile.

For long text, choose deliberate wrapping, shorter labels, layout changes, or truncation with a way to access the full value. Button and card text should still look intentional after wrapping.

## Mobile Behavior

Mobile is not a shrunken desktop. Specify what changes:

- Navigation may become a drawer, bottom nav, or compact menu.
- Tables may become responsive tables, cards, or priority-column lists.
- Toolbars may wrap or move secondary actions into a menu.
- Forms usually stack fields.
- Heroes should keep the subject visible and show a hint of the next section.

## Accessibility Baseline

Include visible keyboard focus, accessible names for icon-only controls, sufficient contrast, real form labels, helpful error messages, adequate target sizes, and non-color-only status cues.

When reviewing implementation, check desktop, tablet, mobile, long content, empty, loading, and error states.

