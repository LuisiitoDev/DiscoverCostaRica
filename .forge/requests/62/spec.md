# Spec: README prerequisites (issue #62)

## Problem
README "Getting started" has a one-line prerequisites sentence ("the .NET 10 SDK (pinned in `global.json`) and Docker"). It does not give the exact pinned SDK version, says nothing about the container runtime role, and omits other tools the commands need.

## Behaviour
Replace the sentence at the start of "Getting started" (README.md line ~70) with a short **Prerequisites** list naming:
- .NET SDK `10.0.100` (`global.json`; `rollForward: latestFeature`, so later 10.0.1xx feature bands also work; no prereleases).
- A running container runtime (Docker) — needed by the Aspire AppHost (Redis container) and by the Testcontainers SQL Server/Redis tests.
- Bash (for `eng/check-coverage.sh`; coverage step only), and the `reportgenerator` tool restored by `dotnet tool restore` (no manual install).
- Azure access only for running the AppHost (the parameters table already below) and `RequiresAzure` tests; not needed for the test command shown.
- Optionally `azd` for the `azd` environment option mentioned below (verify against repo).

## Scope / non-goals
Only `README.md`. No code, tests, CI, or other docs (CONTRIBUTING.md, specs) changes.

## Acceptance criteria
1. A Prerequisites list is the first content in "Getting started", before the code block.
2. It states the SDK version matching `global.json` (10.0.100).
3. It names a container runtime and why (Aspire host, Testcontainers tests).
4. It lists any other tool needed by the commands in the section, each justified by repo content.
5. Only `README.md` changed; README renders fine and existing content is unchanged otherwise.
