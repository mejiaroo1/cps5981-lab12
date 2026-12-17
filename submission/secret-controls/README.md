# Secret controls

Repository: https://github.com/mejiaroo1/cps5981-lab12

## 1. Platform controls are on
| Control | Evidence |
|---|---|
| Secret Protection (secret scanning) | `settings-api.json` (GET /repos/mejiaroo1/cps5981-lab12: `secret_scanning: enabled`). Screenshot: `secret-protection-settings.png`, if added. |
| Push protection | `settings-api.json` (`secret_scanning_push_protection: enabled`), enabled 2026-12-16 before Run A |
| Blocking gitleaks check | secrets-scan run 49959794818 failed on the finding (https://github.com/mejiaroo1/cps5981-lab12/actions/runs/49959794818); the pull request run passed after revocation (https://github.com/mejiaroo1/cps5981-lab12/pull/1) |

## 2. The finding
- gitleaks fingerprint: `6ab44eab2161272f02a43d41fc8e9839495fbc4d:config/app.env:generic-api-key:5`
- Where it was readable:
  - `config/app.env` in the public commit 6ab44ea, and so in every clone and fork;
  - the public Run A log (49959355648, step *Load configuration*), which printed the first 16 characters;
  - the live site at https://mejiaroo1.github.io/cps5981-lab12/app.env (HTTP 200, full value);
  - inside the released `cougar-advising.tar.gz` on `latest`, which `build/build.sh` copies `config/app.env` into;
  - and again in the Run H rebuild and redeploy (49959586579).

## 3. The lifecycle
| Step | What was done |
|---|---|
| Externalized | Removed from `config/app.env` and from the build; it no longer ships in the artifact or the website |
| Scoped | Environment secret on `production`, readable only by a job in that environment, after a named approval |
| Rotated | New value stored 2026-12-16 (21:29 EST; `DEPLOY_TOKEN` environment secret created 2026-12-17T02:29:54Z) |
| Audited | Every consumer: release.yml "Load configuration" step (sourced app.env and printed the token prefix to a public log); build/build.sh (copied config/app.env into the artifact, so the token shipped in every release asset); deploy.yml (published the artifact, and with it /app.env, to GitHub Pages); hotfix.yml (rebuilt and re-published it); after the change, only deploy.yml's `approve` job reads `secrets.DEPLOY_TOKEN`, inside `production`; outside the repository, whatever service issued the `cgr_live_` token, and anyone who copied it from the commit, log or site (that consumer is the one rotation is meant to break) |
| Revoked | Yes, revoked before anything else: treated as revoked at its issuer first. The token is a fake lab value with no real issuer, so this records the step that comes first in a real system. Only then was the fingerprint added to `.gitleaksignore` |

## 4. Why deleting the line was not enough
Deleting the line changes the next commit, not the past. The token stays in commit 6ab44ea, which is public and cloned. It is in the public Run A log, in the `latest` release asset that Run A published and Run H replaced, and it was served at /app.env to anyone. Each of those copies is outside the reach of a new commit. Only revocation at the issuer ends the exposure, because it makes every copy worthless. Rotation gives the legitimate consumer a new value, and scoping it to `production` limits who can read the new one. The `.gitleaksignore` entry lists the historic finding only because it is revoked; an ignore entry for a live token would be a cover-up.
