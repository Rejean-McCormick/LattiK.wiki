# Qualification and ×1,000,000 strategy

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** LattiK derives sparse landmarks, corridors, territories and maps of maps from observed source relationships. First use is EncyKlopedia discovery, not a second canonical graph or source authority. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Snapshot verification — 2026-12-08

`PYTHONPATH=src python -m pytest -q` passed **5 tests** in an isolated Linux copy. This covers the supplied UNESCO map and Hadoop P2 local tasks, not execution under an actual HDFS/YARN cluster, restart recovery or millionfold scaling. Preserve the separate distributed qualification gates.

> **Current checkpoint:** [[UNESCO-P1]] records the local reference map and measured counts; [[Hadoop-P2]] records exact local equivalence of Streaming tasks. Actual HDFS/YARN/MapReduce execution, restart, production integration and millionfold scale are still unqualified.

## Scale

Size nodes N, observed edges E, degree distribution/max, average record size, versions and facets independently. A potential pair among N entities is not a real edge; do not compute an N² Cartesian product. Synthetic scenarios should model hubs, long chains, isolated components, variants, unavailable references, layers, changes and size imbalance. They are not real knowledge.

Proposed test sizes: exact UNESCO corpus, then real subgraphs of 10⁵, 10⁶ and 10⁷ edges and beyond only as resources and rights allow; 10⁸/10⁹ edges are conditional targets. Do not extrapolate linear performance to ×1,000,000. Capacity model: measured physical bytes per edge/node × quantities, plus indexes, versions, replication, shuffle and temporary space; measure factors separately. For multi-site systems, add latency, transfer and partial coverage.

## Comparisons

| Domain | Metrics |
|---|---|
| Export correctness | Counts, digests, provenance, no silent merging |
| Compression | N/E represented per level, map vs source bytes, depth |
| Navigation | p50/p95/p99 latency, visited nodes, bytes and RPCs, coverage and top-k recall against detailed traversal |
| Quality | Witness-path validity, rare-region recall, shortcut errors, missed results |
| Enrichment | Human-rated relevance at equal budget, novelty, sourced proposals, reuse, branch distribution |
| Compute | Time, RAM, CPU, reads/writes, shuffle/spill, skew, failure/recovery |
| Incrementality | Time and volume recomputed vs full rebuild; result equivalence by algorithm |

Before each campaign, freeze data version, method and thresholds. Example provisional gate (approve before testing): exact counts and references on the small corpus; zero navigation shortcuts presented as proof; no false `complete`; on a fixed query set, top-k recall ≥95% and ≥50% reduction in median nodes mobilized at comparable quality. Inspect subgroups; global score alone is insufficient. These are targets, not measured results.

## Minimum tests

- Hand-checkable tiny graph; edge direction and reciprocal duplicates; polyhierarchy, multiple versions, missing language and ambiguous alignment.
- Higher map with traceable corridor; reject containment cycles, bound cross-link cycles; expansion and explicit fallback when a landmark is missing.
- Absent/unauthorized source or exhausted budget: partial status rather than negative result.
- Same local/MapReduce fixture result; partition changes do not change identities. Document approximate results and tolerances.
- Delta with additions/deletions/changes; retain prior version; compare incremental calculation with full rebuild. A global algorithm may require global recomputation.
- Process interruption and restart; never promote incomplete output; recovery and restoration in isolated environment.

Each report contains command, commit, data, hardware, software, status, log and limits. A single VM cannot qualify multi-machine behavior. Changing EncyK priorities requires a separate comparative trial and approval.

---
[Home](Home) · [Roadmap](Roadmap)
