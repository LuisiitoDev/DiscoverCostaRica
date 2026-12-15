# Spec: describe docs/ and eng/ in README layout

## Problem
The README "Repository layout" block lists `eng/` only as "Build scripts (coverage gate)" and omits `docs/`.

## Behaviour
In README.md, "Repository layout" code block: add a line for `docs/` and make the `eng/` line describe its contents accurately.
- `docs/`: holds `architecture.md`, the pre-spec-006 system architecture document (marked superseded; current design is in specs/006 and the constitution).
- `eng/`: holds `check-coverage.sh`, which fails when merged line or branch coverage is below a minimum (default 80%).

## Scope
README.md only. Non-goals: code, docs/ or eng/ changes, other README sections.

## Acceptance criteria
1. A `docs/` line exists in the layout block, accurately describing its content.
2. The `eng/` line accurately describes its content.
3. Column alignment and style match the existing lines.
4. No file other than README.md changes.
