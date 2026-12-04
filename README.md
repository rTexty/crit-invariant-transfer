# Mathematical Formalization of Cross-Domain Decision Strategy Transfer Based on Structural-Functional Invariants

**CRIT · Research code and mathematical notes**

When can a decision strategy learned in one domain be reused in another? CRIT (*Causal-Relational Intertwining Transport*) studies which relationships and action responses must be preserved for the available evidence to justify a choice in the target domain.

**[Theory](docs/theory/identifiability.md) · [Run](#quickstart) · [Evidence](docs/evidence.md) · [Cite](CITATION.cff)**

## Research question

Several action correspondences can explain the same observations. The relevant question is whether those correspondences imply different decisions. Recovering every label is unnecessary when all admissible correspondences agree on the best action. If they disagree, a transfer method must account for the remaining ambiguity.

CRIT examines relationships between roles, how systems respond to actions or compose them, and which outcomes matter for a decision. The result below asks how much decision quality can be lost when the available information leaves the action mapping ambiguous.

## A finite result

Consider finite source and target action sets and a nonempty set of admissible bijections between them. Exactly one source action has utility 1; the others have utility 0. Each bijection transports that utility exactly, so under each possible mapping exactly one target action also has utility 1. Let $m$ be the number of distinct possible target images of the useful action. For a single target choice with no additional evidence about the mapping, the minimum worst-case expected regret over randomized choices is

$$
R^* = 1 - \frac{1}{m}.
$$

Regret measures the shortfall in expected utility relative to a choice that knows the mapping. A uniform choice among the $m$ possible images attains the bound: it chooses the correct action with probability $1/m$ under every admissible mapping. For three images the regret is $2/3$; for one it is zero. Sequential decisions and noisy evidence require separate analysis.

## A separate synthetic example

A threshold strategy fitted in a reservoir model is reused in a simulated first-in, first-out queue. The two target actions have opaque identifiers; the example matches them to source actions using occupancy responses. The inferred mapping matched the planted mapping in each of the three tested regimes.

The strategy was evaluated on 20 test seeds per regime. The cost is mean occupancy plus $0.8$ times the fraction of dropped requests. Lower is better.

| Regime | Transferred strategy | Target-tuned baseline |
| --- | ---: | ---: |
| `balanced` | 1.374910 | 1.374910 |
| `overload` | 1.598502 | 1.589167 |
| `service_shift` | 1.630507 | 1.619919 |

The strategy tied a baseline tuned with target rewards in `balanced` and had higher cost in the other two regimes. The regime names are nominal: all three simulated queues experienced overload in the tested horizon. These are descriptive results from a revised synthetic protocol.

## Quickstart

Prerequisites: Git and uv 0.11.19. The checkout pins Python 3.14.4, NumPy 2.4.6
and SciPy 1.18.0. Run every command after `cd` from the repository root;
`uv sync --locked` creates the environment, including test dependencies.
Initial setup may need network access to download Python and packages.

```bash
git clone https://github.com/rTexty/crit-invariant-transfer.git
cd crit-invariant-transfer
uv sync --locked
mkdir -p artifacts
uv run --locked python -m benchmarks.run_v04_identifiability --output artifacts/identifiability.json
uv run --locked python -m benchmarks.run_v08_queue_transfer --output artifacts/queue-transfer.json
uv run --locked pytest -q -m reproduction tests/test_reference_results.py
```

The first JSON has `result.all_rigid = true`: rigid cases have zero informed
regret; the three-action left-zero case retains regret `2/3` and TIG `0`.
The second JSON reports all six queue methods in three regimes, with
`inferred_map_equals_oracle = true` in each. Transfer ties `native` in
`balanced` and has higher mean cost in `overload` and `service_shift`.
The final command checks both fresh outputs against compact historical
references by running the CLIs again; it does not read the files in `artifacts/`.

Without `--output`, either CLI prints JSON to stdout. Create the output parent
directory first, as above. Generated files under `artifacts/` are ignored by Git.
No archive checkout, private bank, external dataset or `.ecc/` directory is needed.

See the [reproduction guide](docs/reproducibility.md) for output fields,
tolerances, test commands, measured run times and verification limits.
Read the [queue protocol](docs/experiments/queue-transfer-protocol.md) and
[all-method results](docs/experiments/queue-transfer-results.md) for information
budgets, seed splits and the two losses to the privileged target-tuned comparator.

## Publication status and citation

This repository contains a finite derivation, two runnable synthetic examples,
compact reference results and a [working manuscript](paper/manuscript.md).
The software metadata uses version `0.1.0`; no release tag is implied.
The [research history](docs/research-history.md) distinguishes archive stages
from public software versions. The scope is mathematical analysis and synthetic
evaluation; external validation on real systems is open.

Use [CITATION.cff](CITATION.cff) for software citation metadata and record the
exact commit used (`git rev-parse HEAD`). No DOI is assigned here. Original code
and documentation are covered by the [MIT License](LICENSE), subject to the
[attribution and reuse terms](docs/attribution.md).
