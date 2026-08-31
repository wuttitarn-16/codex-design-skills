# Design System Spec Blueprint

Use this blueprint for a full implementation-ready design system specification. Adapt it to the product type and omit irrelevant sections.

## Product Context

Define the product category, primary users, main jobs to be done, usage frequency, density level, brand tone, accessibility constraints, and existing implementation constraints.

Density guidance:

- Marketing website: visual rhythm, strong media, clear conversion path.
- SaaS/admin/CRM/dashboard: restrained, dense but organized, optimized for scanning and repeated actions.
- Portfolio/brand/product page: the subject must be visible in the first viewport.
- Creative tool/editor: canvas and controls dominate the first screen.
- Game/interactive tool: immediate feedback, clear controls, visible state.

## Foundations and Tokens

Define implementation-friendly token groups:

- `color.*`
- `font.*`
- `text.*`
- `space.*`
- `size.*`
- `radius.*`
- `border.*`
- `shadow.*`
- `z.*`
- `duration.*`
- `ease.*`
- `breakpoint.*`

For each token, include name, value, intended use, and constraints.

## Typography

Specify font family, type scale, weights, line heights, heading usage, body text, labels, captions, metadata, numeric/table typography, wrapping, and truncation.

Avoid viewport-based font scaling. Use `0` letter spacing unless a specific font or brand requires otherwise.

## Color

Define colors by role:

- Background
- Surface
- Raised surface
- Primary text
- Secondary text
- Muted text
- Subtle border
- Strong border
- Primary action
- Primary action hover
- Focus ring
- Success
- Warning
- Danger
- Info
- Disabled

Include contrast notes. For dark mode, define paired tokens rather than simply inverting colors.

## Layout

Specify spacing scale, page max width, gutters, section spacing, panel padding, control gaps, grid columns, sidebar widths, toolbar heights, and mobile layout changes.

Fixed-format elements should define `aspect-ratio` or min/max constraints. Hover, loading, and dynamic labels should not cause layout shift.

## Radius, Border, and Elevation

Keep cards at 8px radius or less unless the existing system says otherwise. Use borders for structure in operational tools. Use shadows sparingly for overlays, menus, modals, and drag states. Do not nest cards inside cards.

## Component Spec Format

For each component, define purpose, anatomy, variants, sizes, states, behavior, accessibility, responsive behavior, usage rules, and acceptance criteria.

Important states:

- Default
- Hover
- Focus
- Active
- Disabled
- Loading
- Selected
- Error

## Core Components

Include only components relevant to the project. Common components include buttons, icon buttons, links, inputs, textarea, select/menu, checkbox, radio, toggle, slider, tabs, segmented control, tooltip, popover, modal, drawer, toast, badge, card, table, list item, pagination, breadcrumb, sidebar, top navigation, toolbar, empty state, and loading skeleton.

## Forms and Validation

Define label placement, required indicators, help text, error text, validation timing, disabled fields, grouping, submit behavior, save/cancel/reset behavior, and dirty state.

Errors should be near the field and written as recovery guidance.

## Tables and Data Views

Define column alignment, default sorting, row density, hover/selected states, bulk selection, search/filter behavior, pagination or infinite loading, empty/loading/error states, and responsive transformation.

Numeric values should align for comparison.

## Responsive and Accessibility

Define desktop, tablet, and mobile behavior for navigation, tables, toolbars, forms, modals, drawers, heroes, and long text.

Include keyboard navigation, visible focus, accessible names for icon-only controls, contrast requirements, field labels, error association, reduced motion, target size, and non-color-only status cues.

## Delivery Checklist

End with token tables, component checklist, page pattern checklist, responsive checklist, accessibility checklist, implementation priority, and concrete open decisions.

