# Spec: testing note in CONTRIBUTING.md (#69)

## Problem
Contributors are not told plainly to run the test suite before opening a pull request.

## Behaviour
CONTRIBUTING.md gains one sentence telling contributors to run the tests before they open a pull request.

## Scope
Only `CONTRIBUTING.md`, one added sentence in or next to the contribution steps. Existing text is not changed.

## Non-goals
No other file, no change to existing wording, no CI or infrastructure change.

## Acceptance criteria
1. CONTRIBUTING.md has one sentence telling contributors to run the tests before opening a pull request.
2. The sentence is in or near the contribution steps; no other text changes.
3. No other file changes (apart from `.forge/requests/69/`).
