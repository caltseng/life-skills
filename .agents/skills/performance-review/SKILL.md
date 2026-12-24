---
name: performance-review
description: Review performance-affecting changes using supported workloads, real callers, aggregate costs and existing budgets. Use to investigate latency, throughput, resource use or repeated work with proportionate evidence, without speculative optimization or weakened safeguards.
---

# Performance review

Find material avoidable work on supported paths, not hypothetical speedups. Start
with the workload, scale, user-visible latency/throughput and resource constraints,
and actual existing budgets. No cross-repository threshold, benchmark quota, new
tooling or separate agent is required; a review may have no material findings.

## Establish scope and trace costs

Read the governing request, applicable repository instructions and supported behavior
contracts from current documentation, callers and tests. For a PR, record its exact
head SHA and actual target branch; inspect that head against the target's merge base.
Bind evidence and recommendations to that revision and restart if the head changes.
For other reviews, record the inspected revision and comparison baseline.

Trace reachable changed paths from real entry points through callers, downstream
effects and useful output. Establish actual or supported input cardinality, fanout,
frequency and concurrent load; distinguish observed scale from assumptions. Include
aggregate costs across loops, requests, sessions, frames, jobs and retries where
relevant, not just the cost of one helper. State missing workload or budget evidence
rather than inventing it or treating the lack of a budget as proof of acceptability.

Use the following as evidence prompts, not a checklist requiring findings:

- Algorithmic blowups, repeated scans and work multiplied by cardinality.
- N+1 or redundant database/network calls; repeated serialization, deserialization,
  hashing, parsing and allocation.
- Render-loop, DOM, canvas and layout work; oversized or eagerly loaded payloads.
- Leaks and unbounded queues, caches, results or listeners; wasteful polling/retries.
- Locking, blocking and unsafe parallelism, including contention and tail latency.
- Repeated process, bootstrap, browser or build work and duplicated CI/test journeys.

Prefer eliminating avoidable repeated work and reusing existing mechanisms over
speculative caching, indexing, pooling, concurrency or configuration. For introduced
cache, pool or batch state, assess keys, freshness/invalidation, bounds, cancellation,
ownership/isolation, failures, tail effects/backpressure and cleanup. An optimization
that transfers cost elsewhere must account for that cost rather than hiding it.

Preserve correctness, authorization/security/privacy, idempotency/replay, data
preservation, accessibility and the selected UX/motion. Do not disable features,
drop required coverage or inflate timing budgets to make a result look faster.
Lifetime invariants may move out of hot paths only when their lifetime and the
remaining checks actually preserve the same guarantees.

## Gather proportionate evidence

Separate **measured bottlenecks**, **structurally proven repeated work or complexity**
and **hypotheses**. A reachable repeated operation can establish waste without a
latency benchmark; it does not establish a measured user-visible speedup.

Use safe synthetic inputs or existing fixtures and existing profilers, benchmarks
or query counters only when authorized. Never touch production or install new tools
merely for review. Run the smallest relevant existing checks when authorized and
feasible; do not require benchmarks for every PR or turn a focused review into an
unrelated repository-wide investigation.

Where measurement is warranted:

- Pin baseline/candidate revisions, the actual workload/test manifest, environment
  and dependency versions, and cold/warm state.
- Compare equivalent inputs, coverage and conditions. Use multiple runs and report
  variation, not only the best sample.
- Measure allocations, query counts, transferred bytes and end-to-end costs as
  appropriate to the mechanism. Include setup, cache restore/save, cleanup and
  post-job work when claiming whole-journey or CI improvements.
- Do not equate unlike workloads, removed coverage, cache-hit install time or one
  microbenchmark with production or end-to-end speedup. Explain limits explicitly.

State missing evidence and capability gaps. Missing measurements are not proof of
a regression or improvement; use structural evidence for the claims it supports,
and keep unverified opportunities separate.

## Report actionable findings

For each supported finding, provide:

- Exact `path:line` or range at the inspected revision, the affected entry path,
  workload and scale.
- Cost mechanism and evidence, labeled measured or structurally proven, with
  latency/throughput/resource impact and material uncertainty.
- The simplest correction, behavior and safeguards preserved, and focused
  validation that would expose the regression or verify the improvement.

Rank by actual impact using the adopting repository's severity rules. When a caller
such as pr-review supplies a finding format, report in that format instead and
combine shared causes rather than duplicating findings. Keep suspected opportunities
separate; unsupported micro-optimization is not a blocker. If no material findings
remain, say so and record the scoped paths and evidence limits honestly.

Review alone grants no edit, approval or merge authority and bypasses no repository
checks.
