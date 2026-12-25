---
description: "Explicit performance mode workflow. Load only for check performance or an explicit request to measure or profile a specific operation."
---

# Check performance (explicit mode only)

Use `/improvement-review check performance` or an explicit request to measure or profile a specific operation. A general request for improvement ideas, even about speed, stays in review-only mode: suggest a measurement rather than running a profiler. In performance mode use the workflow below instead of the general exploration, scorecard, and roadmap steps.

1. Establish the user-visible operation, representative input and workload, metric, and any user target. Inspect relevant project guidance, implementation, tests, and existing benchmarks. Ask if the workload or success criterion is unclear. Check the working tree and preserve existing changes.
2. Prefer an existing benchmark or profiler; otherwise propose the smallest reproducible measurement before running it. Follow the review's command approval rules. Obtain approval for costly workloads, do not overwrite source or benchmark data, and do not send private inputs or code to external profiling services.
3. Record the command, environment, input size, warm-up, repetitions, and baseline range. Trace measured hotspots and check correctness constraints. If evidence is insufficient, report what is unknown and the next measurement; do not invent a bottleneck, target, or speedup.
4. Report the workload, baseline, and strongest supported opportunity, with expected impact, effort, risk, confidence, and exact validation. Stop without editing until the user selects an opportunity and approves a focused implementation plan.
5. Only after approval, implement the selected optimization. Run the relevant correctness tests; add or update a focused test if existing coverage does not check the behavior at risk. Do not add dependencies without approval.
6. Repeat the baseline workload using the same method and comparable inputs, repetitions, and conditions. Report changed files, test results, raw before/after measurements, variability, and whether the user's target was met.
When optimizing tests, say whether the timing covers one test or the whole suite. If a check is removed or replaced, name the regression that would still make a retained test fail. Fewer checks passing faster is not evidence of a speedup at the same quality.
7. If correctness fails, report the failure regardless of timing. If required validation could not run, report what remains unverified. For comparable results, distinguish improvement, regression, and inconclusive evidence: do not claim a speedup when the difference is within normal variation or there are too few samples. Explain any limits on comparison.
