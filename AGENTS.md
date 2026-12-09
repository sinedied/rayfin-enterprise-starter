# Agent guide

This repository is a Rayfin template collection carrying one enterprise brand.

## Layout

- `brand/BRAND.md`: brand source of truth. Its frontmatter `status` stays `default` until `customize-brand` runs.
- `brand/assets/`: logo and favicon files.
- `templates/<name>/`: one self contained Rayfin template per folder. Scaffolding copies only this folder, so each template holds its own tokens, logo and brand guide.
- `rayfin-template.yml`: collection manifest. Every template needs an entry.
- `.agents/skills/customize-brand/`: applies the brand to every template.
- `.agents/skills/new-template/`: creates a scenario template from the branded base.

## Rules

- Brand changes go through `customize-brand` and reach every template.
- New templates go through `new-template` and start from `templates/rayfin-universal-brand`.
- Folder name, `package.json` `template.name` and the template `rayfin-template.yml` entry name match.
- Register every template in the root `rayfin-template.yml` and the `README.md` templates table.
- Templates never contain `.agents/skills/rayfin/` or a `mcpServers.rayfin` key. The Rayfin CLI installs them.
- Templates use real `.gitignore` files and ship without lockfiles.

## Validate a template

From the template folder, one at a time:

```sh
npm install
npm run typecheck
npm run build
npm run lint
npm test
```

Skip `npm run test:template`. Some of its checks expect the Rayfin source repository and already fail on the base.

Then remove generated files and scaffold it from the collection:

```sh
git clean -fdX templates/<name>
npx -y -p @microsoft/rayfin-cli@latest rayfin init <temp-folder> --project-name check -t <absolute-path-to-repo> --template-name <name>
```

## Writing style

Docs and skills serve humans first, agents second.
Keep them short. Every word carries meaning.
No dashes or semicolons as sentence punctuation.
