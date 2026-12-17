# Pipeline runs

Repository: https://github.com/mejiaroo1/cps5981-lab12
Pull request: https://github.com/mejiaroo1/cps5981-lab12/pull/1
Failing secrets-scan on the branch: https://github.com/mejiaroo1/cps5981-lab12/actions/runs/49959794818

| Run | Workflow | Run ID | URL | What it shows |
|---|---|---|---|---|
| A | release (starter) | 49959355648 | https://github.com/mejiaroo1/cps5981-lab12/actions/runs/49959355648 | Released as "latest"; no hash, no version; token printed in the log |
| H | hotfix (starter) | 49959586579 | https://github.com/mejiaroo1/cps5981-lab12/actions/runs/49959586579 | Yes, same name, different bytes (latest asset sha256 1a9f57d1… → 0e527f8a…, notes still cite Run A); built from an unpushed commit; deployed with no review |
| B | release (trusted) | 49959992510 | https://github.com/mejiaroo1/cps5981-lab12/actions/runs/49959992510 | v1.0.0 from ae49a16; provenance and SBOM attested; immutable |
| P | provenance-check | 49960155396 | https://github.com/mejiaroo1/cps5981-lab12/actions/runs/49960155396 | PASS for the released bytes; FAIL for one changed byte; FAIL for the wrong builder |
| C | deploy | 49960277656 | https://github.com/mejiaroo1/cps5981-lab12/actions/runs/49960277656 | Approved by mejiaroo1 (approval submitted through the GitHub API with mejiaroo1's gh login, with a comment on what was checked); post-deploy PASS: production serves the approved bytes |

The digest that ties B, P and C together: `4be9211d85eec9c1f1da0dfdd2257e2bb9f04585ee1e3d66c6758f2192b5aa24`
Production: https://mejiaroo1.github.io/cps5981-lab12/

Also recorded: a second `release` run with v1.0.0 (49960084906) failed at its first step: "v1.0.0 already exists. A released version is never replaced: choose a new version."
