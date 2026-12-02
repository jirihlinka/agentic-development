# Implementation result

Copy this structure into the project's usual result location, an authorized PR description, or the delivery summary. Fill it from executed checks. Short changes can use a few lines with the same information.

## Status and revision

- **Status:** Use the installed skill's completion status. Note any scope where the work is implemented and a required check remains open.
- **Target and base:** Repository or workspace and starting revision.
- **Tested revision:** Commit or working-tree identity and the location of the changes.
- **GitHub delivery:** Verified repository, branch and commit link. If the push is blocked or the request calls for local-only delivery, give the local commit and the reason. Record any separately authorized and verified PR, merge, release or deployment.

## Delivered behavior and design

- Summarize the entry points, changed behavior, consequential design decisions and compatibility.
- Link updated documentation. Include any configuration, migration, recovery or operational steps. Record when documentation is unaffected.

## Verification

Record the acceptance criteria derived from the handoff and the checks that were run. Use the outcome vocabulary below for individual checks. Mark scope-dependent checks `not applicable` with a reason.

| Criterion | Command or procedure | Environment and revision | Observed outcome | Evidence |
| --- | --- | --- | --- | --- |
| <expected behavior> | <executed check or missing prerequisite> | <synthetic, integration or live, plus revision> | <pass, fail, blocked, or not applicable> | <sanitized result or private evidence reference> |

Include focused slice tests and relevant regression, lint, build and package checks. Record separately what a synthetic rehearsal and a live verification established. Link to evidence only where the audience can access it safely.

## Open work and execution notes

- Identify each failed or blocked criterion, the specific remaining prerequisite, its impact and the next action.
- Record material assumptions, pre-existing failures and scope changes. If offload or fallback affected delivery, summarize the executed routing and result using available skill evidence.
- Claim verified completion only when the required criteria have passed. For GitHub-backed implementation, include the verified remote revision before claiming delivery complete, unless the request explicitly permits local-only delivery.
