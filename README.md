# Codex Design Skills

Reusable Codex skills for designing and building polished websites, apps, dashboards, design systems, and interactive interfaces.

These skills are written in English and packaged as real Codex skill folders. They are meant to help product teams and developers create more consistent UI without pasting long design guidelines into every task.

## Install

```bash
git clone https://github.com/wuttitarn-16/codex-design-skills.git
mkdir -p ~/.codex/skills
cp -R codex-design-skills/skills/* ~/.codex/skills/
```

Start a new Codex task after installing so the skills appear in the available skill list.

## Included Skills

- `product-design-principles` - product-aware design direction and UI quality judgment
- `ux-workflow-design` - information architecture, navigation, workflows, and states
- `ui-components-interactions` - component behavior, controls, interaction feedback, and forms
- `visual-design-system` - visual foundations for typography, color, icons, cards, and media
- `responsive-accessibility-layout` - responsive behavior, stable layout, text fitting, and accessibility basics
- `website-landing-pages` - websites, landing pages, first viewport rules, hero media, and content sections
- `app-dashboard-ui` - SaaS, CRM, admin, dashboard, and operational UI patterns
- `games-3d-interactive` - games, Three.js, canvas, 3D, and interactive tool design
- `frontend-quality-review` - design and frontend QA checklist before delivery
- `dev-handoff-spec` - developer handoff documents and acceptance criteria
- `design-system-spec` - implementation-ready design system specs with tokens and component rules

## Usage

Invoke a skill explicitly when needed:

```text
$design-system-spec Create a design system spec for this SaaS dashboard.
$website-landing-pages Improve the landing page direction for this product.
$frontend-quality-review Review this UI before delivery.
```

Codex may also select these skills automatically when the task clearly matches their descriptions.

## Notes

These skills are guidance for Codex agents. They do not replace a product brief, brand assets, user research, accessibility review, or real browser verification. For implementation work, pair them with screenshots, code inspection, and responsive testing.

