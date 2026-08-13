# Repository status

## Scope

This repository audits six imported claims for
*Efficiently Learning Drifting Halfspaces with Massart Noise*, arXiv
2606.11149v1, OpenReview 418BWmKIzX.

The source is pinned to arXiv v1. The paper metadata, source hashes, retrieval
time, and theorem anchors are recorded in
[SOURCE_MANIFEST.md](SOURCE_MANIFEST.md).

## Current scientific result

| Result | Count | Meaning |
| --- | ---: | --- |
| VERIFIED | 3 | The recorded certificate discharges the stated scoped contract. |
| BLOCKED | 1 | Existing evidence is insufficient to decide the conditional claim. |
| FALSIFIED | 2 | The imported or stated claim has a recorded contradiction. |

Claim 4 is verified with a recorded deviation: its independent construction
repairs a factor-d defect in the printed proof. Claim 6 falsifies an imported
transcription, not the paper's actual sqrt(Delta) theorem.

## Evidence state

- Fixed command: uv run --frozen python repro/src/verify_hs.py
- Evidence release gate: passed
- Publication gate: not ready
- Hugging Face candidate: published at revision
  399bc7f2f4ae1b338475026bb2c5300984d739e5
- Live judge: pending; recorded score remains 4/12
- Compute: local Apple M2 CPU; no Hugging Face compute

## Open scientific work

1. Repair the null and low-degree analysis behind Theorem 4.1.
2. Rebuild the testing-to-learning reduction used by conditional Claim 2.
3. Re-run the visible candidate only after those claims have valid evidence.

Until then, the repository intentionally reports Claim 2 as BLOCKED and does
not claim a new live score.

## Repository hygiene

- Public repository target: MachineLearning-Nerd/icml26-drifting-halfspaces
- Default branch: main
- Branch roles and old-to-new names: [BRANCH_AUDIT.md](BRANCH_AUDIT.md)
- Public maintainer identity: MachineLearning-Nerd
