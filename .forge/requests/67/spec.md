# Spec: one-line project summary in CONTRIBUTING.md (#67)

## Problem
CONTRIBUTING.md starts with `# Contributing` and goes straight to GitHub Flow, never saying what the project is.

## Behaviour
Insert one sentence directly under the `# Contributing` title, copied verbatim from the first sentence of README.md's description paragraph:
"Tourism catalog APIs for Costa Rica (provinces, cantons and districts, beaches, volcanoes, traditions and dishes) built as **.NET 10 microservices** on **Clean Architecture**, orchestrated with **.NET Aspire** and deployed to **Azure Container Apps**."
(The README title `# Discover Costa Rica` and the CI badge are not sentences; the first sentence is the paragraph above.)

## Scope
CONTRIBUTING.md only. Non-goals: editing README, rewording the sentence, other CONTRIBUTING changes.

## Acceptance criteria
1. A single sentence sits under `# Contributing`, separated by blank lines.
2. Its text equals README.md's first sentence.
3. No other file or line of CONTRIBUTING.md changes.
