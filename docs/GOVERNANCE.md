# Governance & Policies (Derived from Developer Manifesto)

## Branch Strategy
- Use trunk-based development.
- Keep 3 active feature branches per developer.
- Delete branches after merge or if empty.

## PR Rules
- All PRs must have a successful CI build.
- SonarQube Quality Gate must pass.
- PRs must be reviewed and approved by at least one CODEOWNER.

## Secrets & Large Files
- Never commit secrets. Use secrets manager or encrypted vault.
- Do not commit files larger than 5MB. Use artifacts or LFS where necessary.

## Responsibility
- First developer to break the build fixes it immediately.
- Broken builds trigger Slack/Teams alerts (CI integration).
