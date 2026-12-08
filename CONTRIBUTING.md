# Contribution standard

Use short-lived branches from development (or the existing develop/dev integration branch during migration). Repositories without a development branch require an agreed migration. Do not rewrite existing integration branch history.

Branch names: type/lowercase-kebab-case. Supported types: feat, fix, refactor, perf, test, docs, chore, ci, build, style, security, revert.

PR titles and squash commit subjects: type: human readable message, derived from the branch name. GitHub may append the PR number when merging through its UI.

Complete the PR template. Keep the generated history block intact. Do not include secrets in commit messages or PR descriptions. The history block preserves original commit messages and hashes, not the original Git graph. If original commits must be retained independently, archive their head using protected refs before deleting branches.

Use squash merging only for PRs targeting development/develop/dev. Use regular merge commits only for PRs targeting main; never rebase merge. Do not merge until required checks and reviews pass. Do not bypass repository protection.

## Administrator rollout

Configure repository merge settings: enable squash and merge commits, disable rebase, use PR title and PR body for squash commits. Delete only eligible working branches after merge. Preserve existing base branches and CI protections. Configure separate branch rulesets: main requires PRs and merge commits only, without linear history; development/develop/dev require PRs, squash only and linear history. Both rulesets block force pushes and deletion, require existing CI checks and applicable PR validation. Choose review counts appropriate to each team.

Automatic head branch deletion is enforced for the whole organization by `.github/workflows/repository-settings.yml`, which runs daily and on demand and sets `delete_branch_on_merge` on every non-archived repository. GitHub offers no organization-level ruleset or default for that setting, so a new repository is only covered once this workflow runs. It needs an `ORG_REPO_ADMIN_TOKEN` secret with repository administration write access across the organization and fails loudly when the secret is missing or a repository cannot be updated. Run it with `dry_run` to report drift without changing anything. GitHub never deletes a protected or default branch this way, so an integration branch used as a pull request head is safe.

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

## Protected branches and release policy

Protect main in every repository, irrespective of its default branch. Apply PR-only, no-force-push and no-deletion requirements to development and existing develop/dev branches as well. Require squash and linear history on development branches only. Require regular merge commits on main. Do not grant routine administrator bypasses. Keep existing CI and review requirements. Do not rename or create integration branches automatically.

Feature and fix branches squash merge into development. Promote reviewed changes directly from development/develop/dev to main through a PR using a regular merge commit. Never squash or rebase a promotion. Preserve the long-lived source branch. Promotion PRs are exempt from working branch naming and automated squash history generation.

Releases and version tags must reference commits on the first-parent history of main only. Development builds are not GitHub Releases. A release must fail if main does not exist or the selected commit is not on the first-parent history of main. Previously released commits remain eligible for maintenance of release metadata.

Use a protected version-tag ruleset (v*): restrict creation to a dedicated trusted release identity, restrict updates and deletion, and do not allow routine bypasses. The release identity must select a commit on the first-parent history of protected main before creating a version tag, and must validate the existing tag before publishing a release. GitHub Releases are tag-based, not branch-based; target_commitish alone does not establish provenance for existing tags. Restrict write access and release credentials to trusted publishers as appropriate. A validation workflow alone cannot prevent manual publication by users with sufficient repository permissions.

Call .github/workflows/reusable-release-validation.yml from the release pipeline before publication, passing the existing version tag as release_tag. Branch names and raw commit SHAs are not accepted as release inputs. Use the validated commit_sha output to build the release artifacts. Publish only against the existing validated tag (for example gh release create "$TAG" --verify-tag). Never move version tags. Pin the reusable workflow to its reviewed commit SHA.

The recommended trigger is a push of a version tag matching v*, or a manually dispatched release workflow accepting an existing version tag. A main branch push alone must not publish a release. A tag push made using GITHUB_TOKEN does not normally trigger another workflow; use an authorized release identity or explicit dispatch. Pre-release tags such as v1.2.3-rc.1 are also subject to the main-only rule.

Do not use a post-publication release event as the primary guard: it cannot prevent publication. Audit existing release workflows and publishing credentials before activation.
