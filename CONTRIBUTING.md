# Contributing

Thank you for contributing! Please follow the Developer Manifesto standards:

- Add JIRA ticket reference in the branch name and PR title (e.g., `PAY-123-feature` / `[PAY-123] Add payment controller`)
- Use Conventional Commits (type(scope): subject). A commit-msg hook is included in `hooks/`.
- Write meaningful commit messages and small, focused PRs.
- Ensure all tests pass locally and in CI.
- Run `gitleaks` locally to scan for secrets before pushing.
- Refer to `docs/GOVERNANCE.md` for branch strategy and rules.
