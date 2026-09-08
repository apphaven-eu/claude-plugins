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
- The `apphaven` CLI gives you read-only visibility. Useful commands
  (all support --json; `apphaven <cmd> --help` is authoritative):
  - `apphaven status <app>`: deployment phase, branch, URL
  - `apphaven build-log <app>`: latest build log (failures are at the tail)
  - `apphaven crash-log <app>`: what to read when a deployment is Failed
  - `apphaven logs <app> --service <svc>`: container output
  - `apphaven variables <app>`: config names (secret values are never shown)
  - `apphaven vulns <app>`: security scan findings — package, installed version,
    and "update to <version>" when a fix is released; bump the dependency (or the
    Dockerfile base image) and push, the next build is re-scanned automatically
  - `apphaven validate`: validate apphaven.yaml before pushing
- Debugging order: status, then build-log (build failed), then crash-log
  (deploy failed), then logs (running but misbehaving), then variables
  (missing config).
- The CLI is read-only: it cannot deploy, restart, or change anything.
  To ship, push to git. Never try to work around this.
- If a command says "Not logged in", run `apphaven login` and let the human
  approve in the browser. Never echo credentials.
- If an endpoint must be reachable without the AppHaven login (an external API,
  a webhook receiver, a health probe), suggest it in apphaven.yaml under
  `auth.public_paths` (`path` + a `reason`) and tell the human what you
  suggested. A suggestion does nothing on its own: a project admin has to add
  it in the console. Check with `apphaven app <name>`. Until it is granted, a
  redirect to the login page on that path is correct, not a bug.
- apphaven.yaml is strictly validated; unknown fields are errors. Reference:
  https://docs.apphaven.eu/reference/manifest (full docs index for agents:
  https://docs.apphaven.eu/llms.txt)
<!-- apphaven:end -->
