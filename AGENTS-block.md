<!-- apphaven:begin -->
## AppHaven (this app's hosting platform)
- This repo deploys on AppHaven. Pushing a branch creates a preview deployment
  on its own URL; the production branch deploys to production.
- The `apphaven` CLI gives you read-only visibility. Useful commands
  (all support --json; `apphaven <cmd> --help` is authoritative):
  - `apphaven status <app>`: deployment phase, branch, URL
  - `apphaven build-log <app>`: latest build log (failures are at the tail)
  - `apphaven crash-log <app>`: what to read when a deployment is Failed
  - `apphaven logs <app> --service <svc>`: container output
  - `apphaven variables <app>`: config names (secret values are never shown)
  - `apphaven validate`: validate apphaven.yaml before pushing
- Debugging order: status, then build-log (build failed), then crash-log
  (deploy failed), then logs (running but misbehaving), then variables
  (missing config).
- The CLI is read-only: it cannot deploy, restart, or change anything.
  To ship, push to git. Never try to work around this.
- If a command says "Not logged in", run `apphaven login` and let the human
  approve in the browser. Never echo credentials.
- apphaven.yaml is strictly validated; unknown fields are errors. Reference:
  https://docs.apphaven.eu/reference/manifest (full docs index for agents:
  https://docs.apphaven.eu/llms.txt)
<!-- apphaven:end -->
