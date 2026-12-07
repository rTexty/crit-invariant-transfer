# Changelog

Public software versions are separate from the historical research stages
v0.4 and v0.8. See the [research history](docs/research-history.md) for provenance.

## 0.1.0 — research release candidate

Mathematical baseline and synthetic demonstration. This entry describes the
candidate contents; publication of a tag or GitHub Release is a separate owner
action after verification.

- Define cross-domain strategy transfer and prove the finite one-step ambiguity
  bound under explicit exact-transport assumptions.
- Provide an exact finite solver, rigid and nonrigid synthetic cases, and a JSON
  command-line benchmark.
- Provide a synthetic reservoir-to-queue strategy example with six methods,
  three regimes, paired comparisons and a JSON command-line benchmark.
- Publish compact historical references, hash and reproduction tests, a locked
  Python environment and CI with branch coverage.
- Include a working manuscript, related work, limitations, attribution,
  software citation metadata and a public-checkout reproduction guide.

The queue strategy ties the target-tuned control in one regime and loses in
two; recovered action labels do not imply a beneficial policy. All empirical
results here are synthetic. The manuscript is a working draft.

See the [candidate notes and verification commands](docs/releases/v0.1.0.md).
