# Contribution standard

Use short-lived branches from the repository's integration branch. New repositories should use main. Do not rewrite existing integration branch history.

Branch names: type/lowercase-kebab-case. Supported types: feat, fix, refactor, perf, test, docs, chore, ci, build, style, security, revert.

PR titles and squash commit subjects: type: human readable message, derived from the branch name. GitHub may append the PR number when merging through its UI.

Complete the PR template. Keep the generated history block intact. Do not include secrets in commit messages or PR descriptions. The history block preserves original commit messages and hashes, not the original Git graph. If original commits must be retained independently, archive their head using protected refs before deleting branches.

Use squash merging only. Do not merge until required checks and reviews pass. Do not bypass repository protection.

## Administrator rollout

Configure repository merge settings: allow squash only, use PR title and PR body, delete head branches after merge. Preserve existing base branches and CI protections. Enable organization rulesets where supported by the plan, targeting integration branches with required PRs, linear history, blocked force pushes and deletion, required existing CI checks and PR history validation. Choose review counts appropriate to each team.

Install the following caller in each repository at .github/workflows/pr-history.yml (pin the reusable workflow to a reviewed commit SHA after merging this proposal):

```yaml
name: PR history
on:
  pull_request_target:
    types: [opened, reopened, synchronize, edited, ready_for_review]
permissions:
  contents: read
  pull-requests: write
concurrency:
  group: pr-history-${{ github.event.pull_request.number }}
  cancel-in-progress: false
jobs:
  history:
    uses: Cherryvue/.github/.github/workflows/reusable-pr-history.yml@main
```

The target-context workflow uses API data only; never check out or execute PR code in this privileged workflow. Review organization Actions policy and fork PR behavior. Changes to PR metadata made by GITHUB_TOKEN do not trigger another workflow run. Test the caller and required check behavior on a pilot PR before enabling enforcement: pull_request_target checks may attach to the base SHA, so use a separate read-only pull_request check on the PR head for required enforcement. Do not mark the metadata workflow itself required until verified.

For exact squash subjects without GitHub's automatic PR suffix, use a reviewed explicit merge command with the current head SHA and validated PR title/body; do not enable unattended merging by default.
