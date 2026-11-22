---
name: apphaven
description: Work with apps hosted on AppHaven. Use when the user asks about an AppHaven deployment (is it deployed/running, on what URL), build failures or logs, container/runtime logs, crashes, app configuration/variables or configuration proposals, or when writing or editing apphaven.yaml. Also use when asked whether there are database schema changes between two commits or versions (the question AppHaven's console suggests before running an older version), or how an app should tell production, previews and restore previews apart (APPHAVEN_ENVIRONMENT). Also use to set up AppHaven access (install the apphaven CLI, log in).
---

# AppHaven

AppHaven hosts applications straight from a Git repository: a push builds the app (from its
Dockerfile) and deploys it on a real URL over HTTPS, with managed PostgreSQL, backups, and login
available as platform features. The deploy model: **push the production branch → production
deploys; push a branch matching the app's preview pattern (default `preview/*`) → it deploys as a
preview on its own URL with its own data.** Your iteration loop is therefore: push, then check
the preview, then merge.

What actually auto-deploys is per-app configuration — check it before assuming.
`apphaven app <name>` prints it as `Auto-deploy:`, one of *Off* (every deploy is a human clicking
in the console), *Production branch only* (a preview branch needs a human to deploy it), or
*Production + preview branches matching "<pattern>" (max N previews)*. When previews are on, name
your branch to match the pattern — that naming **is** the deploy trigger.

The `apphaven` CLI inspects apps and submits configuration proposals for human review.
It cannot approve or apply configuration. It can withdraw its user's own CLI submissions.

## Setup (drive it end to end)

1. `apphaven version` — if the CLI is missing, install it with the installer bundled in this
   skill's `scripts/` folder. It downloads the latest binary from the CLI's GitHub releases and
   verifies its SHA-256 checksum, so show the user the command and get their OK before running it
   (pick by shell):
   - Linux/macOS/WSL: `sh "${CLAUDE_SKILL_DIR}/scripts/install-cli.sh"`
   - Windows PowerShell: `powershell -NoProfile -ExecutionPolicy Bypass -File "${CLAUDE_SKILL_DIR}\scripts\install-cli.ps1"`
2. Run `apphaven login` — but first tell the user: *"a browser tab will open on auth.apphaven.eu
   asking you to approve read access and proposal submission — approve it there."* The command prints the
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
| `apphaven app <name>` | One overview: source repo/branch config, URLs, entry points, per-branch deployments; `source.pollError`/`pollErrorAt` in `--json` |
| `apphaven status <app>` | Deployment phase (`Pending`/`Running`/`Stopped`/`Failed`), branch, and per deployment its entry points (label, `service:port`, access, URLs, removed ones), production `Security:` summary; `--wait` blocks until Running/Failed (`--wait-timeout`, default 10m) |
| `apphaven builds <app>` | Build history: branch, commit, outcome, duration |
| `apphaven build-log <app> [buildId]` | Build log (defaults to the latest build) |
| `apphaven logs <app> --service <svc>` | Container output; `--tail`, `--since`, `--until`, `--follow`; `--branch` picks a preview deployment (default: newest) |
| `apphaven crash-log <app>` | Captured output of a failed deployment's containers; `--branch` as above |
| `apphaven variables <app>` | Variable names + non-secret values (secrets always masked) |
| `apphaven events <app>` | Activity timeline: deploys, build outcomes, config changes; `--limit N` |
| `apphaven vulns <app>` | Vulnerability findings from the latest scan per service of every current deployment (production first, previews labelled `preview <branch>`), with the version to update to; `--history` for past scans, `--scan <id>` for one of them |
| `apphaven proposals create/list/show/open/withdraw` | Submit batches, open human review, read outcomes, or cancel your own CLI request |
| `apphaven validate [file]` | Validate `apphaven.yaml` (defaults to ./apphaven.yaml); `--app <app>` also warns when a deploy would remove a public entry point or one with a name attached |
| `apphaven docs [topic]` | Deep links into the documentation |

If an app name is ambiguous, pass `--project <name>`. `apphaven logout` revokes the grant and
deletes the stored credentials; only run it when the user asks.

## Debugging playbook (in order)

1. `apphaven status <app>` — what phase is it in? A `Warning (since …):` line on top means
   AppHaven's last poll of the repository failed, and pushes may not reach AppHaven. The
   message is the console's own text: it names the cause (repository transferred, renamed or
   deleted, lost access or credentials, missing production branch) and the fix in the console
   (e.g. **Change** or **Reconfigure** on the app's Source page). It can also be a short outage
   that clears on the next successful poll. If the deployment you expect does not appear, pass
   the message and since when on to the user; anyone with developer access can fix it. Under `--json` the warning is on stderr; `apphaven app <app> --json` has it as
   `source.pollError` / `source.pollErrorAt` (null while polls work).
2. Build failed → `apphaven build-log <app>` — the error is at the tail.
3. Deployment `Failed` → `apphaven crash-log <app>` — the containers are gone, this is what they
   said while dying.
4. `Running` but misbehaving → `apphaven logs <app> --service <svc>`; then
   `apphaven variables <app>` for missing/misnamed configuration.
5. Manifest rejected → fix and re-check with `apphaven validate` before pushing.

## Fixing reported vulnerabilities

AppHaven scans every build (and re-scans production nightly against fresh CVE data) using the
SBOM of what was actually built — OS packages and application dependencies. When the user asks
about security findings, or `apphaven status` shows a `Security:` line (production only;
a `Previews:` line under it reports critical/high findings in live previews separately):

1. `apphaven vulns <app>` (or `--json`) — lists the current deployments only (destroyed
   previews are gone), production first; the `DEPLOYMENT` column (and `scan.production` /
   `scan.branch` in JSON) says whether a finding is in `production` or `preview <branch>`.
   Each finding names the vulnerable package, the installed version, and the fix:
   `update to <version>` when a fixed release exists, `not available` when none is released
   yet. Fix production findings; a preview's findings show whether that branch is clean
   before it is merged.
2. Fix what has a fix version: bump the dependency in the repo's manifest/lockfile to at least
   that version, or — for OS packages — update the Dockerfile base image and rebuild.
   `not available` findings usually have no action beyond noting them to the user.
3. Push (preview branch first if the app has previews); the next build is scanned automatically,
   so `apphaven vulns <app>` after the deploy verifies the findings are gone.

The scan covers the app's own dependency tree — treat findings as the platform pointing at the
repo you can edit, not at AppHaven itself.

## Getting a preview in front of the user

The standard way to hand the user a change they can click through:

1. Commit on a branch matching the app's preview pattern (see `Auto-deploy:` in
   `apphaven app <name>`; default `preview/*`) and push it.
2. `apphaven status <app> --wait` — when the new branch's deployment reaches `Running`, give the
   user its URL (with several entry points, the URL of the one your change is about, by label).
3. The user opens the link and signs in with their AppHaven account (previews are
   access-protected by default). **You cannot fetch the preview page yourself** — the login wall
   is by design; never try to get around it. The user is the one previewing.

If no deployment for your branch appears, check `apphaven events <app>`:

- **`Preview limit reached`** — the app is at its preview cap. Nothing is evicted automatically;
  tell the user: *"the app is at its preview limit (N); delete an old preview in the console,
  then I'll push again"* (a fresh push retries — or they can click Deploy on the branch in the
  console). Never suggest which preview to delete or try to free capacity yourself.
- **`Auto-deploy failed`** / a quota error — read the message; it names the fix.
- No event at all — the branch probably doesn't match the pattern; rename and re-push, or ask
  the user to deploy it from the console.

A **restore preview** is a different kind of deployment: a private copy of the app with data
restored from production, made by a human in the console (Backups → Restore…) and named like
*Restore preview 27 Sep*. It does not count towards the preview cap, is never stopped
automatically, and runs until someone deletes it.

Preview lifecycle facts worth relaying when relevant: previews are **not backed up**; a preview
idle for 30 days is stopped but keeps its data, and the next push to the branch resumes it;
**deleting the branch deletes the preview and its data**; merging to the production branch is
what ships the change to production.

## Writing `apphaven.yaml`

The manifest is AppHaven's own schema — **not** docker-compose. Validation is **fail-closed**:
any field the schema doesn't define is an error (there is no compose passthrough, no
`privileged`, no host bind mounts). Always run `apphaven validate` before pushing.

- Top level: `version` (currently `1`), `services` (at least one), `volumes` (only if mounted),
  `auth` (optional, suggestions only — see "Paths that must skip the login" below).
- Service `type: container`: `image` **or** `build` (`dockerfile`, `context`, `args`); plus
  `ports` (list of ints; each port is an entry point with its own public address, see
  "Entry points" below; at most 4 per service and 4 per manifest), `env` (string map), `volumes` (`{name, mount_path}` — `mount_path`
  absolute and canonical), `healthcheck`, `depends_on`.
- Prebuilt `image:` refs: use a specific tag (`ghcr.io/acme/web:1.4.2`, `redis:7.4.1`) or a
  digest (`...@sha256:<digest>`), not `latest` or a bare major. A restore (also a database-only
  rewind) fetches the reference again, so a moving tag brings whatever it points to at restore
  time, not the image production ran. Images built from `build:` are always kept exactly.
- Service `type: postgres`: a managed database — only `version` (`"17"`).
  It takes no `image`/`env`/`ports`; AppHaven provisions engine, storage, credentials, and a
  healthcheck. Storage comes from the deployment's overall budget, not a per-database setting.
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

volumes:
  uploads:
    type: persistent
```

Put the `# yaml-language-server: $schema=…` comment at the top of every manifest you write — it
gives editors (and you) inline validation.

## Entry points: one address per service port

Every `service:port` in `ports` is an **entry point**: it gets its own generated address
(`https://<app>-<label>-p<project>.<region>.apphaven.app`), decided when the entry point first
appears and never changed after: the label is left out when the deploy that creates it has a single
entry point, and a new entry point whose address a removed one still holds gets a short code
instead (`<app>-x7k2qa-p<project>`). It also has its own access setting (private, public, public
previews) and its own public paths.
There is no list of entry points in the manifest and no default one; a service that should only
be reachable inside the app (an internal API, a worker, a cache) declares **no `ports`**, and the
other services still reach it by service name. Previews get the whole set per branch. Example: a
site and its CMS in one repo, `web` with `ports: [3000]` and `cms` with `ports: [1337]`, gives two
addresses; the user makes `web` public and keeps `cms` private.

- **A new entry point is private.** A commit can never make anything public; only a project
  admin can, in the console (or by approving a proposal). The one exception is an app's first
  deploy with a single entry point: it takes the access setting chosen before that deploy. With
  several entry points every one starts private; the order of services never decides access.
- **An entry point is matched on service name + port.** Changing a port (`3000` → `8080`) or
  renaming a service removes the old entry point and creates a new one: a **new address**,
  **private**, with **no chosen name or custom domain attached** (those stay held on the old
  one). Its settings come back if the same `service:port` returns within 30 days. Do not change a
  port or rename a service as a side effect; if you must, tell the user what moves, and run
  `apphaven validate --app <app>` first — it prints `Warning: entry point web:3000 is no longer in
  the manifest; www.example.com will not be attached to anything` when that happens. The deploy
  still proceeds.
- **Limit: 4 ports per service and 4 per manifest.**
- Chosen names and custom domains are attached to one entry point each, by a human in the console
  (Settings > Domains).
- `apphaven status <app>` lists each deployment's entry points with their access and URLs; a
  removed one shows when it went and what it still holds. `publicUrl` in `--json` output is only
  filled while the app has exactly one entry point; read `endpoints[]` instead.

## Where the app is running: `APPHAVEN_ENVIRONMENT`

Every `container` service gets `APPHAVEN_ENVIRONMENT`, set by the platform:

| Value | Deployment |
|---|---|
| `prod` | the production deployment (production branch) |
| `preview` | a branch preview |
| `restore` | a restore preview: a private copy holding **real production data** |

When writing or changing app code, gate real-world side effects on
`APPHAVEN_ENVIRONMENT == "prod"` rather than on hostnames or branch names: sending email, taking
payments, calling webhooks, scheduled jobs and queue/outbox workers, cleanup of storage shared
with production (an S3 bucket, a CDN), anything that contacts the app's users. A restore preview
matters most: it runs with the app's **real variables and secrets** (the same Stripe, SMTP and S3
keys as production) on a copy of production's users and records. Jobs, outbox rows and schedules
that were pending in that copy run again, and a cleanup job comparing the copy's older database
with shared storage can delete files production still uses. The platform does not block this;
only the app's own check prevents it. When you add a worker, scheduler or integration, add the
check in the same change. Don't set this variable in the manifest's `env`;
the platform's value replaces it. The console does not display it, so if the user asks where it
comes from, point to https://docs.apphaven.eu/environment-variables#apphaven_environment.

## "Are there database schema changes between <a> and <b>?"

The console suggests this question on its *Run an older version* restore page: a human wants to
run an older production build **on today's database** (only the app goes back; the data stays).
`<a>` is the older commit, `<b>` the one running now; both are usually 7-character short SHAs.
What they need to know is whether the older code still works against the newer schema. Answer
from the repository; the CLI has no schema or restore commands, and you never restore anything
yourself.

1. **Resolve both commits.** `git rev-parse --verify <sha>^{commit}` for each; if one is unknown,
   `git fetch origin` and retry. Check the order with
   `git merge-base --is-ancestor <a> <b>`; if `<a>` is not an ancestor of `<b>` (history was
   rewritten, or the versions are on different branches), say so and compare anyway.
2. **Find where the schema lives.** Common places:

   | Tool | Where |
   |---|---|
   | Flyway | `**/db/migration/V*__*.sql` (and Java migrations) |
   | Liquibase | `**/db/changelog/**` (changesets inside files: diff contents, not just names) |
   | Rails / ActiveRecord | `db/migrate/*.rb`, `db/schema.rb` or `db/structure.sql` |
   | Django | `*/migrations/*.py` |
   | Alembic | `alembic/versions/*.py` or `migrations/versions/*.py` |
   | Prisma | `prisma/migrations/*/migration.sql`, `prisma/schema.prisma` |
   | Drizzle | `drizzle/*.sql` |
   | Laravel | `database/migrations/*.php` |
   | EF Core | `**/Migrations/*.cs` |
   | golang-migrate, goose, dbmate, Knex, TypeORM, Sequelize | `migrations/`, `db/migrations/`, `*.up.sql` |

   Then `git diff --name-status <a> <b> -- <those paths>`. When unsure where they are:
   `git diff --name-status <a> <b> | grep -i -E 'migrat|schema|changelog|\.sql$'`.
   Also look for schema changes made from code rather than migration files:
   `git diff <a> <b> | grep -i -E 'create table|alter table|drop (table|column)|rename|ddl-auto|synchronize|automigrate'`
   (ORM auto-sync such as `spring.jpa.hibernate.ddl-auto=update`, TypeORM `synchronize: true` or
   GORM `AutoMigrate` changes the schema at startup without a migration file).
3. **Read every added or changed migration** (`git show <b>:<path>`) and judge it from the older
   code's point of view:
   - Usually compatible: new tables, new nullable columns or columns with a default, new
     indexes, new views.
   - Breaks the older code: dropped or renamed tables and columns it still uses; a new `NOT
     NULL` column without a default that its inserts don't fill; changed column types; new
     constraints its writes violate; data rewrites it would misread (changed enum values, data
     moved between tables).
   - Also flag migration files that were **edited or deleted** instead of added, and check how
     the migration tool reacts to a database that is ahead of the code. Some tools refuse to
     start (for example Alembic cannot locate the newer revision); Flyway ignores newer applied
     migrations by default but not when `ignoreMigrationPatterns` has been changed. An app that
     runs migrations at startup fails to boot in that case.
4. **Answer** with yes/no first, then one line per schema change (file, what it does, compatible
   or not with the older code, and why). Recommend:
   - no changes, or only compatible ones: running the older version is safe for the schema;
   - anything breaking or uncertain: run the older version as a **restore preview** first
     (console: Backups → Restore…; a human does it), or choose *Go back to before a deploy*,
     which also returns the data to its state before that deploy and deletes later changes.
     That trade-off is the human's decision; state it, don't make it.

   If you found no migrations and no schema code, say where you looked instead of claiming there
   are none.

## Propose configuration changes

Read `apphaven app <app>` and `apphaven proposals list <app>` first. For changes that need review
now, gather related operations into one JSON file with a title and individually reviewable items.
Every item has `id`, `type`, `value`, and a short `reason`. Example:

```json
{
  "title": "Allow Stripe delivery",
  "items": [{
    "id": "stripe-webhook",
    "type": "public_path.add",
    "value": {"path": "/webhooks/stripe"},
    "reason": "Stripe must reach this endpoint. The handler verifies Stripe signatures."
  }]
}
```

1. Submit with `apphaven proposals create <app> --file changes.json --open`.
2. The CLI generates, saves, and prints a request ID before sending. Retain it. After a timeout,
   reuse it with `--request-id <printed-request-id>` and the same file/app. Do not invent random
   IDs or run create without the original ID as a retry; that creates a new batch.
3. Give the human the returned review URL. Browser-opening failure does not mean submission failed.
   The human approves or declines selected items there. Never click approval on their behalf,
   automate those clicks, or call console decision endpoints as a workaround.
4. Read outcomes with `apphaven proposals show <app> <proposal-id> --json` when continuing.
   Unselected items remain pending; a closed batch does not imply every item was approved.
   Respect declines and avoid repeated polling while the user is reviewing.

Supported operations: `public_path.add`, `public_path.remove`, `access_mode.set`, and
`deploy_policy.set`. Read https://docs.apphaven.eu/proposals for their exact value schemas and limits.
Developers can approve deployment policy in the console; administrators can also approve access
mode and public paths. The CLI cannot approve either, even with an administrator's token.

For recommendations that should travel with the repository, add `proposals` to `apphaven.yaml`
using the same item fields. Preserve each existing logical `id` when editing it. Only the configured
production branch (usually main) is imported. Changed operation/value creates a new version;
reason-only edits, reformatting, and unchanged commits do not ask again. Accepted/declined versions
are remembered across removals and reverts. Removing an item never undoes accepted configuration.
Do not rename IDs to repeat a declined request. Run `apphaven validate` before pushing; proposal
errors are import/authoring errors and do not block an otherwise valid workload deployment.
Avoid submitting the same recommendation through both CLI and manifest.

Cancel a mistaken pending CLI submission with `apphaven proposals withdraw <app> <proposal-id>`;
repeat `--item <id>`, using the item id from the batch file, to select a subset. This is allowed only for CLI batches submitted by the
same authenticated subject. Manifest recommendations and other users' batches require a human
with the setting's edit permission in the console. Never bypass that boundary through browser
or direct-API automation. Withdrawal never undoes an approval.

## Paths that must skip the login

Use `public_path.add` with a reason explaining how the endpoint authenticates callers. Exact paths
and a trailing `/*` prefix are supported, maximum 128 characters and 10 active paths. Public paths
are per entry point: with several, name it in the value, `{"path": "/api/*", "service": "cms",
"port": 1337}` (`port` needs `service`; with `service` alone it is offered on every entry point of
that service; with neither, on every entry point, and the reviewer picks one).
The `auth.public_paths` suggestions in `apphaven.yaml` take the same optional `service` and
`port` fields:

```yaml
auth:
  public_paths:
    - path: /api/*
      service: cms        # optional: must be a service that declares ports
      port: 1337          # optional: needs service, must be one of its ports
      reason: Content API, read by the mobile app with its own API keys
```
 Requests to
an exempt path have no AppHaven identity header; the app must authenticate them itself.
Approval saves configuration, but access-mode and path changes take effect only on each branch's
next deployment. A login redirect before approval or that deployment is expected, not a bug.

## Hard boundaries

Proposal submission and withdrawal are the CLI's only configuration workflow. It cannot apply
settings, deploy, restart, stop, delete an app, restore, or reveal secrets. Restores (going back
to before a deploy, running an older version, rewinding the database, restore previews) are done
by a project admin in the console. Deploys follow the app's configured
Git push policy or a human console action. If the installed CLI lacks proposal commands, update it;
do not invent commands or bypass the review workflow. Use `apphaven <command> --help` as the runtime
reference and `apphaven docs proposals` for the guide.

## Pointers

- Documentation: https://docs.apphaven.eu — agent setup: https://docs.apphaven.eu/agent-integration
- Manifest reference: https://docs.apphaven.eu/reference/manifest
- Whole docs in one fetch: https://docs.apphaven.eu/llms-full.txt (index: /llms.txt)
- Manifest JSON Schema: https://docs.apphaven.eu/schemas/apphaven.schema.json
