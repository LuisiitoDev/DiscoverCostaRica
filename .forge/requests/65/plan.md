# Plan
Edit the layout block in README.md (around lines 106-117). Insert `docs/` after `tests/` (before `eng/`), and reword the `eng/` line, keeping the existing column alignment (descriptions start at column 27).

Proposed lines:
```text
docs/                     Architecture document (superseded by specs/006; kept for history)
eng/                      Build scripts: check-coverage.sh enforces the minimum line and branch coverage
```
Decision: keep one line each, as requested; mention superseded status so readers are not misled.

Risks: none (docs only).

Verification: AC1-2 by reading the diff against `ls docs eng` and the head of both files; AC3 by visual alignment; AC4 by `git diff --stat` showing only README.md.
