---
name: ui-components-interactions
description: Specify UI components, controls, interaction states, forms, tables, and feedback behavior for polished frontend implementation.
---

# UI Components and Interactions

Use this skill when defining or reviewing component behavior, control selection, interaction feedback, form UX, table UX, or state coverage.

## Use Controls Semantically

- Icon buttons for common compact actions such as save, download, zoom, undo, redo, close, edit, delete, settings, and share.
- Text buttons for commands that need words to be understood.
- Icon and text buttons for important actions that benefit from both recognition and clarity.
- Toggles or checkboxes for binary settings.
- Segmented controls for two to four quick modes.
- Sliders, steppers, or numeric inputs for numeric values.
- Menus or dropdowns for option sets.
- Tabs for peer views.
- Color swatches for color choices.
- Tooltips for unfamiliar icon-only controls.

Use an existing icon library when available. Prefer standard icons over custom metaphors for common actions.

## Required States

Important controls should define:

- Default
- Hover
- Focus
- Active or pressed
- Disabled
- Loading
- Selected, when applicable
- Error, when applicable

Loading actions should prevent accidental duplicate submissions. Focus states must be visible for keyboard users.

## Forms

Forms should include labels, useful help text, required indicators, field-level errors, validation timing, disabled behavior, submit behavior, save/cancel/reset behavior, and dirty state when relevant.

Place errors near the field. Do not rely on placeholder text as the only label.

## Tables and Lists

For dense data, specify sorting, filtering, search, row density, alignment, row hover/selection, bulk actions, empty/loading/error states, and mobile behavior.

Numeric values should align for comparison. Important identifiers should remain visible on mobile or horizontal scroll where possible.

