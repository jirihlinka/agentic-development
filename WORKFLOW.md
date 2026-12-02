# Development workflow

Use this workflow with the target project's instructions, the feature handoff and the installed `$hybrid-orchestrator` skill. Scale the evidence and artifacts to the risk of the change. Each phase should leave enough evidence for the coordinator to make the next decision.

## 1. Establish the baseline

- Read the handoff, project instructions, nearby code, existing tests and relevant documentation. Verify the target, base revision, worktree state, normal entry points, callers and contracts. Include persisted data from older versions when the change could affect it.
- Identify owned, staged and unpublished changes before making edits. Select an isolated checkout or explicitly scoped working area when there is existing work, delegation, or potential overlap. Confirm the checkout can see unpublished dependencies before assigning work that depends on them.
- Execute bounded capability probes for the task's real tools, credentials and targets. For GitHub delivery, confirm the repository, intended remote and branch rules before committing. A catalog entry or accessible repository establishes availability to inspect. Successful terminal execution and any required authorized operation establish capability. Record baseline failures and the checks that ran.
- For an external contract, inspect authoritative documentation and confirm the behavior with a bounded authorized probe when required. Distinguish documented, observed and inferred behavior. Tie fixtures to observed shapes or documented examples. Resolve endpoint paths, schemas, units and status semantics before coding against them. A transient failure, denied request or ambiguous response does not establish that a feature is unsupported.

## 2. Design and derive acceptance criteria

- Translate the outcome into observable behavior through real entry points. Write a concise design before editing. Include the affected components and interfaces, data or control flow, retained contracts and consequential assumptions. Reuse existing architecture and justify new boundaries or dependencies. For broad changes, record material tradeoffs and the reason for the selected design in the project's design format.
- Define checks for the normal workflow and relevant boundary and recovery behavior. Record the expected result and the environment or fixture that can establish it. Mark the criteria that require live access early. For a missing prerequisite, continue the independent design, implementation and offline checks.
- Use the relevant rows below to decide how much design and verification the change needs.

| Change area | Design and acceptance to consider |
| --- | --- |
| UI or user workflow | Sketch the affected flow and states when the interaction changes. Fit the existing design system and check success, empty, loading and error states, keyboard access and relevant layouts when applicable. |
| Interface or integration | Request and response shapes, error semantics, access boundaries, limits and compatibility for existing callers. Compare to authenticated evidence where the feature depends on real services. |
| Stateful processing | Identity, units, timing and provenance where relevant. Define partial success, atomicity, retry, replay and concurrency behavior. Test interrupted work and existing data. |
| Migration or operations | Order of changes, compatibility during transition, observability, bounded rollout checks and a recovery path. Rehearse on isolated state before any authorized production operation. |
| Small fix | Record the affected behavior and the regression that proves the fix. Reuse existing design and docs where they already describe the contract. |

Choose routine, reversible details using the repository's conventions. Escalate unresolved product choices, missing authorization or irreversible changes with the minimum decision needed.

## 3. Implement and test in slices

- Break the work into independently verifiable slices with explicit dependencies. For each slice, identify the intended behavior, writable scope, output and the exact check to run. Keep callers working at each integration point and make application-side state changes retry-safe where the design requires it.
- Run a focused unit, component or integration check for each slice during development. Add or update tests when the required behavior is absent from existing coverage. Exercise negative paths where they can corrupt state, conceal an error or break callers. Use synthetic data for private or external inputs.
- Under `LOCAL_OFFLOAD`, prefer a bounded assignment such as one adapter, regression test or documentation slice. The coordinator retains decisions spanning interfaces and integrates the results. Follow the skill's live routing and scheduling rules for worker availability, retries and continuations.

A worker brief can use this shape:

```text
Slice and outcome:
Assigned checkout and expected base:
Read scope and allowed write paths:
Inputs, dependencies, and contracts to preserve:
Expected artifacts and validation commands:
Return: actual diff or files, executed checks and results, unresolved gaps.
```

Require the worker to confirm the actual checkout and base before writing. Give an unmistakable working directory and write scope. Assign a single writer per overlapping change. Keep credentials and raw private data out of worker inputs. The coordinator checks actual changes and test evidence before integration. If a worker writes outside its scope or returns placeholders, inspect both the intended and affected checkouts, preserve unrelated work, and repair or retry under the skill's policy. Treat a successful tool dispatch or a worker's completion message as progress evidence.

## 4. Verify acceptance independently

- Run each acceptance check against the integrated revision through the normal entry point. Compare the observed result with the criterion. Exercise failure, replay, recovery and older data when the feature depends on them. Rerun affected checks after integration or conflict resolution.
- Run relevant repository tests, lint, build and packaging checks. Verify deliverable assets or configuration where packaging can omit them. Use the skill's command runner for shell verification and its private evidence conventions for other actions.
- Separate a synthetic rehearsal from a live comparison. For authorized live checks, use bounded representative inputs and isolated state where possible. Record what the environment actually proved. If a required service, account, device or real dataset is unavailable, state the precise prerequisite and the affected criteria. Preserve successful independent work without claiming the blocked checks passed.
- Keep secrets, personal records and raw operational output out of source, prompts and shared evidence. Summarize observations using sanitized values, counts or status where appropriate.

## 5. Document and hand back

- Update affected user guidance, developer documentation and operational runbooks for changed behavior, interfaces or configuration. Include compatibility, recovery and migration steps where they matter. Record durable design decisions where the project keeps them. For a small change with no documentation impact, say so in the result.
- Check the final diff and worktree for unrelated edits, generated output, credentials and private data. Preserve existing workspace changes and commit the in-scope implementation and documentation.
- For a GitHub-backed project, push the reviewed commits to the target repository by default. Use the requested branch or the project's contribution workflow, with a feature branch as the fallback. Follow the [delivery exceptions](README.md#default-github-delivery). If a branch is protected or rejects a normal push, follow the permitted workflow and verify the resulting remote ref. If delivery remains blocked, retain the commits and record the exact blocker. A successful local commit alone leaves GitHub delivery open.
- Read the remote branch back and compare its commit with the delivered revision. Complete the [implementation result](IMPLEMENTATION-RESULT.md) with the actual base, tested revision, GitHub branch and commit link, changed behavior, evidence and any remaining blockers. Record separately any authorized pull request, merge, release or deployment that was verified.
