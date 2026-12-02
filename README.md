# Agentic development template

Start an implementation with three inputs: this template, a feature-specific handoff, and the installed `$hybrid-orchestrator` skill. The template supplies the engineering workflow. The handoff supplies the feature. The skill controls execution and verification.

## Start an implementation

Send the agent a short request with accessible paths or links:

```text
$hybrid-orchestrator LOCAL_OFFLOAD

Implement <feature handoff> in <target repository or workspace>.
Apply https://github.com/jirihlinka/agentic-development/blob/main/README.md
as the development template.
```

Omit the target from the request if the handoff or current workspace identifies it unambiguously. For a reproducible run, use commit permalinks for the template and handoff, and follow the template's relative links at that revision. An issue, backlog item or specification can serve as the handoff. Use the [handoff scaffold](IMPLEMENTATION-HANDOFF.md) when writing a new one.

| Input | What it provides |
| --- | --- |
| [This template](README.md) | The default engineering work, deliverables and acceptance evidence |
| [Feature handoff](IMPLEMENTATION-HANDOFF.md) | Target, desired behavior, scope, constraints and any feature-specific exceptions |
| `$hybrid-orchestrator` | Routing, approved providers and models, execution, recovery and private verification records |

Requesting implementation includes **architecture and design, incremental tests, acceptance tests, relevant regression checks, documentation and an implementation result**. The handoff can focus on the intended change and its constraints. For a small fix, capture the design decision, executed regression and documentation impact in the delivery summary. Material changes warrant more detail where future maintainers need it.

## Default GitHub delivery

For a GitHub-backed project, an implementation request using this template includes committing the in-scope changes and **pushing them to the target GitHub repository**. Use the branch specified in the request or handoff. Otherwise, use the project's normal contribution branch or create a feature branch. Verify that the remote branch points to the delivered commit and link that commit in the implementation result.

An explicit local-only delivery request or a project or host restriction overrides this default. If access or a push fails, preserve the local commits and report GitHub delivery as blocked. Pull requests, merges to protected or default branches, releases and deployments follow their own authorization and project rules.

## Instructions for the implementing agent

1. Apply the installed skill. Use the user's explicit routing mode, or the skill's default `LOCAL_OFFLOAD`. The coordinator owns design, decomposition and independent acceptance. Route suitable bounded work to the approved local worker. Discover actual capabilities and use the skill's authorization, continuation, evidence and fallback rules.
2. Follow the [development workflow](WORKFLOW.md) for baseline discovery, design, worker briefs, incremental tests, acceptance and delivery. Infer observable criteria from the handoff and repository, then perform the authorized work.
3. Record the [implementation result](IMPLEMENTATION-RESULT.md) in the repository's existing result location, an authorized PR description, or the delivery summary. Link the tested revision and record the independently verified GitHub branch and commit separately from any live verification or deployment.
4. Use the [worked example](EXAMPLE.md) if you need to see how a short handoff turns into a design, checks and a result.

Adapt commands, architecture and artifacts to the target project. The installed skill and live host determine providers, tooling and execution policy. Keep repository writes within the requested feature scope. Follow applicable project instructions and host controls for GitHub and any further delivery actions.
