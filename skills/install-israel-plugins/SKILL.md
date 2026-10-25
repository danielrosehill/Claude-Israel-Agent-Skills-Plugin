---
name: install-israel-plugins
category: Meta / Tooling
description: Install Israel plugins (Israel Post, AliExpress Israel, IKEA Israel, Maccabi, Hebrew email): pick from a list, confirm, install.
---

# Install Israel Plugins

Installs the Israel- and Hebrew-specific plugins that ship as separate plugins in the `danielrosehill` marketplace (Israel Post, AliExpress Israel, IKEA Israel, Maccabi Online, Hebrew correspondence and others). The list lives in `data/companion-plugins.yaml` and is the authoritative source; do not enumerate plugins in the README, send users here instead.

For third-party skills by other authors use `discover-israel-skills`. For the short general shortlist use `install-companion-plugins`.

## Procedure

1. Read `data/companion-plugins.yaml`.
2. Check which are already installed:
   ```bash
   claude plugins list 2>/dev/null
   ```
   Match each plugin `name` against the output and label it `installed` / `not installed`.
3. Show the plugins grouped by `category`, as a numbered menu, one line each: `<n>. <displayName> (<name>) - <blurb> [installed|not installed]`.
4. Ask which to install: `all`, `none`, or a comma-separated list of numbers or names. Skip entries already installed unless the user asks to reinstall.
5. Repeat the chosen plugin names back and get an explicit yes. Do not install before it.
6. If the marketplace is not registered (`claude plugins marketplace list` does not show `danielrosehill`), add it once:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins
   ```
7. Install each confirmed plugin:
   ```bash
   claude plugins install <name>@danielrosehill
   ```
8. Run `claude plugins list` again and report the result per plugin. Tell the user to restart Claude Code (or reload plugins) to pick up the new skills.

## What this skill does NOT do

- Install anything without explicit confirmation.
- Uninstall or update plugins.
- Change settings, permissions or MCP configuration.
- Cover plugins by other authors (see `discover-israel-skills`).

## Extending the list

Add an entry to `data/companion-plugins.yaml` with `name`, `displayName`, `category` and a one-line `blurb`. `name` must match the plugin's `name` in the marketplace `marketplace.json`; verify before adding. Reuse an existing category where one fits.
