# Rayfin Enterprise Starter

Branded Rayfin templates for your company.
Every app your teams create starts with your logo, colors, fonts and voice.

## What's inside

| Path | Purpose |
| --- | --- |
| `templates/rayfin-universal-brand/` | The Rayfin Universal App, ready for your brand |
| `brand/` | Your brand guide and logo files, shared by every template |
| `rayfin-template.yml` | Template list read by the Rayfin CLI |
| `.agents/skills/` | Agent skills that apply your brand and add templates |

## Make it yours

1. Copy this repository into your organization, as a fork or a new repository.
2. Customize your brand.
3. Add starter templates for your scenarios.
4. Commit and tag a release, for example `git tag v1.0.0` then `git push --tags`.

Tag every change you want app creators to get.

## Customize your brand

Open the repository with your coding agent, for example GitHub Copilot, and ask:

```text
Customize the brand
```

The `customize-brand` skill asks for your design system, logo, colors, fonts and tone.
Share links or files. It extracts the values, checks color contrast, shows a summary for approval, then updates `brand/` and every template.

Apps built from the templates keep the brand. Their agent guidance forbids new colors, fonts or logos.

## Add a starter template

Ask your agent:

```text
Create a new template for a sales dashboard
```

The `new-template` skill copies the branded base, applies the capabilities your scenario needs, adds scenario guidance for agents and registers the template.
It warns you when the brand is not customized yet.

## Create an app

```sh
npm create @microsoft/rayfin@latest my-app -- --template https://github.com/<org>/rayfin-enterprise-starter.git#v1.0.0
```

Pick a template in the list. Add `--template-name <template>` to skip the picker.

From a local clone:

```sh
npm create @microsoft/rayfin@latest my-app -- --template ./rayfin-enterprise-starter
```

Private repositories use your git credentials. On GitHub, run `gh auth setup-git` once.
On Windows PowerShell, use `npm.cmd` instead of `npm`.

## Make it your team default

Register the collection in `~/.rayfin/template-registries.yml`:

```yaml
registries:
  - name: contoso
    displayName: Contoso templates
    description: Branded starters for Contoso apps
    url: https://github.com/<org>/rayfin-enterprise-starter.git
    ref: v1.0.0
```

It then appears in the `npm create @microsoft/rayfin@latest` picker and works by name:

```sh
npm create @microsoft/rayfin@latest my-app -- --template contoso
```

For a shared workspace, commit the same file as `.rayfin/template-registries.yml` at its root. The CLI reads it when run from that folder.
Update `ref` when you tag a new release.

Current limits, as of Rayfin CLI 2.1:

- The built-in **✨ Use default template** choice cannot be replaced. Your collection appears next to it.
- The Rayfin Copilot plugin always uses the built-in template and ignores registries.

## Templates

| Template | Description |
| --- | --- |
| `rayfin-universal-brand` | Branded Universal App starter. A lean React and Vite workspace that grows into anything while keeping your enterprise brand. |
