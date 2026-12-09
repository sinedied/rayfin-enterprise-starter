<!-- prettier-ignore -->
<div align="center">

<img src="brand/assets/logo.svg" alt="" height="64" />

# Rayfin Enterprise Starter

[![Use this template](https://img.shields.io/badge/Use_this_template-2ea44f?style=flat-square&logo=github)](https://github.com/sinedied/rayfin-enterprise-starter/generate)
[![Rayfin 2.1 or later](https://img.shields.io/badge/Rayfin-%3E%3D2.1-117865?style=flat-square)](https://github.com/microsoft/rayfin)
[![Node.js 22.13 or later](https://img.shields.io/badge/Node.js-%3E%3D22.13-3c873a?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/en/download)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

[Features](#features) • [Prerequisites](#prerequisites) • [Make it yours](#make-it-yours) • [Create an app](#create-an-app) • [Templates](#templates) • [Resources](#resources)

</div>

Branded Rayfin templates for your company.
Every app your teams create starts with your logo, colors, fonts and voice.

## Features

- **One brand, every template**: logo, colors, fonts, corner shape, voice and chart palette live in `brand/` and reach every template.
- **Agent skills**: `customize-brand` applies your design system and `new-template` adds scenario starters.
- **A brand that sticks**: apps built from the templates keep the brand. Their agent guidance forbids new colors, fonts or logos.
- **Versioned releases**: app creators pick a tag, so changes reach them when you release.
- **Team registry**: list the collection in the Rayfin CLI picker and use it by name.

## What's inside

| Path | Purpose |
| --- | --- |
| `templates/rayfin-universal-brand/` | The Rayfin Universal App, ready for your brand |
| `brand/` | Your brand guide and logo files, shared by every template |
| `rayfin-template.yml` | Template list read by the Rayfin CLI |
| `.agents/skills/` | Agent skills that apply your brand and add templates |

## Prerequisites

- [Node.js](https://nodejs.org/en/download) 22.13 or later
- [Rayfin](https://github.com/microsoft/rayfin) CLI 2.1 or later
- A coding agent that loads skills from `.agents/skills/`, such as GitHub Copilot
- A Microsoft Fabric account to run and deploy the apps you create

## Make it yours

1. Select **Use this template** on [sinedied/rayfin-enterprise-starter](https://github.com/sinedied/rayfin-enterprise-starter) to create your copy in your organization.
2. [Customize your brand](#customize-your-brand).
3. [Add starter templates](#add-a-starter-template) for your scenarios.
4. Commit and tag a release, for example `git tag v1.0.0` then `git push --tags`.

> [!IMPORTANT]
> Tag every change you want app creators to get.

### Customize your brand

Open the repository with your coding agent and ask:

```text
Customize the brand
```

The `customize-brand` skill asks for your design system, logo, colors, fonts and tone.
Share links or files. It extracts the values, checks color contrast, shows a summary for approval, then updates `brand/` and every template.

### Add a starter template

Ask your agent:

```text
Create a new template for a sales dashboard
```

The `new-template` skill copies the branded base, applies the capabilities your scenario needs, adds scenario guidance for agents and registers the template.

> [!TIP]
> Customize the brand first. The skill warns you when the brand is not customized yet.

## Create an app

```sh
npm create @microsoft/rayfin@latest my-app -- --template https://github.com/<org>/rayfin-enterprise-starter.git#v1.0.0
```

Pick a template in the list. Add `--template-name <template>` to skip the picker.

From a local clone:

```sh
npm create @microsoft/rayfin@latest my-app -- --template ./rayfin-enterprise-starter
```

> [!NOTE]
> Private repositories use your git credentials. On GitHub, run `gh auth setup-git` once.
> On Windows PowerShell, use `npm.cmd` instead of `npm`.

### Make it your team default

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

> [!NOTE]
> Current limits, as of Rayfin CLI 2.1:
>
> - The built-in **✨ Use default template** choice cannot be replaced. Your collection appears next to it.
> - The Rayfin Copilot plugin always uses the built-in template and ignores registries.

## Templates

| Template | Description |
| --- | --- |
| `rayfin-universal-brand` | Branded Universal App starter. A lean React and Vite workspace that grows into anything while keeping your enterprise brand. |

## Resources

- [Rayfin](https://github.com/microsoft/rayfin): CLI, SDK and documentation
- [Project templates](https://github.com/microsoft/rayfin/blob/main/packages/guide/assets/docs/cli/templates.md): template sources, collections and registries
- [Awesome Rayfin](https://github.com/microsoft/awesome-rayfin): community templates
- [Microsoft Fabric portal](https://app.fabric.microsoft.com): where your apps run
