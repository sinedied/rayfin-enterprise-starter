---
name: new-template
description: Create a new branded Rayfin starter template in this repository for a specific scenario, such as a sales dashboard, an approval workflow or a field service app. Use when the user wants to add, create or scaffold a new template, starter or scenario in the collection.
---

# New template

Create a scenario starter from `templates/rayfin-universal-brand` so it carries the enterprise brand.
Follow the writing style in the root `AGENTS.md` for every text you write.

## 1. Check the brand

Read the frontmatter of `brand/BRAND.md`.
When it says `status: default`, warn the user:

> The brand is still the Rayfin default. Run the `customize-brand` skill first so every template shares one brand. Templates created now keep the default look until `customize-brand` runs.

Ask whether to continue or stop. Stop when the user chooses to brand first.

## 2. Define the scenario

Ask in one round:

1. Template name in kebab-case, unique in `templates/`. Example: `sales-dashboard`.
2. Display name and a one sentence description shown in the template picker.
3. Scenario: what the app does, who uses it and their roles.
4. Data intent: an existing Power BI semantic model, app-owned records, a warehouse or SQL source, file uploads, or sample data for a mock-up.
5. Starting view: keep the branded welcome page or replace it with a scenario shell.
6. Extra guidance for agents building apps from this template: screens, terminology, rules.
7. Base template: `rayfin-universal-brand` unless the user picks another folder in `templates/`.

Then propose capability packs from the data intent and get confirmation:

| Need | Packs |
| --- | --- |
| Power BI semantic model | `connectors`, `analytics`, then `visuals` for charts |
| App-owned records | `data-modeling` |
| Warehouse, SQL database or Lakehouse | `connectors` |
| Uploads, attachments or images | `storage` |
| Charts over sample data or records | `visuals` |
| Trusted actions or external APIs | `functions` |

Storage is still rolling out in Fabric. Before proposing `storage`, ask the user to confirm their target environment supports it.

## 3. Copy the base

Remove generated files from the base, then copy it:

```sh
git clean -fdX templates/rayfin-universal-brand
```

Copy `templates/rayfin-universal-brand/` to `templates/<name>/`.

## 4. Set the identity

- `package.json`: `name` and `template.name` set to `<name>`, `template.displayName`, `template.description` and `description`.
- `rayfin-template.yml`: `metadata.name`, `metadata.displayName`, `metadata.description` and the entry `name`.
- `rayfin/rayfin.yml`: `id` set to `<name>`, `name` set to the display name.

## 5. Apply packs

From `templates/<name>/` run `npm install`, then each confirmed pack with its own command, one at a time, in table row order, left to right within a row:

```sh
npm run pack:add -- <pack>
```

When a pack reports a preserved file or a failure, stop and report it.

## 6. Tailor the template

1. Add a `## Scenario` section to `AGENTS.md` between `## Purpose` and the next section. Cover the scenario, users and roles, data intent, applied packs, entities to model, access rules and the extra guidance. Agents read it before building.
2. Record only facts and rules the user stated. Never add business rules of your own.
3. Leave pack starter files generic, such as the `Item` entity or the starter storage folder, unless the user asks to model scenario entities. Describe the target entities and access rules in the Scenario section instead.
4. Update `README.md`: title, intro paragraph and a short `## Scenario` section listing the applied packs.
5. For a scenario shell, follow "Replacing the welcome" in the template `README.md`. Build the shell with the brand tokens and the `app-design` skill. Show honest loading or empty states. Never invent business values.
6. Keep authentication, the brand tokens and the brand guide unchanged.

## 7. Register

1. Add an entry to the root `rayfin-template.yml` with `name`, `path: templates/<name>` and `description`.
2. Add a row to the templates table in the root `README.md`.

## 8. Validate

In `templates/<name>/` run, one at a time:

```sh
npm run typecheck
npm run build
npm run lint
npm test
```

Skip `npm run test:template`. Some of its checks expect the Rayfin source repository and already fail on the base.

Remove generated files so they stay out of the scaffold, then scaffold from the collection into a temporary folder outside the repository:

```sh
git clean -fdX templates/<name>
npx -y -p @microsoft/rayfin-cli@latest rayfin init <temp-folder> --project-name check -t <absolute-path-to-repo> --template-name <name>
```

In the scaffolded app run `npm run typecheck`, `npm run build` and `npm test`, one at a time.
Delete the temporary folder afterwards.

## 9. Report

Summarize the template name, applied packs, changed files and validation results.
Suggest a commit and a new release tag.
