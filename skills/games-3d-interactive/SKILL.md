---
name: games-3d-interactive
description: Design and verify games, Three.js scenes, canvas experiences, and interactive tools with clear controls, real feedback, and nonblank rendering.
---

# Games 3D Interactive

Use this skill when building or reviewing games, 3D scenes, canvas interfaces, creative tools, simulations, or interactive visual experiences.

## Core Logic

For domains with established rules, physics, parsing, layout, or AI engines, prefer proven libraries instead of hand-rolling core logic unless the user explicitly asks for a from-scratch implementation.

Examples include chess engines, physics engines, graph layout libraries, editor frameworks, and Three.js for 3D.

## 3D and Canvas

3D scenes should be visually central, not hidden inside small decorative preview cards. Verify that:

- The canvas is not blank.
- The camera frames the subject clearly.
- Lighting makes the object or world readable.
- Interactions work, such as rotate, pan, zoom, click, or drag.
- Animation supports orientation or feedback.
- UI overlays do not obstruct important content.

## Game UI

Games should include start/restart, score or progress, player state, win/lose/pause state, clear controls, and mobile-friendly input when mobile is supported.

Interactive tools should include direct manipulation when appropriate, live preview, reset or undo, export/share if useful, presets for fast starts, and complete default/empty/error states.

Always verify real viewports, resizing, slow or missing assets, and touch behavior if relevant.

