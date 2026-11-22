<!-- apphaven:begin -->
## AppHaven (this app's hosting platform)
- This repo deploys on AppHaven. Pushing the production branch deploys production. Pushing a
  branch that matches the app's preview pattern (default `preview/*`) deploys it as a preview
  on its own URL — the branch name is the deploy trigger. `apphaven app <name>` shows the
  app's actual `Auto-deploy:` setting; check it before assuming.
- Preview loop: push a matching branch, `apphaven status <app> --wait`, hand the human the
  preview URL (they sign in; you cannot fetch the protected page yourself). If no deployment
  appears, `apphaven events <app>` says why: "Preview limit reached" means the human must
  delete an old preview in the console first (nothing is evicted automatically), then push
  again. Previews are not backed up; deleting the branch deletes the preview and its data;
  30 days idle stops a preview (data kept, next push resumes it).
- The `apphaven` CLI inspects apps and submits changes for human review. Useful commands
  (all support --json; `apphaven <cmd> --help` is authoritative):
  - `apphaven status <app>`: deployment phase, branch, and its entry points (label,
    service:port, access, URLs); a `Warning (since …):` line on top means AppHaven's last poll
    of the repository failed and pushes may not reach it: pass the message on to the human, it
    says what is wrong and how to fix it in the console
  - `apphaven build-log <app>`: latest build log (failures are at the tail)
  - `apphaven crash-log <app>`: what to read when a deployment is Failed
  - `apphaven logs <app> --service <svc>`: container output
  - `apphaven variables <app>`: config names (secret values are never shown)
  - `apphaven vulns <app>`: security scan findings of the current deployments, each
    labelled production or preview — package, installed version, and "update to <version>"
    when a fix is released; bump the dependency (or the Dockerfile base image) and push,
    the next build is re-scanned automatically
  - `apphaven validate`: validate apphaven.yaml before pushing; `--app <app>` also warns when
    the deploy would remove a public entry point or one with a name attached
- Debugging order: status, then build-log (build failed), then crash-log
  (deploy failed), then logs (running but misbehaving), then variables
  (missing config).
- Submit configuration proposals with `apphaven proposals create <app> --file changes.json --open`.
  Each item needs a stable id, type, value and reason. Read current settings and pending proposals
  first. The CLI generates a request ID; retain it and reuse `--request-id <printed-request-id>`
  after a timeout or uncertain result. Never invent random IDs or create duplicate retry batches.
- Give the human the review URL. Only humans approve in the console, with the same permissions
  as manual edits: developers can approve deployment policy; administrators can also approve
  access mode and public paths. Never approve via browser automation or direct console requests.
- Read outcomes using `apphaven proposals show <app> <proposal-id> --json`. Unselected items stay
  pending. Respect declines; do not repeat a declined request under a different ID.
- Repository recommendations use `proposals` in apphaven.yaml with id/type/value/reason. Preserve
  IDs when editing. Only the configured production branch (usually main) is imported. Reasons
  and formatting do not reset decisions; changed operation/value creates a new version. Removing
  an item does not undo accepted settings. Do not duplicate recommendations via CLI and manifest.
- `apphaven proposals withdraw <app> <proposal-id>` cancels pending items only in CLI batches
  submitted by the same subject. Use repeated `--item <id>` (the item id from the batch file) for a subset. Other users' batches
  and manifest recommendations require an authorized human in the console, even for admin tokens.
- Public-path and access-mode approval saves settings; each branch must deploy before they take
  effect. A login redirect before that is expected. Explain how public endpoints authenticate callers.
- The CLI cannot apply settings, deploy, restart, or reveal secrets. Deploys follow Git push policy
  or human console action. If login is required, run `apphaven login` and leave browser consent to
  the human. Never echo credentials. Proposal guide: https://docs.apphaven.eu/proposals.
- Every container gets `APPHAVEN_ENVIRONMENT`: `prod`, `preview`, or `restore` (a private
  restore preview: a copy of production data running with the app's real variables and
  secrets, so pending jobs and outbox rows in it would run again). When writing app code, keep
  real-world side effects behind `prod`: email, payments, webhooks, scheduled jobs and queue
  workers, and cleanup of storage shared with production (e.g. an S3 bucket).
- For prebuilt `image:` services, use a specific tag (`app:1.4.2`) or a digest
  (`app@sha256:...`), not `latest`: a restore fetches the reference again, so only an exact
  version brings back the image that ran.
- Restores are done by humans in the console; the CLI cannot restore. Asked "are there
  database schema changes between <a> and <b>?", diff the repo's migrations between those
  commits (`git diff --name-status <a> <b> -- <migrations dir>`) and say which changes the
  older commit's code would not expect.
- Every `service:port` in apphaven.yaml `ports` is an entry point with its own address and
  access setting (at most 4 ports per service and per manifest); a service without `ports` is
  internal. New entry points are private (except on an app's first deploy with a single entry
  point, which takes the access chosen before it; with several, all start private). Changing a port or renaming a service creates
  a new entry point (new address, private, no names attached) and removes the old one, so don't
  do it in passing, and run `apphaven validate --app <app>` first. Public-path suggestions and
  `public_path.add` values may name their entry point with optional `service` and `port`.
- apphaven.yaml is strictly validated; unknown fields are errors. Reference:
  https://docs.apphaven.eu/reference/manifest (full docs index for agents:
  https://docs.apphaven.eu/llms.txt)
<!-- apphaven:end -->
