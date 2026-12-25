---
description: "Dependency upgrade review rules. Load only when the request is check dependencies or an explicit dependency upgrade review."
---

# Dependency upgrades (only when requested)

- Check direct dependencies in manifests, lockfiles, runtime requirements, and existing environment evidence. Distinguish declared constraints from locked or installed versions; mark unknown versions as unknown.
- Use authoritative package sources or package-manager queries only if they will not install, synchronize, or rewrite files. Do not run upgrades or change lockfiles during review. Do not send private dependency information to external services without approval or disclose credentials or private registry details.
- For each candidate, cite compatibility evidence for the runtime, breaking changes, project constraints, and interactions with other dependencies. Say whether the manifest permits it. If recommending a version outside the range, explain why and identify a useful in-range alternative when known. An allowed version does not prove resolution or application compatibility.
- For a dependency-only request, return a short upgrade plan instead of the general idea scorecard: rank candidates by benefit and risk, list declared, resolved, and proposed versions, and suggest appropriate package-manager commands and relevant tests without running them. Flag unknown commands, unavailable sources, and unverified compatibility. Separate security concerns from routine updates; being current is not proof of safety. If no updates can be established, explain what was checked. Stop there unless the user asks for roadmap work.
