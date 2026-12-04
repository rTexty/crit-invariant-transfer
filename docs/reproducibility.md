# Reproducing the finite and queue examples

These commands reproduce two synthetic examples from the public checkout.
They do not require the research archive, a private source bank, external data
or `.ecc/`. The [evidence register](evidence.md) separates the theorem from
synthetic observations and their interpretation.

## Checkout and environment

Start with Git and uv 0.11.19 installed. From a directory where the new checkout
does not already exist:

```bash
git clone https://github.com/rTexty/crit-invariant-transfer.git
cd crit-invariant-transfer
git rev-parse HEAD
uv sync --locked
```

Record the printed SHA with your results. Run all remaining commands from this
repository root. The project runs directly from the checkout; it does not install
its own package. Python is pinned to 3.14.4 in [`.python-version`](../.python-version).
The [project configuration](../pyproject.toml) and [lock file](../uv.lock) fix
NumPy 2.4.6, SciPy 1.18.0 and the development dependencies, including pytest 9.2.0
and pytest-cov 7.1.0. Initial setup may download Python and packages; the examples
themselves generate their inputs locally. No credentials or environment secrets
are needed to run them.

## Finite ambiguity benchmark

```bash
mkdir -p artifacts
uv run --locked python -m benchmarks.run_v04_identifiability --output artifacts/identifiability.json
```

The UTF-8 JSON has top-level `benchmark`, `date`, `environment` and `result`
fields. Inspect these invariants inside `result`:

- `seed` is `20260831` and `all_rigid` is `true`.
- `rigid_cases` contains sizes 2, 3, 4 and 5, each with one automorphism and
  `informed_regret = 0`. Its `blind_regret` and `gap` (TIG) are respectively
  `1/2`, `2/3`, `3/4` and `4/5`.
- `left_zero_counterexample` has size 3 and six automorphisms. Both regrets
  remain `2/3`, with `gap = 0`.

This checks constructed examples of the [finite ambiguity bound](theory/identifiability.md).
The assumptions include a nonempty finite set of admissible bijections, exact
utility transport, one useful source action and one randomized target choice
without further map-distinguishing evidence. The formula does not bound the
sequential queue costs below.

## Paired queue strategy transfer

```bash
mkdir -p artifacts
uv run --locked python -m benchmarks.run_v08_queue_transfer --output artifacts/queue-transfer.json
```

The JSON has master `seed = 20260905`, `source_fit_seeds`, `seeds_per_regime = 20`
and `regimes` named `balanced`, `overload` and `service_shift`. The source
threshold is fitted once on 16 source-only seeds. Each regime uses eight target
calibration seeds, 12 target-train seeds for `native`, and 20 disjoint paired
test seeds. The [protocol](experiments/queue-transfer-protocol.md) defines the
six methods, streams, cost, completed-request latency and information access.

Within each regime:

- `inferred_map_equals_oracle` is `true`; these are three regime-level mapping
  cases, not 60 independent map trials.
- `metrics` contains `fixed_high`, `identity`, `random`, `native`, `transfer`
  and `oracle`; `transfer` and `oracle` have equal mean cost.
- Mean `transfer - native` cost is `0` in `balanced`, approximately
  `+0.009334733893557434` in `overload` and `+0.010587677435144393` in
  `service_shift`. The mean is over the 20 values in
  `paired_cost_differences_transfer_minus_baseline.native`.

Cost is dimensionless mean post-service normalized occupancy plus `0.8` times
the dropped fraction; lower is better. Thus transfer ties the privileged
target-tuned control once and loses twice. Mapping recovery does not establish
an optimal or beneficial policy. Bootstrap intervals describe seed variation
conditional on a fixed calibration and map; they are not unseen-domain or
significance guarantees. This reproduces a revised historical synthetic design,
not a preregistered external experiment. See the [complete results and limits](experiments/queue-transfer-results.md).

Both CLIs print JSON to stdout if `--output` is omitted. In file mode they print
nothing on success. Create the parent directory before using the queue CLI.
Output files under `artifacts/` are ignored by Git.

## Reference checks and tests

```bash
uv lock --check
uv run --locked pytest -q -m 'not reproduction' --cov=crit_v04 --cov=crit_v08 --cov-branch --cov-report=term-missing --cov-fail-under=80
uv run --locked pytest -q -m reproduction tests/test_reference_results.py
git status --porcelain
```

At the verification point below, the first pytest command passed 67 tests
(two reproduction tests deselected) with 86.00% combined branch-aware coverage
over `crit_v04` and `crit_v08`. The second passed two reproduction tests
(ten other reference tests deselected). A clean checkout stays clean after
these commands and the examples; `git status --porcelain` prints nothing.
The [CI workflow](../.github/workflows/ci.yml) runs the first test command on
Ubuntu 24.04; it excludes the reproduction marker.

The [reference tests](../tests/test_reference_results.py) run both default CLIs
again into temporary files. They check selected scientific fields against
[identifiability.json](../results/reference/identifiability.json) and
[queue-transfer.json](../results/reference/queue-transfer.json); they do not
consume the outputs saved by the commands above. The
[manifest](../results/reference/manifest.json) records source and compact
SHA-256 hashes, seeds, environment metadata and commands. Hash/schema checks
are included in the non-reproduction tests.

Categorical fields and seed lists must match exactly. Floating-point comparisons
use `rtol = 1e-9` and `atol = 1e-10`. Dates and platform metadata are not scientific
invariants. Do not compare the entire newly generated JSON byte for byte with
the compact reference: the runner emits extra diagnostics and v0.4 includes
current execution metadata. The tests verify compact costs, paired mean
differences and finite regrets, not every bootstrap or latency output field.

## Measured execution and scope

On 2026-12-04, a fresh HTTPS clone at
`12df21a471a7bd860841ea04abee5fb9921a1fbb` (C18) passed the commands above on an
Apple M3 Pro, arm64, 18 GiB RAM, macOS 26.5.2, using uv 0.11.19 and the pinned
Python/dependency versions. C19 changes only this guide and the README; the
measured executable code is unchanged. The clone had a new virtual environment;
setup used already cached packages.

| Command | Measured wall time |
| --- | ---: |
| Finite CLI, including uv/Python startup and file output | 0.307 s |
| Queue CLI, including uv/Python startup and file output | 0.262 s |
| Non-reproduction tests with branch coverage | 16.106 s |
| Reference reproduction tests, rerunning both CLIs | 0.725 s |

These are single local wall-clock measurements, excluding cloning, downloads
and environment setup. They are an execution estimate, not a performance
comparison or guarantee. Platform-dependent numerical differences remain
subject to the declared tolerances.

No release-wide validation on a release candidate SHA is claimed here.
Historical provenance identifiers in the [research history](research-history.md)
and manifest locate earlier work; they are not runtime dependencies. The
published evidence does not establish real-system transfer, research priority
or production readiness. Cite the [software metadata](../CITATION.cff) together
with the exact commit used.
