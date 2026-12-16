# Cross-domain research protocol

## Research question
Translate the user request into a falsifiable engineering question: system boundary, input, output, measurable acceptance, failure classes, data sensitivity, and operating constraints.

## Source order
1. Live implementation and reproducer in the actual project.
2. Original standards, vendor docs, primary papers and upstream source.
3. Issue trackers, PRs, benchmarks, incident reports, independent reproductions.
4. Community commentary as context rather than proof.

For a changing technology, capture the version, publication date, and observation date. Compare event date against publication date when relevant. Read beyond a README: inspect execution path, data model, concurrency assumptions, error/recovery path, tests, and maintenance activity. If tooling cannot inspect a source, mark it unverified.

## Transfer analysis
For each external system capture:
- Origin problem and measured outcome.
- Mechanism (scheduler, state machine, DAG, indexing, learning loop, safety boundary, etc.).
- Assumptions: time semantics, process model, consistency, resource budget, permissions.
- Analogue in target project.
- Required adaptation and minimal prototype.
- Counterexample/test that would reject the transfer.

Prefer a short evidence-backed shortlist over ten unsupported comparisons.

## Technical decision
Compare candidates against correctness, reuse, complexity, integration friction, latency/throughput, diagnosis, security, safety, ownership, lifecycle cost, and rollback. Offer a recommendation only when evidence supports it. Clearly tag proposal vs observed result.

## Reproducibility
Record repository, branch, commit, file paths, experiment/CSV/log IDs, configuration, expected and observed metrics, and test outcome. Preserve raw evidence. Separate the observed claim from the inferred root cause. Never treat a single bench run as a universal guarantee.
