# Plan

Insert one new bullet at the top of the list in step "4. Open a pull request against `main`" (CONTRIBUTING.md, before the "Fill in the template" bullet):

`- Run the test suite (see step 3) before you open the pull request.`

Reason: step 4 is where the pull request is opened, and a bullet adds no new heading or restructuring. It reuses the commands in step 3, so they are not duplicated. Existing lines stay untouched (pure addition).

Risks: none. Docs only.

Verification: `git diff` shows only one added line in CONTRIBUTING.md and no other file changed (AC 1-3).
