# Plan
Edit `README.md` only: replace the single "Prerequisites:" sentence under "## Getting started" with a bullet list.

Decisions
- Facts are taken from the repo: `global.json` (10.0.100, latestFeature), AppHost Aspire 13.1.0 SDK (Redis/SQL resources, needs container runtime), Testcontainers.MsSql/Redis in `Directory.Packages.props`, `eng/check-coverage.sh` (bash, awk, grep), `dotnet-tools.json` (reportgenerator restored by `dotnet tool restore`).
- The Developer must verify each claim before writing it (e.g. whether the AppHost uses a local Redis container vs `ConnectionStrings:redis`, whether `azd`/Azure CLI is really required to run) and omit anything unsupported. Keep it short.
- Keep wording consistent with CONTRIBUTING.md ("Docker must be running").

Risks: wrongly claiming a requirement (e.g. Azure CLI login) — mitigated by verifying in AppHost source.

Verification: AC1–4 by reading the README diff against the cited files; AC5 by `git diff --name-only` showing just README.md.
