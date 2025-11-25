# Developer Manifesto - Repository Template

This repository is a **scaffold** implementing the Developer Manifesto:
automation, policies, and templates to enforce repo hygiene, CI, PR etiquette,
branch discipline, quality gates (SonarQube), secret scanning, and developer workflows.

## What's included
- CI pipeline (`.github/workflows/ci.yml`) for build + test + SonarQube analysis
- PR template, CODEOWNERS, CONTRIBUTING, and issue templates
- `gitleaks` configuration to prevent secrets
- `commit-msg` hook to enforce Conventional Commits (script in `hooks/`)
- `sonar-project.properties` - example Sonar config
- `templates/` - repo template files and sample backend/frontend placeholders
- `docs/GOVERNANCE.md` - organisation governance & policies derived from the manifesto

## How to use
1. Download and extract this repository scaffold.
2. Copy it as a **template repository** in GitHub (Settings -> Use as template).
3. Update values in `sonar-project.properties`, `gitleaks.toml`, and CI secrets (SONAR_TOKEN, SONAR_HOST_URL).
4. Enable branch protection rules and required status checks in the GitHub repo settings.
5. Configure CODEOWNERS and organization teams to match your structure.

## Quick links
- CI pipeline: `.github/workflows/ci.yml`
- PR template: `.github/PULL_REQUEST_TEMPLATE.md`
- Commit hook: `hooks/commit-msg` (install with `cp hooks/commit-msg .git/hooks/ && chmod +x .git/hooks/commit-msg`)
- Secrets scanner: `gitleaks.toml`

## Notes
This scaffold is intentionally generic to work for polyglot projects (Java/Node/Python).
Customize build steps in `.github/workflows/ci.yml` to match your language/runtime.
