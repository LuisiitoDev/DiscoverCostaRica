# Plan
Append a blank line, then the link line, to the end of README.md. The file currently ends with the License paragraph. The line `See [CONTRIBUTING.md]...` already exists in the Flow paragraph; that text stays as it is.

Verification:
- AC1: `tail -n 1 README.md` shows the link line.
- AC2: `git diff` shows only added lines, with no removed lines.
- AC3: `git diff --stat` lists only README.md.

Risks: low. Keep the trailing newline convention.
