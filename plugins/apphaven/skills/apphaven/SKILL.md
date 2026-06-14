---
name: apphaven
description: Work with apps hosted on AppHaven. Use when the user asks about an AppHaven deployment (is it deployed/running, on what URL), build failures or logs, container/runtime logs, crashes, app configuration/variables, or when writing or editing apphaven.yaml. Also use to set up AppHaven access (install the apphaven CLI, log in).
---

# AppHaven

AppHaven hosts applications straight from a Git repository: a push builds the app (from its
Dockerfile) and deploys it on a real URL over HTTPS, with managed PostgreSQL, backups, and login
available as platform features. The deploy model: **push a branch → it runs as a preview
deployment on its own URL with its own data → merging to the production branch deploys
production.** Your iteration loop is therefore: push, then check the preview.

The `apphaven` CLI is your read-only window onto the platform. It can never change platform state,
so you can run it freely.

## Setup (drive it end to end)

1. `apphaven version` — if the CLI is missing, install it (pick by shell):
   - Linux/macOS/WSL: `curl -fsSL https://raw.githubusercontent.com/apphaven-eu/cli/main/install.sh | sh`
   - Windows PowerShell: `irm https://raw.githubusercontent.com/apphaven-eu/cli/main/install.ps1 | iex`
2. Run `apphaven login` — but first tell the user: *"a browser tab will open on auth.apphaven.eu
   asking you to approve read-only access — approve it there."* The command prints the
   authorization URL too (in case the browser doesn't open from this shell) and blocks until the
   user approves (default timeout 5 min).
3. Confirm with `apphaven whoami`.

Running `login` yourself is safe by design: tokens are written straight to the CLI's credentials
file and **never appear in command output**. The browser approval is the user's step.

- If any command answers `Not logged in. Run "apphaven login".` — the grant was revoked or
  expired; redo step 2.
- **Headless or firewalled environment** (SSH box, container, sandbox — the browser can't reach
  this machine): don't run `login` yourself; the fallback needs an interactive paste. Ask the user
  to run `apphaven login --manual` in their own terminal, open the printed URL on any device, and
  paste the code the approval page shows.

## CLI quick reference

Every command supports `--json`. `apphaven <cmd> --help` is the runtime truth if this list and the
installed CLI disagree.

| Command | What it answers |
|---|---|
| `apphaven projects` / `apps` | What exists, and the ids/names other commands take |
| `apphaven app <name>` | One overview: source repo/branch config, URLs, per-branch deployments |
| `apphaven status <app>` | Deployment phase (`Pending`/`Running`/`Stopped`/`Failed`), branch, URL; `--wait` blocks until Running/Failed |
| `apphaven builds <app>` | Build history: branch, commit, outcome, duration |
| `apphaven build-log <app> [buildId]` | Build log (defaults to the latest build) |
| `apphaven logs <app> --service <svc>` | Container output; `--tail`, `--since`, `--follow` |
| `apphaven crash-log <app>` | Captured output of a failed deployment's containers |
| `apphaven variables <app>` | Variable names + non-secret values (secrets always masked) |
| `apphaven events <app>` | Activity timeline: deploys, build outcomes, config changes |
| `apphaven validate [file]` | Validate `apphaven.yaml` (defaults to ./apphaven.yaml) |
| `apphaven docs [topic]` | Deep links into the documentation |

If an app name is ambiguous, pass `--project <name>`.

## Debugging playbook (in order)

1. `apphaven status <app>` — what phase is it in?
2. Build failed → `apphaven build-log <app>` — the error is at the tail.
3. Deployment `Failed` → `apphaven crash-log <app>` — the containers are gone, this is what they
   said while dying.
4. `Running` but misbehaving → `apphaven logs <app> --service <svc>`; then
   `apphaven variables <app>` for missing/misnamed configuration.
5. Manifest rejected → fix and re-check with `apphaven validate` before pushing.

## Writing `apphaven.yaml`

The manifest is AppHaven's own schema — **not** docker-compose. Validation is **fail-closed**:
any field the schema doesn't define is an error (there is no compose passthrough, no
`privileged`, no host bind mounts). Always run `apphaven validate` before pushing.

- Top level: `version` (currently `1`), `services` (at least one), `volumes` (only if mounted).
- Service `type: container`: `image` **or** `build` (`dockerfile`, `context`, `args`); plus
  `ports` (list of ints), `env` (string map), `volumes` (`{name, mount_path}` — `mount_path`
  absolute and canonical), `healthcheck`, `depends_on`.
- Service `type: postgres`: a managed database — only `version` (`"17"`), `size`, `storage_mb`.
  It takes no `image`/`env`/`ports`; AppHaven provisions engine, storage, credentials, and a
  healthcheck.
- **Interpolation** in `env` values and `build.args`: `${service.<name>.<field>}` (a managed
  service's `url`, `host`, `port`, `user`, `password`, `database`) and `${env.<NAME>}` (a
  console-defined variable/secret). Unresolvable references fail validation. Literal `${` is
  escaped `$${`.
- `depends_on: [{service: <name>, condition: started|healthy}]` — `healthy` requires the target
  to have a healthcheck (managed postgres has one). No cycles. Referencing `${service.db.url}`
  does **not** imply ordering; declare `depends_on` explicitly if the app must wait.
- Healthcheck: `test: ["CMD-SHELL", "<cmd>"]` (or `["CMD", ...]`), `interval`/`timeout` like
  `10s`, `retries`, `start_period`. Durations are `<int>s|m`, bounded 1s–5m.

Common validation errors read like: `service web: unknown field "privileged"` ·
`service web: image or build is required` · `service db: "ports" is not allowed on a postgres
service` · `service web depends_on db (healthy) but db has no healthcheck` ·
`service web: ${service.cache.url} — no service "cache"`. They are written to be actionable —
fix exactly what they name.

Worked example (web app built from source + managed database + persistent uploads):

```yaml
# yaml-language-server: $schema=https://docs.apphaven.eu/schemas/apphaven.schema.json
version: 1

services:
  web:
    type: container
    build:
      dockerfile: Dockerfile
      context: .
    ports:
      - 3000
    env:
      NODE_ENV: production
      DATABASE_URL: ${service.db.url}
    volumes:
      - name: uploads
        mount_path: /app/uploads

  db:
    type: postgres
    version: "17"
    size: small

volumes:
  uploads:
    type: persistent
    size_mb: 10240
```

Put the `# yaml-language-server: $schema=…` comment at the top of every manifest you write — it
gives editors (and you) inline validation.

## Hard boundaries

The CLI is **read-only**. It cannot deploy, restart, stop, change variables or configuration,
delete anything, or reveal secret values — and neither can you through it. Deploys happen via
`git push` (auto-deploy) or by the human in the console. When asked to do any of those, say so
and point at the right path; never attempt workarounds.

## Pointers

- Documentation: https://docs.apphaven.eu — agent setup: https://docs.apphaven.eu/agent-integration
- Manifest reference: https://docs.apphaven.eu/reference/manifest
- Whole docs in one fetch: https://docs.apphaven.eu/llms-full.txt (index: /llms.txt)
- Manifest JSON Schema: https://docs.apphaven.eu/schemas/apphaven.schema.json
