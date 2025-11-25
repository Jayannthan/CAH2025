# Implementation Steps (Automated)

1. Create a new GitHub org or use existing.
2. Create teams: backend-team, frontend-team, devops.
3. Create a repository using this template.
4. In repository settings:
   - Enable "Auto-delete branches on merge"
   - Require a default branch (main) and enable branch protection (require status checks)
   - Add required status checks: CI, SonarQube, gitleaks
5. Add secrets to the repo: SONAR_TOKEN, SONAR_HOST_URL (if not using sonarcloud)
6. Install GitHub Apps (optional): Stale, Dependabot, SonarCloud
7. Configure webhooks for Slack/Teams notifications on build fail.
