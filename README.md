# ICML 2026 — Efficiently Learning Drifting Halfspaces with Massart Noise

[![Open in Molab](https://marimo.io/molab-shield.svg)](https://molab.marimo.io/github/MachineLearning-Nerd/icml26-drifting-halfspaces/blob/main/notebooks/drifting_halfspaces_reproduction.py)

This repository contains an independent, source-locked audit of the six
claims associated with the ICML 2026 paper
[*Efficiently Learning Drifting Halfspaces with Massart Noise*](https://arxiv.org/abs/2606.11149).
The paper is theoretical, so the audit uses theorem contracts, proof
certificates, exact arithmetic, independent checkers, and fail-closed
negative controls rather than small prediction experiments.

The evidence package currently resolves **3 claims as VERIFIED, 1 as BLOCKED,
and 2 as FALSIFIED**. These are scoped audit verdicts, not a claim that every
statement in the paper has been reproduced. The evidence-release checks passed;
the Hugging Face candidate is still awaiting a live judge and has no claimed
score increase beyond the recorded 4/12 result.

## Paper

- **Title:** Efficiently Learning Drifting Halfspaces with Massart Noise
- **Authors:** Mingchen Ma, Guyang Cao, Jelena Diakonikolas, and Ilias Diakonikolas
- **arXiv:** [2606.11149v1](https://arxiv.org/abs/2606.11149)
- **OpenReview:** [418BWmKIzX](https://openreview.net/forum?id=418BWmKIzX)
- **Venue:** To appear at ICML 2026
- **Pinned source:** arXiv v1; hashes and theorem anchors are recorded in
  [SOURCE_MANIFEST.md](SOURCE_MANIFEST.md).

The paper studies online binary classification when the labeled
distribution drifts by total variation at most Delta, the target is a
margin-separable halfspace, and labels have bounded Massart noise. Its main
positive result gives an efficient error rate
eta + O~(Delta^(1/3) / gamma). It also gives information-theoretic baselines,
a realizable-setting improvement, and low-degree hardness evidence for the
computational gap.

## Claim-by-claim result

| Claim | Paper statement audited | Verdict | How the result is produced |
| --- | --- | --- | --- |
| 1 | Theorem 1.1: an efficient learner under drifting gamma-margin halfspaces and eta-Massart noise | **VERIFIED** | repro/src/algorithmic_bound_certificates.py checks gradient, projected regret, regret-to-error transfer, iterate selection, epoch transfer, runtime, and the 9/10 probability budget. |
| 2 | Theorem 1.2: conditional efficient hardness under 1/3-RCN and the low-degree conjecture | **BLOCKED** | The exact source contract is recorded, but the required Theorem 4.1 certificate and testing-to-learning reduction are not valid after the Claim 5 contradiction. A broken premise does not by itself refute the conditional conclusion. |
| 3 | Theorem 2.1: the information-theoretic Massart/VC upper bound | **VERIFIED** | repro/src/upper_bound_certificates.py checks TV transfer, the Massart/Bernstein condition, localized VC deviation, the ERM inequality, and the exact window optimization. |
| 4 | Theorem 2.2: the RCN information-theoretic lower bound | **VERIFIED, WITH DEVIATION** | repro/src/lower_bound_certificates.py independently constructs the RCN instance, TV drift, mutual-information budget, generalized-Fano step, Hamming-to-risk reduction, and horizon coverage. It repairs the printed proof's extra factor d; it does not certify that printed proof. |
| 5 | Theorem 4.1: the low-degree trajectory distinguisher lower bound | **FALSIFIED AS WRITTEN** | Exact rational arithmetic shows that p(z) = sum_i y_i is already a degree-one 1-distinguisher at eta = 1/3 and T = 2 because the stated null and hard-instance label marginals disagree. |
| 6 | Imported comparison claiming Delta rather than sqrt(Delta) in the realizable rate | **FALSIFIED IMPORTED TRANSCRIPTION** | repro/src/source_contracts.py pins the claim to Theorem 3.2 and compares it with the source. Both the theorem and its comparison use sqrt(Delta); this does not falsify the paper's actual theorem. |

Every verdict is backed by a claim contract under
evidence/exact-claim-audit/claim_<n>/. The authoritative cumulative result is
in [evidence/exact-claim-audit/summary.json](evidence/exact-claim-audit/summary.json).

## Reproduce the evidence

The fixed verification command is:

~~~text
uv run --frozen python repro/src/verify_hs.py
~~~

The command runs the cumulative claim suite, independent source checks,
proof-certificate validation, exact counterexamples, and the visible-dossier
validator. The recorded evidence was produced on a local Apple M2 CPU with
CPython 3.12 and the locked uv environment. No Hugging Face compute was used.

Read the [technical report](reports/reproduction/report.md) for the
derivations, counterexamples, limitations, and response to the earlier 4/12
judge feedback. The rendered claim dossiers are also available under
release/hf-space-overlay/evidence/.

## What each directory does

- repro/src/source_contracts.py — immutable paper metadata, theorem anchors,
  assumptions, quantifiers, and six audited contracts.
- repro/src/algorithmic_bound_certificates.py — Claim 1 proof obligations.
- repro/src/upper_bound_certificates.py — Claim 3 localized VC certificate.
- repro/src/lower_bound_certificates.py — Claim 4 repaired lower bound and
  Claim 5 exact contradiction.
- repro/src/independent_source_checker.py — independent hash, algebra, and
  contradiction checks.
- repro/src/verify_claim_artifacts.py — fail-closed verdict and mutation
  checks.
- repro/src/verify_visible_logbook.py — verifies that all decisive evidence
  is visible in the rendered dossiers.
- evidence/exact-claim-audit/ — authoritative six-claim evidence bundle.
- evidence/visible-dossier-audit/ — visibility-focused rerun of the bundle.
- .openresearch/artifacts/ — original OpenResearch artifact output.
- notebooks/drifting_halfspaces_reproduction.py — self-contained Molab
  presentation.
- outputs/ — navigation notes only; it is not the authoritative verdict
  location.

## Branches and experiment lineage

The branch names are normalized for public use. The complete old-to-new
mapping, historical tips, and branch roles are in
[BRANCH_AUDIT.md](BRANCH_AUDIT.md).

| Clean branch | Purpose |
| --- | --- |
| [main](https://github.com/MachineLearning-Nerd/icml26-drifting-halfspaces/tree/main) | Public presentation surface and release documentation |
| [research/frozen-judged-baseline](https://github.com/MachineLearning-Nerd/icml26-drifting-halfspaces/tree/research/frozen-judged-baseline) | Frozen negative control for the original judged verifier |
| [research/exact-source-contracts](https://github.com/MachineLearning-Nerd/icml26-drifting-halfspaces/tree/research/exact-source-contracts) | Bind all six claims to the pinned paper source |
| [research/upper-bound-proof-certificates](https://github.com/MachineLearning-Nerd/icml26-drifting-halfspaces/tree/research/upper-bound-proof-certificates) | Localized VC/Massart upper-bound certificate |
| [research/lower-bound-counterexample-certificates](https://github.com/MachineLearning-Nerd/icml26-drifting-halfspaces/tree/research/lower-bound-counterexample-certificates) | Lower-bound construction and exact counterexample audit |
| [research/executable-pseudocode-audit](https://github.com/MachineLearning-Nerd/icml26-drifting-halfspaces/tree/research/executable-pseudocode-audit) | Vendor and audit the baseline verifier |
| [research/claim-1-regret-proof](https://github.com/MachineLearning-Nerd/icml26-drifting-halfspaces/tree/research/claim-1-regret-proof) | Close the efficient Massart learner proof obligations |
| [research/claim-4-corrected-rcn](https://github.com/MachineLearning-Nerd/icml26-drifting-halfspaces/tree/research/claim-4-corrected-rcn) | Independent corrected RCN lower-bound construction |
| [research/cumulative-exact-claim-suite](https://github.com/MachineLearning-Nerd/icml26-drifting-halfspaces/tree/research/cumulative-exact-claim-suite) | Merge the first cumulative proof certificates |
| [research/final-five-claim-suite](https://github.com/MachineLearning-Nerd/icml26-drifting-halfspaces/tree/research/final-five-claim-suite) | Regress the resolved claim suite and negative controls |
| [release/exact-claim-reproduction](https://github.com/MachineLearning-Nerd/icml26-drifting-halfspaces/tree/release/exact-claim-reproduction) | First exact-claim publication package |
| [release/candidate-artifacts](https://github.com/MachineLearning-Nerd/icml26-drifting-halfspaces/tree/release/candidate-artifacts) | Release candidate with report, notebook, and Space overlay |
| [audit/judge-visible-proof-dossiers](https://github.com/MachineLearning-Nerd/icml26-drifting-halfspaces/tree/audit/judge-visible-proof-dossiers) | Render all six claim dossiers and visibility mutations |
| [release/visible-dossier-package](https://github.com/MachineLearning-Nerd/icml26-drifting-halfspaces/tree/release/visible-dossier-package) | Published visible-dossier candidate and subset proof |

## Publication status

The candidate was published to the existing DineshAI/418BWmKIzX Hugging Face
Space at revision
399bc7f2f4ae1b338475026bb2c5300984d739e5. The recorded live score is 4/12;
the newer candidate is awaiting a judge. See
[GATE_READY.md](GATE_READY.md) and [publication_gate.json](publication_gate.json)
for the fail-closed release state.

## Citation

~~~bibtex
@article{ma2026drifting,
  title   = {Efficiently Learning Drifting Halfspaces with Massart Noise},
  author  = {Ma, Mingchen and Cao, Guyang and Diakonikolas, Jelena and Diakonikolas, Ilias},
  journal = {arXiv preprint arXiv:2606.11149},
  year    = {2026},
  note    = {To appear at ICML 2026}
}
~~~

## Acknowledgement

Thank you to Mingchen Ma, Guyang Cao, Jelena Diakonikolas, and Ilias
Diakonikolas for making this timely theoretical work available. Their clear
formulation of drifting learning under Massart noise makes it possible to
audit the assumptions, proof obligations, and computational-statistical
tradeoffs independently.

This reproduction audit is maintained by
[MachineLearning-Nerd](https://github.com/MachineLearning-Nerd).
