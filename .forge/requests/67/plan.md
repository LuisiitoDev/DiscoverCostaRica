# Plan
Add the sentence after line 1 of `CONTRIBUTING.md` with a blank line before and after, leaving the rest untouched.

Decision: the README starts with a title and a badge, so "first sentence" means the first prose sentence (the "Tourism catalog APIs…" line). It is copied as is to stay in sync, keeping the bold markup.

Risks: none; docs only.

Verification: `git diff` shows only the added sentence and blank line in CONTRIBUTING.md (AC1, AC3). Text compared to README line 5 (AC2).
