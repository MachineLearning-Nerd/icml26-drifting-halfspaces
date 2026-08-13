# Branch audit and cleanup map

The repository started with a default branch named master and experiment
branches prefixed with orx/. They are now mapped to descriptive public names.
The historical tip hashes below are the pre-cleanup tips, recorded before the
documentation commit and author normalization.

All 14 published branches are intentional: main is the public surface, ten
research/audit branches preserve the experiment lineage, and three release
branches preserve publication packaging stages.

| Old ref | Clean ref | Historical tip | Role |
| --- | --- | --- | --- |
| master | main | 8abc2deaf6c3ddeef3e2a5b8032c793051a05eda | Public presentation surface |
| orx/frozen-judged-baseline | research/frozen-judged-baseline | 4b976c8acfb983bb4d74d944f9a5ba25e98667e7 | Frozen negative control |
| orx/exact-source-contracts | research/exact-source-contracts | d75a77b82b67ad99d60ebe81280967cbc6898383 | Source and theorem contracts |
| orx/upper-bound-proof-certificates | research/upper-bound-proof-certificates | ae645b21f3e22b0253668f25bba0586676a97881 | Claim 3 certificate |
| orx/lower-bound-counterexample-certificates | research/lower-bound-counterexample-certificates | b93826833ca2c91a76a1e5720d4f8734f6b2445c | Claims 4 and 5 lower-bound audit |
| orx/executable-pseudocode-audit | research/executable-pseudocode-audit | 8a38c83d37bad5eb46f0fe804d9685e3c94233a2 | Baseline verifier audit |
| orx/claim-1-regret-proof-audit | research/claim-1-regret-proof | 83878117fdfa1b42a4e441b39b065a29338087e3 | Claim 1 proof certificate |
| orx/claim-4-corrected-rcn-lower-bound | research/claim-4-corrected-rcn | b43974752949b5790d6ae76555f278658a0fd4d4 | Independent Claim 4 repair |
| orx/cumulative-exact-claim-suite | research/cumulative-exact-claim-suite | c7eeb031409953b1295699ec5cf45e7e68ed1a0e | First cumulative suite |
| orx/final-five-claim-cumulative-suite | research/final-five-claim-suite | 2d3112b91d0ac9d6f0685e9229cc2fbdbbb7e4b8 | Resolved-claim regression suite |
| publication/exact-claim-reproduction | release/exact-claim-reproduction | f845452f88a8abbb68718d80c60ec926a693f170 | First publication package |
| orx/release-candidate-artifacts | release/candidate-artifacts | d5b5fd224347cbe9a6d5d004df39e7f65e9f9179 | Release candidate |
| orx/judge-visible-proof-dossiers | audit/judge-visible-proof-dossiers | e15d58304aa43312ba289b074c40be2676d66880 | Visible claim dossiers |
| orx/visible-dossier-release-package | release/visible-dossier-package | 17945bce8937364868a303c04b66b6b2942e04d5 | Published visible-dossier package |

The old branch names are retained in this table only as historical identifiers.
They are not used by the public documentation after cleanup.

## Identity normalization

After branch cleanup, all reachable commits are rewritten to the public
maintainer identity:

- Name: MachineLearning-Nerd
- Email: MachineLearning-Nerd@users.noreply.github.com

No co-author lines or tool signatures are added.
