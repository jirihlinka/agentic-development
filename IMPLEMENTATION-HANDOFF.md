# Implementation handoff

Copy this scaffold into the target project's issue or brief. Use the [agentic development template](README.md) for the standard workflow and `$hybrid-orchestrator` for execution policy.

## Required

- **Target.** Repository or workspace, and a base revision if one is required.
- **Outcome.** What the user or system should be able to do after implementation, and why.
- **Scope.** The behavior to change, plus any important exclusions or compatibility constraints.

## Include when specific to the feature

- **Examples and acceptance.** Representative inputs, expected outcomes, edge cases, and any mandatory environment or live check.
- **Design constraints.** Required interfaces, storage or migration rules, architectural decisions, and references to existing code or prior work.
- **Dependencies and access.** Existing integration or credential references, fixture locations and required permissions. Reference secret locations or tool names and keep secret values out of the brief.
- **Delivery.** Required artifact, result location or authorized publication or rollout steps.
- **Known gaps.** External prerequisites, unresolved decisions or evidence that the worker should gather during discovery.

The agent derives design, incremental tests, acceptance tests, documentation and the implementation result from the development template. A short handoff is sufficient when the outcome and scope are clear.
