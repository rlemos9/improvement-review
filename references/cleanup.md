---
description: "Read-only cleanup review rules for non-document files, fixtures, and tests. Load when the request is check cleanup or an explicit non-document cleanup review."
---

# Check cleanup (review only)

For `/improvement-review check cleanup` or an explicit non-document cleanup review, inspect the requested area (otherwise the current repository). Documentation cleanup belongs to `/documentation-review`; do not invoke its edit mode as part of this read-only check. Do not edit ignore rules, move, archive, or delete files, even temporarily.

- Look for generated clutter, obsolete files, unused fixtures, and redundant tests. Check Git tracking and ignore status. Before calling a file unused, trace consumers in code, test discovery, build scripts, packaging, and documentation. No direct reference does not rule out a naming convention or a manual workflow.
- For tests, compare inputs, assertions, edge cases, and the behavior each protects. Recommend removal only if you can name a retained test and explain how it catches every regression the candidate guards against. For consolidation, identify what can be shared and which distinct cases and assertions must remain. Similar code or line coverage alone is not evidence of redundancy.
- For each candidate, cite the path or test, recommend **keep**, **ignore**, **consolidate**, or **remove**, and explain the evidence and the smallest verification needed. Recommend ignoring reproducible local output rather than deleting useful data; ignoring a tracked file does not untrack it. If usage or coverage is uncertain, recommend keeping it and state what would resolve the uncertainty.
- Report the scope and any limits, or say no candidates were found. Stop after the findings; do not apply cleanup or update the roadmap.
