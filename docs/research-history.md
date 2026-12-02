# Research history and publication provenance

## Two histories

The public repository publishes selected materials from CRIT, with a new Git
history. Its archive source is the local snapshot
`8e354594f61200fedca1266068794919a4eb1d64`. Every archive path and commit ID
below identifies that local history: none is a public GitHub commit link or a
runtime dependency. Research stage numbers are not software release numbers.
Public commits use their actual publication dates rather than archive dates.

The [working manuscript](../paper/manuscript.md) synthesizes the finite v0.4
model and revised v0.8 queue experiment. Its current claims are bounded by the
[evidence register](evidence.md). Later archive stages are listed here for
lineage only; this history does not publish their code, raw outcomes or
verification packages and does not add their results to that register.

## Published source lineage

| Material | Paths at the archive snapshot | Original local stage | Public adaptation |
| --- | --- | --- | --- |
| General setup and finite ambiguity | `research/CRIT_v0_1.md`, `research/CRIT_v0_4.md`; `crit_v04/`; associated solver and synthetic tests | `4a54da448e22653703b2890f1920f9d9255e11a6` | [Formal model](theory/formal-model.md), [proof](theory/identifiability.md), [related work](theory/related-work.md), [limitations](theory/limitations.md); public `crit_v04` and tests. |
| Revised reservoir-to-queue demonstration | `research/CRIT_v0_8.md`, `research/CRIT_v0_8_PROTOCOL.md`; `crit_v08/queue_transfer.py`, `benchmarks/run_v08_queue_transfer.py` | `acfd0a0e58c29431e68df962ec9dfd36a95dd480` | [Protocol](experiments/queue-transfer-protocol.md), [results](experiments/queue-transfer-results.md); public simulator, CLI and tests. |
| Compact historical references | `.ecc/benchmarks/crit_v04_identifiability.json`, `.ecc/benchmarks/crit_v08_queue_transfer.json` | Both read at the pinned snapshot above | Selected fields only, with source and published hashes in the [manifest](../results/reference/manifest.json); numerical reproduction in [reference tests](../tests/test_reference_results.py). |

The v0.4 CLI was adapted to stdout or an explicit UTF-8 output path, removing
its archive output location. The public environment is locked independently;
archive project metadata is not copied wholesale. The manuscript is a new
English synthesis, not a claim that this exact text existed in the archive.
Bibliographic metadata was checked against primary sources for its
[bibliography](../paper/references.bib). Original code and prose follow the
published [attribution and reuse terms](attribution.md); citations do not
license redistribution of third-party publications.

## Corrections that constrain interpretation

1. **Finite ambiguity is utility-sensitive.** The v0.4 note rejects the broad
   hypothesis that adding composition always improves transfer. The public
   proof uses arbitrary nonempty finite sets of maps, not an assumed group.
   Reducing their count need not reduce the possible images of a useful action.
   The [left-zero and three-action examples](theory/identifiability.md) keep
   this distinction explicit.
2. **The first queue draft is invalid.** The revision record in
   `research/CRIT_v0_8_PROTOCOL.md` names one calibration seed, action choice
   from a reference rollout, and changing test permutations. That artifact was
   discarded. The revised implementation uses eight calibration seeds, current
   target occupancy and one permutation per regime. The public reference is
   the revised result. This is a revision before rerunning, not a clean
   preregistration. See the [public protocol](experiments/queue-transfer-protocol.md).
3. **Map recovery and policy quality differ.** The revised queue report records
   three map cases, not 60 independent mapping trials. Its map oracle is not
   an optimal controller, and completed-only latency excludes unfinished work.
   The [evidence register](evidence.md) retains the tie and both mean cost losses.

## Other archive stages: lineage only

The following inventory names source documents, rather than importing their
scientific claims into the current manuscript. All paths refer to `research/`
at the pinned snapshot.

| Stages | Archived subject and source documents | Publication boundary |
| --- | --- | --- |
| v0.2–v0.3 | Earlier formulations: `CRIT_v0_2.md`, `CRIT_v0_3.md`. | Historical drafts; use the explicit v0.4 assumptions for the published theorem. |
| v0.5–v0.7 | Noisy identifiability, comparative falsification and bounded deterministic active queries: `CRIT_v0_5.md`, `CRIT_v0_6.md`, `CRIT_v0_7.md` and checkpoint notes. | Separate models; not guarantees for the queue heuristic. |
| v0.9–v1.3 | History, structural, retrieval, sparse and goal-profile experiments: corresponding `HISTORY`, `STRUCTURAL`, `RETRIEVAL`, `SPARSE` and `GOAL` protocol/report files. | Neither implementations nor outcomes are imported here. |
| v1.4–v1.5 | Portfolio/operator experiments: `CRIT_v1_4_REPORT.md`, `CRIT_v1_5_REPORT.md`. | Separate archived experiments. |
| v1.6–v1.8 | Quotients, primitives, operator families and action matching: `CRIT_v1_6_REPORT.md`, `CRIT_v1_6_POSTHOC_DIAGNOSIS.md`, `CRIT_v1_7_REPORT.md`, `CRIT_v1_8_REPORT.md`. | The v1.6 posthoc diagnosis is privileged and separate from the official result. Its failed V1 planner is superseded by V2; this does not revise the primary endpoint. |
| v1.9 | Noisy primary decision experiment: `CRIT_v1_9_PRIMARY_PROTOCOL.md`, `CRIT_v1_9_PRIMARY_REPORT.md`. Local freeze `21b721f530e40f59fe5937152c9aaccbd496139a`; outcome/audit stage `2f37a9cd160d4689b30aed24b1376b4f4178f742`. | Historical report; a later publication must preserve the unsuccessful source-specific decision endpoint and distinguish query allocation from the shared policy algorithm. |
| v2.0–v2.6 | Prequential candidates, profile/safe transfer, generative prediction and coupled-radius plans: `CRIT_v2_0_PREQUENTIAL_REVIEW.md` through `CRIT_v2_6_SHARED_STRUCTURE_AFFINITY_CANDIDATE.md`. | Candidates, plans and development checkpoints have their own assumptions; not a new queue theorem. |
| v2.7 | Fresh synthetic prediction protocol/report: `CRIT_v2_7_FRESH_DEV_PROTOCOL.md`, `CRIT_v2_7_FRESH_DEV_REPORT.md`. Local freeze `9e87f6b789ecab3ade6690e6b0436a069e4ca359`; evidence stage `661cd11b1d91d8cdac6224d0ce549a157b8b96ca`. | Conditional predictive endpoint on known configurations, not policy value. Any later report must retain holdout failures. The report's authoritative audit is replay/arithmetic v3, not new acquisition; v2 had an overwrite defect and its earlier approval is superseded. No public replay is provided here. |
| v2.8 | `CRIT_v2_8_SELECTIVE_TRANSFER_PLAN.md`. | Proposal only at this snapshot; neither a frozen protocol nor a completed experiment. Future budgets are not observations. |

The v1.6 and v2.7 correction descriptions above are historical statements from
the named source notes, not newly executed audits. A future summary check must
distinguish recomputing selected aggregates from replaying a complete recorded
journal or collecting fresh observations.

## Exclusions and verification boundary

The archive also contains a Reddit pilot and a directed-star note. Pilot data,
manual coding and raw external materials are not included. No external-system
validation follows from the synthetic examples. Internal `.ecc/` logs, caches,
traces, unrelated products and unselected modules remain outside this public
artifact. Source identifiers provide provenance without publishing those files.

The current public checks reproduce the finite example and selected queue
reference values. They do not replay later archive experiments. A release-wide
clean-clone gate is separate from those checks; no tag or release is asserted
by this document. The [evidence register](evidence.md) is the authoritative
index of claims currently supported in the public artifact.
