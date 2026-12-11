# Spec: Link CONTRIBUTING.md from the README (#71)

## Problem
Readers of README.md should find the contribution guide at the end of the file.

## Behaviour
README.md ends with one new line: `See [CONTRIBUTING.md](CONTRIBUTING.md) for how to contribute.`

## Scope / non-goals
Only README.md changes, by appending one line. No other text or file changes.

## Acceptance criteria
1. README.md's last line links to CONTRIBUTING.md.
2. No other text in README.md changes (the diff is additions only).
3. No other file changes.
