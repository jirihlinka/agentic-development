# Implementation handoff

Write this in the target project's issue, brief or specification. Pair it with the [agentic development template](README.md) and `$hybrid-orchestrator`.

## Required

- **Target.** Repository or workspace. Specify a base revision only when it matters. The current workspace is sufficient when it identifies the target.
- **Outcome.** Who needs to do what, and what should change for them.
- **Scope.** Important behavior, exclusions, constraints and compatibility requirements specific to this feature.

## Add when the feature needs it

- **Examples or mandatory checks.** Representative inputs, expected outcomes, unusual cases, required environments or specific live evidence. The coordinator derives the rest of the acceptance criteria.
- **Design constraints.** Required interfaces, storage rules, existing architecture decisions, performance limits or relevant prior work.
- **Dependencies and access.** Service and account context, authorized operations, fixture locations and existing access instructions. Reference where credentials are managed and omit their values.
- **Delivery.** An unusual artifact or result location, a specific branch, a local-only exception, or any separate PR, merge, release or rollout scope. Committing and pushing to GitHub follow the [template default](README.md#default-github-delivery).
- **Known gaps.** Unresolved product decisions, unavailable prerequisites or questions that discovery should answer.

The [workflow](WORKFLOW.md) supplies design, incremental testing, feature acceptance, regression checks, documentation and the implementation result. Only add instructions about these when the feature changes the defaults.
