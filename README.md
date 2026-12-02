# Agentic development template

Use this template with a feature-specific implementation handoff and the [hybrid-orchestrator](#execution-policy) skill. Together they give the implementing agent the workflow, the feature requirements and the execution policy.

## Start an implementation

Send the agent this message with links or paths it can access.

```text
$hybrid-orchestrator LOCAL_OFFLOAD

Implement the feature in <implementation handoff> in <target repository>.
Apply https://github.com/jirihlinka/agentic-development/blob/main/README.md
as the development template.
```

The target repository can be named in the handoff or established by the current workspace. For repeatable runs, use a commit permalink for the template and handoff. Use the [handoff scaffold](IMPLEMENTATION-HANDOFF.md) when writing a new brief. A backlog item or an existing specification works when it establishes the intended outcome and scope.

## Inputs and defaults

| Input | What it provides |
| --- | --- |
| This template | The default engineering work and evidence required for implementation |
| Feature handoff | Target, desired behavior, scope, constraints and any feature-specific acceptance criteria |
| `$hybrid-orchestrator` | Routing, approved models, execution and verification policy, recovery and escalation |

**Requesting implementation with this template includes design, incremental tests, feature acceptance tests, relevant regression checks, documentation and an implementation result.** The handoff only needs to add requirements and exceptions specific to the feature. Use existing project artifacts and tooling where they cover the work. Scale the depth of each deliverable to the change. Small changes can record design, test evidence and documentation impact in the implementation result.

### Execution policy

Default to `LOCAL_OFFLOAD` through the installed skill. The cloud coordinator owns the design, work breakdown and independent acceptance. Route suitable implementation, testing, investigation and documentation work to the approved local worker. Follow the skill's live capability checks, routing, dispatch, recovery and private evidence conventions. Model IDs and fallback policy come from the skill. Follow an explicit policy override from the user.

## Workflow for the implementing agent

1. **Establish the baseline.** Read the handoff and target repository instructions. Verify the base revision, worktree status and existing behavior. Identify impacted entry points, callers, contracts and data written by earlier versions. Check required tools and authorized access with bounded probes. Preserve existing workspace changes. Record the baseline checks and any pre-existing failures.
2. **Turn the handoff into a design and acceptance criteria.** Translate the desired behavior into observable outcomes. Choose the simplest design that fits the existing architecture. Identify affected components, interfaces, data flow and compatibility. Where relevant, decide how to handle data migration, partial failures, retries, concurrent work and rollback. Record consequential decisions and assumptions. Resolve routine, reversible choices from repository conventions and available evidence. Continue independent work when external prerequisites are missing. Ask for input when a material scope, access or irreversible decision remains unresolved.
3. **Implement and test in slices.** Define the expected output and validation command for each slice or worker assignment. Run targeted unit, component or integration checks as the work progresses. Reuse existing coverage and add focused tests where new behavior, a failure path or a regression would otherwise go unchecked. Use synthetic fixtures for private or external data. Exercise the feature through its normal entry points.
4. **Verify acceptance independently.** Trace each criterion to an executed check and record the result. Cover the main workflow and relevant boundary and recovery cases. Run the project's relevant regression, lint, build and packaging checks. When acceptance depends on real services, devices or a deployed environment, distinguish offline rehearsal from live verification. Use authorized access and isolated state where possible. Record unavailable checks with the exact prerequisite and the remaining impact.
5. **Update documentation and deliver.** Update affected user, operator and developer instructions where behavior or configuration changes. Cover usage, setup, compatibility and recovery where relevant. Record the implementation result in the repository's existing result location, PR description or final delivery summary, following the handoff. Apply the project's review and publication conventions within the authorized scope. Treat merging, releasing and deploying as separately scoped operations.

Keep credentials, personal records and raw operational logs out of commits, public reports and prompts. Reference private evidence by a safe identifier and include sanitized summaries when needed.

## Implementation result

Include:

- **Status and revision.** Identify the base and tested revision, and link the changes.
- **Delivered behavior and design.** Summarize entry points, consequential decisions, compatibility and assumptions.
- **Verification.** For each acceptance criterion, give the command or procedure, tested environment, observed result and evidence reference. Include relevant targeted tests and regression/build results.
- **Documentation and operation.** Link updated docs and record any setup, migration or recovery requirements.
- **Open work.** State failed or unexecuted checks, the specific blocker and the next step. Claim verified completion only when required checks have passed. Follow the skill's evidence and status conventions.

See [IMPLEMENTATION-HANDOFF.md](IMPLEMENTATION-HANDOFF.md) for the feature-specific input.
