---
name: customize-brand
description: "Use when the user wants to apply, change or update the company brand of the Rayfin templates in this repository: logo, colors, fonts, corner shape, voice, chart palette, or a design system, style guide or brand website to follow. Triggers: customize the brand, rebrand, apply our design system, use our logo and colors, theme the templates. Applies the brand to every template in templates/ at once. Do not use to create a new template (use new-template), to style one app scaffolded from a template, or for regular UI work inside one template."
---

# Customize brand

`brand/BRAND.md` is the source of truth. Every template in `templates/` gets the same brand.

## 1. Read the current state

Read `brand/BRAND.md` and list the folders in `templates/`.
When its frontmatter says `status: customized`, tell the user the current company name and ask what should change.

## 2. Gather brand references

Ask every question in one round. Any item can be skipped.

1. Company name, plus the app label in singular and plural forms, for example "Contoso App" and "Contoso Apps".
2. Brand references: design system or guideline URL, design tokens file, CSS or Tailwind theme, brand PDF, screenshots or website.
3. Logo files. SVG preferred. A square mark for the favicon and small sizes. A variant for dark backgrounds if one exists.
4. Primary, secondary and accent colors when the references lack them.
5. Fonts for headings, body, numbers and code, and their source: Google Fonts, company CDN, self hosted files or system fonts.
6. Shape: sharp, soft or rounded corners.
7. Voice and tone for labels and messages.
8. Chart palette when the brand defines one.

Extract everything possible from the references before asking follow ups.
Never invent a brand value. When one is missing, derive it from known brand colors and flag it as derived.

## 3. Build the token set

Map the brand to every color token in `packages/frontend/src/global.css`, for light and dark mode:
`background`, `foreground`, `card`, `popover`, `primary`, `secondary`, `muted`, `accent`, `destructive`, each with its `-foreground` pair, plus `border`, `input`, `ring`, `brand`, `brand-foreground` and `hover`.

Mapping rules:

- The strongest brand color becomes `primary`, `brand` and `ring`.
- `secondary`, `muted`, `accent` and `hover` are subtle surfaces for secondary buttons and hover states. Derive them as light tints of brand colors in light mode and dark shades in dark mode. Bold secondary and accent brand colors go to the chart palette instead.
- Dark mode gets its own values, never inverted light values.

Contrast rules, checked in both modes with computed ratios:

- 4.5:1 for every text pair: each `-foreground` on its surface, plus `foreground`, `muted-foreground`, `primary`, `brand-foreground` and `destructive` on `background` and `card`.
- 3:1 for `input` and `ring` against `background` and `card`. `border` is decorative and may stay subtle.
- Adjust lightness until every pair passes. Flag adjusted brand colors as derived.

Chart palette, written to `--color-data-1` through `--color-data-10`:

- Start from the brand chart palette in its order, or from brand colors when none exists. Derive missing entries to reach ten, ordered so neighbors alternate stronger and lighter.
- Each color reaches 3:1 against `card` in its mode. Adjust lightness only, never hue.
- Dark mode gets its own ten values.

Shape maps to `--radius`, which equals `--radius-lg`. Multiply every other radius token by the new `--radius` divided by `6px` and round to whole pixels. Keep `none` and `full` unchanged.
Spacing, text size, line height and icon size scales stay unchanged.

## 4. Confirm

Show a short summary: company, labels, logo files, token table with contrast ratios, chart palette, fonts, radius, voice, derived values.
Apply only after the user confirms.

## 5. Write the source of truth

1. Rewrite `brand/BRAND.md` keeping its sections. Add token rows as needed. Set `status: customized` in the frontmatter.
2. Store logos in `brand/assets/`: `logo.svg` for the full logo, `favicon.svg` for the square mark, plus variants. Convert text and strokes to filled paths. Strip scripts and editor metadata. Check each logo on the dark background and ask for a variant when it disappears.
3. Set `metadata.displayName` and `metadata.description` in the root `rayfin-template.yml` with the company name.

## 6. Apply to every template

For each folder in `templates/`, apply every item in [touchpoints](references/touchpoints.md).
Change brand surfaces only. Keep app logic, capability packs and scenario content intact.

## 7. Validate

In each template folder run, one at a time:

```sh
npm install
npm run typecheck
npm run build
npm run lint
npm test
```

Then run the title test:

```sh
node --test --test-name-pattern="document title" scripts/generated-app-contract.test.mjs
```

Fix failures caused by the brand change and rerun the failed gate.
Then run the scaffold check from the root `AGENTS.md` for one template.

With a browser tool, check the sign-in screen and welcome page in light and dark mode. Use `npm run dev` with a signed in Rayfin CLI, or render both screens with mocked auth as the specs do. Without a browser tool, skip it and say so.

## 8. Report

List changed files per template and every derived value.
Suggest a commit and a new release tag so app creators get the brand.

## Gotchas

- `Welcome.css` keeps its own palette, fonts and pixel radii. Global tokens never reach it, so recompute it explicitly.
- Tailwind v4 ignores `--font-base` and `--font-monospace` until `--font-sans` and `--font-mono` point to them.
- `@font-face` placed before `@import 'tailwindcss'` breaks the build.
- Bold brand colors in `accent` or `secondary` break hover contrast. The template uses them as subtle surfaces.
- Renaming `FabricAppMark` breaks imports. Swap its SVG only.
- `npm test` skips `scripts/*.test.mjs`, so run the title test separately. Skip `npm run test:template`. It already fails on the base.
- `npm run dev:frontend` alone shows "missing Rayfin configuration". Use `npm run dev` or mocked auth for visual checks.
