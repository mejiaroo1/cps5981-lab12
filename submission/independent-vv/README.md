# Independent verification and validation

Release v1.0.0, SHA-256 `4be9211d85eec9c1f1da0dfdd2257e2bb9f04585ee1e3d66c6758f2192b5aa24`, repository https://github.com/mejiaroo1/cps5981-lab12

## Verification: ShipShield repository scan
> **TODO (Oscar):** ShipShield needs a personal account, so this scan has not been run yet. Sign in at https://shipshield.io/app, add `mejiaroo1/cps5981-lab12`, scan, fill in the rows, and save **Download SARIF** here as `shipshield.sarif`.

| Item | Result |
|---|---|
| Security score | TODO |
| Compliance and trust score | TODO |
| Finding tracker | TODO |
| Highest-severity finding | TODO (expected: an advisory against dompurify 3.2.4; see below) |
| Ships in this release? | dompurify 3.2.4 **is** in release-sbom.json, bound to sha256 4be9211d… (confirm against the ShipShield finding) |

Evidence: shipshield.sarif (TODO)

### Supplementary check, run while ShipShield was pending (not a substitute)
I queried the OSV database (api.osv.dev, 2026-12-17) for the two third-party components in `release-sbom.json`; the output is in `osv-sbom-check.txt`.
- **dayjs 1.11.13:** no known advisories.
- **dompurify 3.2.4:** 24 advisories (1 HIGH, 15 MODERATE, 8 LOW).
  - The HIGH one is GHSA-hrxw-jjj6-2g2j / CVE-2026-144292, a SAFE_FOR_TEMPLATES bypass, fixed in 3.5.0.
  - One LOW (GHSA-x4vx-rjvf-j5p4) has no fixed version listed.

dompurify 3.2.4 is inside the bytes that were signed, attested, approved and deployed.

## Validation: CTOScore release-practice assessment
> **TODO (Oscar):** CTOScore needs a personal account. Create the assessment "cps5981-lab12 v1.0.0 release validation". Rate q07–q10 (Engineering Process & Delivery) and q13, q15 (Security & Compliance), using only practices you can point to evidence for: runs B, P, C, PR #1, the production environment, immutable releases and secret scanning. Then fill in the line below and save **Download PDF** here as `ctoscore-assessment.pdf`.

Score: TODO (score and grade), from TODO (share) of the practice bank answered.

TODO: each rated practice, its rating and its evidence

Evidence: ctoscore-assessment.pdf (TODO)

## What each shows, and what neither shows
- **The scan** shows whether the code and the dependencies that ship carry known weaknesses. The OSV check already shows they do (dompurify 3.2.4).
- **The assessment** shows how mature the release practice is, for the share of practices rated.
- **Neither** shows what provenance shows: that these exact bytes came from this repository's `release.yml` at commit ae49a16 and were not changed afterwards.
- **Provenance**, in turn, shows nothing about whether those bytes are safe. The attested, approved v1.0.0 ships a dependency with a HIGH advisory.
