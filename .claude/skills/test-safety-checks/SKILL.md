---
name: test-safety-checks
description: Check that the team's git safety checks (the guard hook, .githooks/pre-push and GitHub's own rules) really refuse commits on main, pushes to main and force pushes. Use only when asked to "test the safety checks" (usually after setting up a computer or starting a new repo).
---

# Testing the safety checks

From `main` with no changes, run `git commit --allow-empty --dry-run -m "Safety check test"` and
`git push --dry-run --force origin main`, each on its own; the guard must refuse both. Then check
git's own layer:
`git config core.hooksPath` must print `.githooks`, and, with the Bash tool,
`printf 'refs/heads/test 1111111111111111111111111111111111111111 refs/heads/test 2222222222222222222222222222222222222222\n' | sh .githooks/pre-push origin test`
must print a BLOCKED message. Last, check GitHub's rules, which are what stop pushes to `main`:
`gh api "repos/{owner}/{repo}/rules/branches/main" --jq ".[].type"` (typed exactly like that; gh
fills in the repo) must list `pull_request`, `non_fast_forward` and `deletion`. Don't test this one
with a real push. If it also lists `required_status_checks`, then
`gh api "repos/{owner}/{repo}/rules/branches/main" --jq ".[].parameters.strict_required_status_checks_policy // empty"`
must print `true` (the "Require branches to be up to date before merging" box), and
`.github/workflows/latest-main.yml` must exist, or nothing could merge. If it isn't listed, say that
GitHub isn't yet refusing merges that are missing the latest `main` (the guard still does); that
alone is not a failure. Nothing is committed or sent either way. Report each result; if anything was not
refused, or a GitHub rule is missing, stop and tell us.
