# Provenance record

Release v1.0.0, artifact `cougar-advising.tar.gz`, SHA-256 `4be9211d85eec9c1f1da0dfdd2257e2bb9f04585ee1e3d66c6758f2192b5aa24`
Checked by provenance-check run 49960155396: https://github.com/mejiaroo1/cps5981-lab12/actions/runs/49960155396

| Case | File | Expected | Result |
|---|---|---|---|
| The released bytes, builder constrained to release.yml | verify-pass.txt, verify-pass.json | verifies | PASS. Signed by https://github.com/mejiaroo1/cps5981-lab12/.github/workflows/release.yml@refs/heads/main |
| The same bytes plus one byte | verify-fail-tampered.txt | fails | `Error: HTTP 404: Not Found (https://api.github.com/repos/mejiaroo1/cps5981-lab12/attestations/sha256:b27de64f7558d712627f15d98a8f93cd8e418105a9023c17c1dbb42972041c3b?...)`. One added byte gives a new digest, b27de64f…, and no attestation exists for it, so there is nothing to verify. |
| The right bytes, but demanding hotfix.yml as builder | verify-fail-wrong-builder.txt | fails | `Error: verifying with issuer "sigstore.dev"`. The attestation for 4be9211d… exists, but its certificate's build signer is release.yml@refs/heads/main; the policy demanded hotfix.yml, so no attestation satisfies it. |

attestation-bundle.jsonl is the signed attestation itself: anyone can check it with `gh attestation verify --bundle`.

## What this proves, and what it does not
**The PASS proves** that these exact bytes (sha256 4be9211d…) were built by this repository's `release.yml` on `refs/heads/main`, from commit ae49a16, in run 49959992510, and have not changed since. A Sigstore certificate issued to that workflow's GitHub OIDC identity signs that claim.

**It does not prove** that commit ae49a16 was correct or reviewed well, that the runner was uncompromised, or that what the build pulled in is safe. For example, release-sbom.json lists dompurify 3.2.4, which carries 24 published advisories (one HIGH; see ../independent-vv/). Provenance is a property of the supply path, not of the software: a defective artifact can be perfectly attested.

**SBOM note:** one of its four component rows is not shipped software. `/tmp/syft-archive-contents-…/cougar-advising/package-lock.json` (type `file`) is the scanner describing a file it unpacked. The shipped components are cougar-advising 1.0.0, dayjs 1.11.13 and dompurify 3.2.4.
