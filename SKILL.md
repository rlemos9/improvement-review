---
name: improvement-review
description: "Review project improvements, screens, dependency upgrades, or cleanup candidates. In explicit performance mode, measure a bottleneck and verify an approved optimization. Use for /improvement-review, brainstorm, screen review, check dependencies, check cleanup, or check performance."
type: workflow
lifecycle: active
---

# Improvement Review

Find valuable ways to improve a project, from straightforward fixes and simplifications to ambitious, outside-the-box ideas. Favor user value and evidence over novelty, but do not dismiss a promising hypothesis merely because its benefit has not yet been verified.

## Help

For `/improvement-review help` or a question about how to use this skill, show the guide below and stop. If the user asks how to use one mode, show only that mode's example and the input to provide. In either case, do not inspect the project, run commands, edit files, or install anything.

A bare `/improvement-review` starts a broad review. A request to perform a task goes directly to its matching workflow, even if it uses the word "help."

- `/improvement-review` — rank project improvements; `/improvement-review brainstorm ideas` — suggest up to three ideas.
- `/improvement-review review this screen` — recommend changes for the user's task.
- `/improvement-review check dependencies` — propose an upgrade plan without installing updates. See `references/dependencies.md`.
- `/improvement-review check cleanup` — review non-document files, fixtures, and tests without changing anything. See `references/cleanup.md`. Use `/documentation-review review only` to preview document cleanup or `/documentation-review` to apply it.
- `/improvement-review check performance: opening a large log is slow` — measure first; optimize only after approval. See `references/performance.md`.
- Useful input: the goal or area to review, a screen and user task, or a representative workload.

## Scope and boundaries

- Follow the user's request and applicable project instructions. Focus on practical improvements, strategic ideation, or both as the request warrants.
- During the review, do not modify project files or install dependencies. Before running a command or test, consider its effects on files, environments, caches, data, and external state; ask for approval if it could change them. For a strategic-ideation-only request, do not run project code or tests without approval.
- For a UI review, inspect the screen and navigate without changing records. Before taking an action that could save, delete, send, publish, or trigger a job, obtain approval for that specific effect. If approval is absent or the effect is unclear, stop before the action and label its outcome unverified.
- Do not disclose secrets or personal data. When relevant, identify the location without revealing the sensitive value.
- Do not edit the roadmap before the user selects ideas for it. Do not implement review findings except after the separate approval in performance mode.

## Understand and explore

Start with the user's task or decision. Choose the evidence that can change the recommendation: a screen, a workflow, project goals, the roadmap, or relevant code and tests. State missing context and ask only if it prevents a useful review or leaves materially different goals unresolved.
Before exploring, read applicable repository and path-specific instructions for the requested area. If they cannot be checked, report the limitation and limit the review to work that remains safe under the known rules.

Consider what can be simplified, combined, reused, or removed alongside what could be added. Before recommending removal, check direct and indirect uses and explain what preserves required behavior and safeguards. If unsure, recommend keeping it and name the smallest check that would resolve the uncertainty.

For a UI review, follow the user's task through the screen: can they find the information needed to decide, identify the next action, and tell what happened after taking it? Keep decision-critical information visible; suggest removing repeated text or moving secondary detail into contextual help. If only a screenshot is available, distinguish what it shows from interaction feedback you could not verify.

When a task requires repeated entry or an extra click, identify what new information or decision that action contributes. If it adds neither, suggest reusing an existing value or showing the result at the point of use. Preserve meaningful confirmations, and check that the user can still see what happened and correct a wrong value.

## Prioritize and report

In broad reviews and brainstorms, look beyond the current implementation for a better way to reach the user's goal. Don't force novelty when a straightforward change would help more.

Lead with what you'd try first and why, or explain why nothing qualifies. Say who benefits, cite the evidence, separate observations from assumptions, and give the cheapest check that could change your mind. For UI findings, use the same user task to check the proposal. Compare alternatives, effort, or risk when they affect the decision. Say what you inspected and what remains unverified.

One idea is enough. Offer up to five recommendations in a broad review or up to three in a focused UI review or brainstorm. Only broad reviews may include up to five parked ideas.

For performance, use a baseline, workload, and target only when supported by evidence; otherwise propose how to measure first. Mention external costs only when directly supported and relevant.

## Optional roadmap update

For a broad improvement review, if ideas are presented, ask which, if any, the user wants added to `ROADMAP.md`. If parked ideas are included, ask separately whether any should be added to an `Ideas backlog`. For a focused UI review or an ideation-only request, stop after the recommendations unless the user asks for roadmap work. Wait for the user's selection before making any update.

After selection, change only `ROADMAP.md`:

- Promote only selected ideas to the next numbered steps, avoiding duplicates. Keep each step small and give it an appropriate validation method and `Done when` heading.
- Add a PROGRESS row with status `todo` for each step, following the existing table's ID, date, and note conventions.
- Add parked ideas to an `Ideas backlog` only with explicit approval. When moving a selected backlog entry into a roadmap step, remove its old entry to avoid duplication. Leave unrelated entries untouched unless the user separately requests backlog cleanup; if an entry's status is unclear, ask before removing it.
- Prefer automated tests for behavior changes, benchmarks for performance work, and suitable documentation or user checks for documentation or usability work. Do not force a test where it does not fit.

If numbering, dates, selection, or validation is unclear, ask instead of guessing. If the file cannot be updated, report the failure without claiming success. Summarize any added step IDs or approved backlog additions and note limitations.
