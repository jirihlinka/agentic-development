# Worked example

This fictional CSV import example shows how the [workflow](WORKFLOW.md) derives design and verification from a short handoff. The project, commands and outcomes below are illustrative.

## Feature handoff

- **Target.** The current repository's existing `import-csv` command.
- **Outcome.** An operator can rerun an import after an interrupted write without adding duplicate records or losing rows that were already committed.
- **Scope.** Keep the existing CSV format and command invocation. Report invalid rows with their line numbers. Stop when storage becomes unavailable and return a failure. A representative read-only comparison against the staging source is required for acceptance.

## Design and first slice

The coordinator checks the CLI and storage contract, including existing records and source row identity. In this example the project already uses a stable source key and a unique index. Reuse its upsert and transaction boundary. If a batch write fails, roll back that batch and keep earlier commits. A rerun upserts committed rows and processes the remainder. Report invalid rows through the existing diagnostics instead of retrying them.

Assign one worker an isolated checkout at the verified implementation base. Allow edits to the existing import adapter and its test file. Provide a synthetic file with two batches and a fixture that fails the second write. Ask the worker to return the actual diff and executed focused check. The coordinator integrates that slice and replays the test through the CLI against disposable state.

## Derived verification

| Criterion | How the coordinator would check it |
| --- | --- |
| Existing valid files still import through the CLI | Import a synthetic file and compare the stored records with the fixture. |
| A failed batch preserves earlier commits and can be replayed | Fail the second batch, verify the exit code and persisted rows, then replay twice and check row identities and counts. |
| Invalid rows report line numbers | Import a file with an invalid row and verify the diagnostic and the resulting stored records. |
| The importer handles representative source data | Compare the production-shaped input from an authorized staging read with the result in isolated state. |

## Example implementation result

**Illustrative status: BLOCKED.** In this example, the implementation and synthetic CLI rehearsal are complete, and the feature branch was pushed and verified on GitHub. The importer usage and recovery instructions explain how to replay the same file. The required staging comparison is open because there is no authorized staging read identity. Acceptance can resume when that access is available. The [result scaffold](IMPLEMENTATION-RESULT.md) shows where to record the tested revision and actual evidence.
