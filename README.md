# AppHaven Claude Code plugins

The public plugin marketplace for AppHaven. Install in Claude Code:

```text
/plugin marketplace add apphaven-eu/claude-plugins
/plugin install apphaven
```

The **apphaven** plugin ships one skill: read-only platform visibility through the
[`apphaven` CLI](https://github.com/apphaven-eu/cli) (status, build/container/crash logs,
variables) plus `apphaven.yaml` authoring and validation guidance. Setup docs:
<https://docs.apphaven.eu/agent-integration>.

For agents without a plugin system (Codex, etc.), [`AGENTS-block.md`](AGENTS-block.md) is the
copy-paste block published on the docs page.
