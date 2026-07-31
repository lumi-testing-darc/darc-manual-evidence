# darc-manual-evidence

DARC control fixture for the outcomes that are neither pass nor fail: the scan is clean as
far as the API can see, and the remaining judgement needs a human attestation.

| Control | Expected | Why |
|---|---|---|
| SY-1.02 registry-only deps | **manual_evidence_required** | one dependency resolves to a git URL instead of registry.npmjs.org |
| SY-1.05 pinned CI actions | **manual_evidence_required** | no mutable refs, but a third-party action is pinned by exact SemVer tag rather than a SHA |
| SD-1.01 / SD-1.02 / SD-1.03 / SD-1.04 / SD-1.05 | pass | |
| SY-1.03 version pinning | pass | lockfile present |
| SY-1.04 dependency scanning | pass | |
