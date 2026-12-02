# Mathematical Formalization of Cross-Domain Decision Strategy Transfer Based on Structural-Functional Invariants

**Author:** [rTexty](https://github.com/rTexty)
**Status:** working draft, 2026-12-02; not peer reviewed.
**Project:** CRIT (*Causal-Relational Intertwining Transport*).

## Abstract

When does correspondence between domains justify transferring a decision?
We distinguish observable structure, response fingerprints and decision utility.
For a finite nonempty set of admissible action bijections, exact transport of
unit utility on one source action gives one-step randomized minimax regret
`1 - 1/k`, where `k` is the number of possible target images of that action.
Composition constraints help only insofar as they remove decision-relevant
ambiguity. Constructed rigid examples and a left-zero counterexample check
this statement computationally. Separately, a synthetic reservoir-to-queue
experiment recovers a planted action map in three regime cases, but its
transferred threshold ties a privileged target-tuned comparator in one case
and has higher mean cost in two. These are distinct mathematical and
synthetic results, not evidence of practical transfer or research priority.
Every result in this abstract is indexed in the
[evidence register](../docs/evidence.md).

## 1. Question and positioning

CRIT asks which structural and functional observations justify reusing a
source decision in a target domain. We treat an action correspondence as an
unknown constrained by declared comparisons, rather than assuming that a
successful match implies a useful policy. The
[formal model](../docs/theory/formal-model.md) defines the general comparison;
the [evidence register](../docs/evidence.md) distinguishes its finite theorem
from the queue demonstration.

SMDP homomorphisms preserve expected rewards and aggregate transition laws
while allowing state/action abstraction [Ravindran and Barto, 2003]. EqR
learns representations with state-action equivariance [Mondal et al., 2022].
Interventional causal representation learning studies identifiability of
latent factors under specified interventions [Ahuja et al., 2023]. These are
comparisons for preservation and ambiguity; their guarantees are not imported
into the queue heuristic. Our finite calculation fixes an admissible set
before a single decision. It does not claim to originate symmetry breaking.
See [related work](../docs/theory/related-work.md) for broader positioning
and the [bibliography](references.bib) for the three references cited here.

## 2. Notation and assumptions

Let $A_S,A_T$ be finite nonempty source and target action sets of equal size.
Let $H_0\subseteq\operatorname{Bij}(A_S,A_T)$ contain maps consistent with the
initial observations. With source and target composition laws $C_S,C_T$,
retain exact comparisons on the declared pairs where both laws are defined:

$$
H_C=\{\phi\in H_0:\phi(C_S(a,b))=C_T(\phi(a),\phi(b))
\text{ for every compared pair }(a,b)\}\subseteq H_0.
$$

Use nonempty $H_0,H_C$ when comparing them. Empty sets indicate inconsistent
constraints and are outside the result. Neither set is assumed to be a group.

Let $U:A_S\to\mathbb R$ be known source utility. Under the true map $\phi$,
target utility is exactly $U_\phi(b)=U(\phi^{-1}(b))$. A decision maker chooses
$q\in\Delta(A_T)$, a probability distribution over target actions, without
additional map-distinguishing feedback. The one-step ambiguity regret is

$$
\mathfrak R(H,U)=\min_{q\in\Delta(A_T)}\max_{\phi\in H}
\left[\max_{b\in A_T}U_\phi(b)-\sum_{b\in A_T}q_bU_\phi(b)\right].
$$

The Transfer Identifiability Gap is
$\operatorname{TIG}=\mathfrak R(H_0,U)-\mathfrak R(H_C,U)\geq0$:
restricting the adversary's maps cannot increase the minimized worst-case
loss. These assumptions and definitions correspond to the theorem row of the
[evidence register](../docs/evidence.md) and its
[full proof](../docs/theory/identifiability.md).

## 3. Proposition and proof

**Proposition.** If $U(a)=\mathbf1\{a=a_*\}$ for a single source action $a_*$,
define $O_H(a_*)=\{\phi(a_*):\phi\in H\}$ and $k=|O_H(a_*)|$. Then

$$
\mathfrak R(H,U)=1-1/k,
\qquad
\operatorname{TIG}=\frac1{|O_{H_C}(a_*)|}-\frac1{|O_{H_0}(a_*)|}.
$$

**Proof.** Under map $\phi$, expected utility is $q_{\phi(a_*)}$ and the
map-aware optimum is 1. Worst-case regret is therefore
$1-\min_{b\in O_H(a_*)}q_b$. The mass on these $k$ actions sums to at most 1,
so the minimum is at most $1/k$. Uniform mass on the possible images attains
that bound. Subtracting the two regrets yields TIG. No algebraic closure
property of $H$ is used. See the [theorem evidence](../docs/evidence.md).

A single possible image gives regret 0; three possible images give $2/3$.
Removing maps without removing a possible image leaves this regret unchanged.
The [three-action construction](../docs/theory/identifiability.md) exhibits
zero regret even when two maps remain. Thus unique map recovery is stronger
than required for a useful one-step decision.

## 4. Methods

### 4.1 Exact finite examples

The public solver enumerates bounded integer permutations, intersects prior
maps with composition constraints and solves normalized primal/dual linear
programs for general finite utilities. Floating-point residuals diagnose the
solver; they are not a rational proof certificate. The one-hot closed form
provides a separate numerical check. Constructed rigid cases have 2–5 actions.
A three-action left-zero law $a\circ b=a$ retains all six permutations.
The synthetic-check rows in the [evidence register](../docs/evidence.md) link
to the solver, generators, tests and compact reference.

### 4.2 Synthetic policy transfer

The queue experiment uses an independent continuous reservoir source and a
finite FIFO target. A researcher supplies normalized occupancy as their
shared representation. Source fitting selects a threshold from
`[0.1, 0.3, 0.5, 0.7]` on 16 source-only seeds. Eight calibration seeds per
regime estimate reset fingerprints for two opaque target admission actions.
One planted permutation and one inferred map remain fixed per regime.
Twelve separate target-training seeds tune the privileged `native` comparator;
20 disjoint test seeds evaluate each regime at horizon 60.

Six methods share the same target arrival, admission and service random
arrays within each test seed. They are `fixed_high`, `identity`, `random`,
`native`, `transfer` and `oracle`. `transfer` uses the source threshold and
inferred map without target-reward fitting; `oracle` replaces that map with
the planted map and is not an optimal-policy oracle. The other methods and
all information budgets are specified in the
[results report](../docs/experiments/queue-transfer-results.md).
This is not an equal-information sample-efficiency comparison.
The [protocol](../docs/experiments/queue-transfer-protocol.md) specifies seed
rules and accounting; the queue rows of the
[evidence register](../docs/evidence.md) delimit the resulting claims.

## 5. Results

### 5.1 Finite ambiguity

| Actions in constructed rigid case | Blind regret | Informed regret | TIG |
| ---: | ---: | ---: | ---: |
| 2 | 0.5 | 0 | 0.5 |
| 3 | 2/3 | 0 | 2/3 |
| 4 | 0.75 | 0 | 0.75 |
| 5 | 0.8 | 0 | 0.8 |

These are constructed checks, not samples of real domains. The left-zero
case has blind and informed regret $2/3$ and TIG 0. Values and assumptions
are indexed by the [synthetic theorem-check evidence](../docs/evidence.md)
and retained in the [exact reference](../results/reference/identifiability.json).

### 5.2 Queue comparison

Dimensionless cost, lower better, equals mean post-service normalized
occupancy plus `0.8 * (rejected + overflow) / max(total arrivals, 1)`.
The source-selected threshold is `h = 0.1`. The table shows means over
20 paired test seeds per regime, rounded to six decimals.

| Regime | `native` cost | `transfer` cost | Mean paired `transfer - native` |
| --- | ---: | ---: | ---: |
| `balanced` | 1.374910 | 1.374910 | 0.000000 |
| `overload` | 1.589167 | 1.598502 | +0.009335 |
| `service_shift` | 1.619919 | 1.630507 | +0.010588 |

The inferred map equals the planted map in 3/3 regime cases; transfer and
map-oracle means agree. These are three map cases, not 60 independent map
trials. Transfer ties `native` in one case and loses in two on mean cost.
The full six-method table, full-precision paired contrasts and verification
sources appear in the [queue evidence](../docs/evidence.md) and
[results report](../docs/experiments/queue-transfer-results.md).
No inference about unseen domains or optimal policies follows from the map
check. The regime labels do not establish queue stability.

## 6. Limitations

The theorem assumes exact utility transport, a single useful action and one
randomized choice. Noisy matching, arbitrary utility, sequential feedback and
finite-horizon policy costs are not governed by its closed form.

Reset observations can agree while optimal continuations differ. In the
published two-world witness, randomized minimax expected cost is 1 whereas
a world-aware rule costs 0. This is a symbolic counterexample, not a queue
measurement. Its derivation and the theorem boundaries are linked in the
[evidence register](../docs/evidence.md) and
[limitations](../docs/theory/limitations.md).

The queue uses a supplied abstraction, selected grid, fixed calibration and
arbitrary simulator objective. Completed-request latency excludes unfinished
jobs; it cannot describe all arrivals. Comparator information differs.
The historical protocol was revised after an invalid draft, so the final
experiment is not a clean preregistration. These qualifications are part of
the [queue evidence](../docs/evidence.md), not optional interpretations.
No external validation, generalization, priority or production-readiness claim
is made. Later archive stages are only provenance in the
[research history](../docs/research-history.md); they are outside this draft's
results and the current evidence register.

## 7. Reproducibility and provenance

Run from the public repository root with Python 3.14.4 and the locked NumPy
2.4.6 / SciPy 1.18.0 environment:

```bash
uv sync --locked
uv run --locked pytest -q tests/test_reference_results.py
uv run --locked python -m benchmarks.run_v04_identifiability --output artifacts/identifiability.json
uv run --locked python -m benchmarks.run_v08_queue_transfer --output artifacts/queue-transfer.json
```

The reference tests include both actual default CLI reproductions. They compare
categorical fields exactly and numeric results with `rtol=1e-9`, `atol=1e-10`.
The [manifest](../results/reference/manifest.json) records archive and compact
hashes and separates historical metadata from the public reproduction target.
Raw archive logs and external data are unnecessary for these examples.
The [evidence register](../docs/evidence.md) defines what is verified.
A release-wide clean-clone check remains a separate release-candidate gate.

This text synthesizes v0.4 and revised v0.8 from local archive snapshot
`8e354594f61200fedca1266068794919a4eb1d64`; local identifiers are not commits in
the public history. See [research history](../docs/research-history.md) for
source paths and corrections, and [attribution](../docs/attribution.md) for
authorship and reuse terms.

## References

Bibliographic records are in [references.bib](references.bib). The cited works
are background, not evidence that CRIT's empirical claims hold.

- Ravindran, B., and Barto, A. G. (2003). *SMDP Homomorphisms: An Algebraic
  Approach to Abstraction in Semi-Markov Decision Processes*.
  [Author-hosted paper](https://all.cs.umass.edu/pubs/2003/ravindran_b_IJCAI03.pdf).
- Mondal, A. K., Jain, V., Siddiqi, K., and Ravanbakhsh, S. (2022). *EqR:
  Equivariant Representations for Data-Efficient Reinforcement Learning*.
  [PMLR 162, 15908–15926](https://proceedings.mlr.press/v162/mondal22a.html).
- Ahuja, K., Mahajan, D., Wang, Y., and Bengio, Y. (2023). *Interventional
  Causal Representation Learning*.
  [PMLR 202, 372–407](https://proceedings.mlr.press/v202/ahuja23a.html).
