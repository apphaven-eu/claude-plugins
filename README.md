# AppHaven Claude Code plugins

Claude Code plugins for working with apps hosted on [AppHaven](https://www.apphaven.eu).
This repository is both the AppHaven-owned plugin **marketplace** (`.claude-plugin/marketplace.json`)
and the home of the plugin source.

## Install

Add the AppHaven marketplace to Claude Code, then install the plugin from it. This is the
direct (custom marketplace) installation route:

```bash
claude plugin marketplace add apphaven-eu/claude-plugins
claude plugin install apphaven@apphaven
```

The same works from inside a Claude Code session:

```text
/plugin marketplace add apphaven-eu/claude-plugins
/plugin install apphaven@apphaven
```

After installing, the plugin's skill walks you through the one-time setup: installing the
[`apphaven` CLI](https://github.com/apphaven-eu/cli) and running `apphaven login` (a browser
approval on `auth.apphaven.eu` that grants read-only access). Setup docs:
<https://docs.apphaven.eu/agent-integration>.

## What the plugin does

The **apphaven** plugin ships one skill. It gives Claude Code read-only visibility into your
AppHaven apps through the CLI — deployment status, build logs, container and crash logs,
variable names (secret values are always masked), security scan findings, and the preview
deployment workflow — plus guidance for writing and validating `apphaven.yaml`.

Remote platform access is read-only by design: the plugin cannot deploy, restart, stop, or
reconfigure anything on AppHaven. Deploys happen through `git push`; everything else stays with a
human in the AppHaven console.

## Repository layout

- `plugins/apphaven/` — the canonical AppHaven plugin (`.claude-plugin/plugin.json` + the
  `apphaven` skill). It is self-contained and can be distributed through multiple marketplaces;
  this repository's marketplace points at it directly.
- `.claude-plugin/marketplace.json` — the AppHaven-owned marketplace manifest.
- `AGENTS-block.md` — for agents without a plugin system (Codex, etc.): the copy-paste block
  published on the docs page.

## Validate

```bash
claude plugin validate . --strict
claude plugin validate ./plugins/apphaven --strict
```
