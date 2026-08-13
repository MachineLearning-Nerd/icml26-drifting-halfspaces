# Evidence and publication gate

## Current state

- **EVIDENCE_RELEASE_GATE:** PASSED
- **PUBLICATION_GATE:** NOT_READY
- **Evidence verdicts:** 3 VERIFIED, 1 BLOCKED, 2 FALSIFIED
- **Hugging Face status:** candidate published; awaiting live judge
- **Recorded live score:** 4/12

The evidence-release gate passed the cumulative local-CPU claim suite, proof
artifact checks, visible-dossier checks, fail-closed mutations, subset proof,
allowlist and hash checks, MIME validation, and secret scanning. The release
contains the evidence that was actually produced and does not convert blocked
or falsified claims into successes.

The publication gate remains NOT_READY because the newer candidate has not
received a live judge verdict. No score increase is claimed before that
external verdict.

## Candidate

- **Space:** DineshAI/418BWmKIzX
- **Published revision:** 399bc7f2f4ae1b338475026bb2c5300984d739e5
- **Previous judged revision:** 031b53f092c2ff4eef64d8e8a5b9d907956f4176
- **Previous score:** 4/12
- **Candidate judged:** no
- **Hugging Face compute:** none

## Claim gate

| Claim | Status | Required interpretation |
| --- | --- | --- |
| 1 | VERIFIED | Proof certificate closes the efficient learner obligations; tilde constants are not estimated. |
| 2 | BLOCKED | The conditional conclusion needs a valid low-degree theorem and testing-to-learning reduction. |
| 3 | VERIFIED | The information-theoretic VC/Massart certificate is verified; its ERM oracle is not implemented. |
| 4 | VERIFIED WITH DEVIATION | An independent corrected construction verifies the asymptotic theorem; the printed factor-d proof is not certified. |
| 5 | FALSIFIED | The stated null and hard-instance marginals admit an exact degree-one distinguisher. |
| 6 | FALSIFIED IMPORTED TRANSCRIPTION | The imported Delta dependence conflicts with the source's sqrt(Delta) theorem; the source theorem itself is not falsified. |

## Reproduction command

~~~text
uv run --frozen python repro/src/verify_hs.py
~~~

The authoritative evidence is under
evidence/exact-claim-audit/ and evidence/visible-dossier-audit/. The original
OpenResearch artifacts remain under .openresearch/artifacts/.
