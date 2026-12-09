---
status: default
---

# Brand guide

This is the neutral default brand that ships with Rayfin.
Run the `customize-brand` skill to replace it with your company brand.

## Identity

| Item | Value |
| --- | --- |
| Company | Microsoft Fabric |
| App label | Fabric App |
| App family label | Fabric Apps |
| Logo | `assets/logo.svg` |
| Favicon | `assets/favicon.svg` |

Use the logo at its original proportions and colors. Keep clear space around it equal to a quarter of its height.

## Colors

Semantic tokens live in `packages/frontend/src/global.css` in every template.

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `primary` | `#0f6cbd` | `#115ea3` | Main actions and buttons |
| `primary-foreground` | `#ffffff` | `#ffffff` | Text on primary |
| `brand` | `#0f6cbd` | `#115ea3` | Chart fills and brand surfaces |
| `brand-foreground` | `#0f6cbd` | `#479ef5` | Chart lines and brand text |
| `background` | `#ffffff` | `#292929` | Page |
| `foreground` | `#242424` | `#ffffff` | Body text |
| `card` | `#ffffff` | `#292929` | Card surfaces |
| `secondary` | `#fafafa` | `#1f1f1f` | Secondary actions |
| `muted` | `#f0f0f0` | `#141414` | Subtle backgrounds |
| `muted-foreground` | `#616161` | `#adadad` | Subdued text |
| `accent` | `#f5f5f5` | `#3d3d3d` | Highlights |
| `destructive` | `#c50f1f` | `#c50f1f` | Errors |
| `border` | `#e0e0e0` | `#525252` | Borders and inputs |
| `ring` | `#0f6cbd` | `#479ef5` | Focus rings |

## Typography

| Role | Font |
| --- | --- |
| Headings | Segoe UI |
| Body | Segoe UI |
| Numbers | Bahnschrift |
| Code | Consolas |

All fonts are system fonts. Nothing loads from a CDN.

## Shape

Base radius `--radius` is `6px` and equals `--radius-lg`. Cards use `--radius-xl` (`8px`). Buttons and inputs use `--radius-lg`.

## Voice and tone

Clear, friendly and direct. Short sentences. Speak to the user as "you".

## Charts

Chart series use `--color-data-1` to `--color-data-10` from `global.css`. The default uses the built-in visuals palette.
Never set raw colors in a chart.
