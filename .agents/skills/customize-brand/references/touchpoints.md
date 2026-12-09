# Brand touchpoints

Every file a brand change touches inside one template. Paths are relative to the template folder.
Templates created with `new-template` share this structure.

## Tokens

`packages/frontend/src/global.css`

- `@theme static`: `--color-brand`, `--color-brand-foreground`, `--color-hover`, plus `--color-data-1` through `--color-data-10` for charts.
- `@theme`: every light color token, `--radius` and the radius scale, `--font-heading`, `--font-base`, `--font-numeric`, `--font-monospace`.
- `@theme`: add `--font-sans: var(--font-base);` and `--font-mono: var(--font-monospace);` so Tailwind base styles use the brand fonts.
- `@layer base`: add `h1, h2, h3, h4, h5, h6 { font-family: var(--font-heading); }`.
- `.dark` block: every dark color token, including `brand`, `brand-foreground`, `hover` and the ten data colors.
- Leave spacing, text, leading, weight and icon scales unchanged.

## Page shell

`packages/frontend/index.html`

- `<title>`: the singular app label.
- `<link rel="icon">`: points to `/favicon.svg`.
- Font `<link>` tags with `preconnect` when fonts load from a CDN. Load weights 400, 500, 600 and 700. Self hosted fonts go in `packages/frontend/public/fonts/` with `@font-face` rules right after `@import 'tailwindcss'` in `global.css`.

## Logo

- `packages/frontend/public/`: add `brand-logo.svg`, `favicon.svg` and, when one exists, `brand-logo-dark.svg` from `brand/assets/`. Delete `fabric-app.svg`.
- `packages/frontend/src/FabricAppMark.tsx`: replace the inline SVG with the brand square mark. Keep the component name, export, `aria-hidden` and `className` so imports stay stable. Use `useId` for gradient or clip ids, and remove the import when none remain.

## Welcome page

`packages/frontend/src/Welcome.tsx`

- The `app-welcome__brand` label next to `<FabricAppMark />`: the plural app label.
- Copy naming the product, such as "What a Fabric App can do" and "Included with every Fabric App": the singular app label.
- Keep "Fabric" where it names the platform, such as "Your Fabric data" or "Shared from your Fabric workspace".

`packages/frontend/src/Welcome.css`

- The three palette blocks at the top hold every raw color: `.app-welcome`, the dark selector and the explicit light selector. The explicit light block repeats the first block. Recompute every value from the brand palette, including the `--welcome-*` tokens, the `--welcome-brand` gradient and the header comment.
- Contrast in each mode: `--welcome-on-brand` on the gradient and `--color-muted-foreground` on the welcome background and muted reach 4.5:1. `--welcome-accent` on `--welcome-tint` reaches 3:1.
- The two `font-family` declarations: use `var(--font-base)` and `var(--font-heading)`.
- Pixel `border-radius` values map to tokens: `1px` and `2px` to `var(--radius-sm)`, `6px` and `7px` to `var(--radius-lg)`, `8px` to `10px` to `var(--radius-xl)`, `12px` to `var(--radius-2xl)`. Keep `50%` and `inherit`.

## Sign-in and errors

`packages/frontend/src/components/auth-gate.component.tsx`

- Both "Fabric App" eyebrow labels: the singular app label.
- The four square decorative grid above the sign-in title: replace with ``<img src={`${import.meta.env.BASE_URL}favicon.svg`} alt="" aria-hidden="true" className="mx-auto mb-4 h-10 w-10" />``.
- "Sign in with your Microsoft account to open this Fabric app.": name the singular app label instead.
- Sign-in button: add `focus-visible:ring-offset-card` so the ring offset matches the card.
- Keep "Sign in with Microsoft" and "Connecting to Fabric…". They name the identity provider and the platform.

`packages/frontend/src/ErrorFallback.tsx`: adjust copy to the brand voice only.

## Identity and docs

- `rayfin-universal-brand` only: set `template.displayName` in `package.json` and `metadata.displayName` in `rayfin-template.yml` to "<Company> Universal App".
- `README.md`: in "The starting view", the sentence about what a Fabric App can do uses the singular app label.
- Keep "Fabric App" in `AGENTS.md`. There it names the platform item agents build.

## Agent guidance

`.agents/skills/app-design/references/brand.md`: the sections of `brand/BRAND.md` without its frontmatter. The intro says every app built from this template follows the guide. Logo rows point to `packages/frontend/public/brand-logo.svg`, the dark variant when present, and `FabricAppMark.tsx`. The favicon row points to `packages/frontend/public/favicon.svg`.

## Tests

- `scripts/generated-app-contract.test.mjs`: the document title test name and assertion use the singular app label.
- Search `packages/frontend/src/**/*.spec.tsx` for every changed string and update matching assertions and test names.
