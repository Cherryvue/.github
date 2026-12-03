# Cherryvue Developer Workflow

This handbook defines the shared Git, pull request, change history and release conventions for Cherryvue repositories. Read the quick start first; use the remaining sections as a reference.

**Rollout status:** this policy and reusable workflows are proposed in a draft PR. Until repository settings, required checks and rulesets are activated and tested, the rules are a documented standard, not a guarantee of server-side enforcement.

## Contents

- [Quick start](#quick-start)
- [Branch model](#branch-model)
- [Naming conventions](#naming-conventions)
- [Daily development](#daily-development)
- [Pull requests](#pull-requests)
- [Squash merge and history](#squash-merge-and-history)
- [Promotion to main](#promotion-to-main)
- [Tag-based releases](#tag-based-releases)
- [Hotfixes and rollbacks](#hotfixes-and-rollbacks)
- [Protected branches and tags](#protected-branches-and-tags)
- [Troubleshooting](#troubleshooting)
- [Administration and automation](#administration-and-automation)

## Quick start

1. Identify the repository's integration branch: development or existing develop/dev; repositories without one need an agreed migration.
2. Fetch the latest changes and create a short-lived branch named type/lowercase-kebab-case.
3. Implement one coherent change, commit locally and run the project's checks.
4. Push your branch and open a PR against the integration branch.
5. Complete all PR sections; leave the generated history block intact.
6. Resolve review comments, ensure CI and required checks pass, and squash merge.
7. Delete the working branch after merge. Promote reviewed changes to main separately where applicable.
8. Only an authorized release publisher may create a version tag from main and publish a release against that tag.

## Branch model

| Branch | Purpose | Protected | Releases |
| --- | --- | --- | --- |
| main | Stable, release-ready code | Yes | Version tags from its history only |
| development | Integration of reviewed changes | Yes | No |
| develop / dev | Existing integration branch aliases | Yes | No |
| type/description | Short-lived working branch | No by default | No |

New repositories should use protected main and development branches. Do not create, rename or delete existing long-lived integration branches without an agreed migration. Main must remain protected even when it is not the default branch.

Typical two-branch flow:

```text
feat/stock-reservation
        |
        | PR + squash
        v
development
        |
        | reviewed promotion PR + merge commit
        v
main
        |
        | authorized version tag
        v
v1.2.0 -> validation -> build/test -> GitHub Release
```

A push to main does not itself create a release. Development builds are not GitHub Releases.

## Naming conventions

Branch: `type/lowercase-kebab-case`

PR title and squash commit subject: `type: human readable message`

The colon is not valid in a Git branch name. The automation converts the first slash to a colon followed by a space, and hyphens in the description to spaces.

| Type | Meaning | Example branch |
| --- | --- | --- |
| feat | New functionality | feat/stock-reservation |
| fix | Bug fix | fix/inventory-concurrency |
| refactor | Restructuring without intended behavior change | refactor/order-model |
| perf | Performance improvement | perf/inventory-queries |
| test | Test coverage or corrections | test/reservation-coverage |
| docs | Documentation | docs/developer-workflow |
| chore | Maintenance | chore/update-dependencies |
| ci | CI/CD automation | ci/deployment-pipeline |
| build | Build system or build configuration | build/package-bundling |
| style | Formatting without behavior changes | style/format-source |
| security | Security improvement | security/validate-tokens |
| revert | Reversal of a previous change | revert/stock-reservation |

Examples:

```text
feat/stock-reservation-engine -> feat: stock reservation engine
fix/inventory-concurrency -> fix: inventory concurrency
ci/deployment-pipeline -> ci: deployment pipeline
```

Branch validation:

```regex
^(feat|fix|refactor|perf|test|docs|chore|ci|build|style|security|revert)/[a-z0-9]+(-[a-z0-9]+)*$
```

Subject convention:

```regex
^(feat|fix|refactor|perf|test|docs|chore|ci|build|style|security|revert): .+$
```

Use descriptive lowercase ASCII branch names. No spaces, underscores, nested slashes or uppercase letters. The current workflow does not accept scoped subjects such as feat(inventory): message as the generated format. GitHub may append a PR number to the squash subject in its UI; an exact subject requires a controlled API merge.

Working commits may be incremental or temporary; meaningful subjects are recommended but the strict naming convention applies to branch-derived PR titles and final squash commits. Never put secrets, credentials or sensitive data in Git history, commit messages or PR descriptions.

## Daily development

Example for a repository using development (substitute develop or dev where appropriate):

```bash
git fetch origin --prune
git switch development
git pull --ff-only origin development
git switch -c feat/stock-reservation-engine

# Implement the change and run repository-specific checks.
git status
git add src/ test/
git commit -m "feat: implement reservation service"
git push -u origin feat/stock-reservation-engine
```

Open the PR:

```bash
gh pr create --base development --title "feat: stock reservation engine"
```

Complete the PR template in GitHub or in the CLI editor. Use a draft PR while work is incomplete. Keep the scope small enough to review, test and revert independently. Do not bundle unrelated refactoring, fixes and features into one PR.

When the target branch changes, update the working branch according to the repository's policy, resolve conflicts and rerun checks. Do not force-push protected branches. Avoid rewriting shared working branches without coordination.

## Pull requests

Use the [PR template](PULL_REQUEST_TEMPLATE.md). Each PR must explain what changed and why.

| Section | Required content |
| --- | --- |
| Summary | Purpose and outcome |
| Changes | Concrete functional and technical changes; Added/Changed/Fixed/Removed headings may help |
| Database Changes | Schema, migrations, data changes, or None |
| API and Event Contracts | Endpoints, events, compatibility, or None |
| Testing | Checks actually executed and their results; disclose anything not tested |
| Breaking Changes | Incompatibilities and migration instructions, or None |
| References | Related issues and documentation, or None |
| Included Commits | Generated original commit hashes and messages; do not edit the markers |

The current automation validates non-empty Summary, Changes, Database Changes, API and Event Contracts, Testing and Breaking Changes. References are a documentation convention rather than an enforced field. Use None only when the section genuinely does not apply; placeholder comments do not count as content.

Example:

```markdown
## Summary
Implement transactional inventory reservations.

## Changes
- Add reservation service and expiration handling.
- Prevent concurrent over-reservation.

## Database Changes
- Add reservation table and migration.

## API and Event Contracts
- Add reservation creation endpoint.

## Testing
- Unit and integration tests passed.
- Load testing not executed.

## Breaking Changes
None.

## References
- Related issue: #120

## Included Commits
<!-- history:start -->
<!-- history:end -->
```

For working PRs targeting development, develop or dev, the metadata workflow derives the title from the source branch and refreshes the generated commit history when the PR is opened, updated or edited, provided the caller is installed. It preserves the manually authored description outside the history markers. Working PRs exceeding 250 commits must be split; the current implementation refuses incomplete commit lists.

Before merge:

- [ ] Correct base branch and compliant source branch name.
- [ ] One coherent change with a complete PR description.
- [ ] Migration and compatibility impacts documented.
- [ ] Required CI checks pass for the current PR head.
- [ ] Review requirements satisfied and conversations resolved.
- [ ] Generated commit history is current.
- [ ] Correct merge method selected: squash into development, merge commit into main.

## Squash merge and history

One working PR produces one squash commit on development (or develop/dev). Main preserves those commits through regular merge commits. Use the PR title as the squash subject and the complete PR description as the body. Verify both before merging; do not replace the description with an empty body or a short list of working commits.

Example final history:

```text
feat: stock reservation engine
fix: inventory concurrency
refactor: order domain model
ci: deployment pipeline
```

Example squash commit body:

```text
feat: stock reservation engine

## Summary
Implement transactional inventory reservations.

## Changes
- Add reservation service.
- Prevent concurrent over-reservation.

## Database Changes
- Add reservation table and migration.

## API and Event Contracts
- Add reservation creation endpoint.

## Testing
- Unit and integration tests passed.

## Breaking Changes
None.

## References
- Related issue: #120

## Included Commits
Source-Branch: feat/stock-reservation-engine
Pull-Request: #142
- a82f901... feat: add reservation model
- b19e302... fix: prevent race condition
```

Inspect history:

```bash
git log --oneline origin/development
git log --oneline origin/main
git show <squash-commit-sha>
git log -1 --format=%B <squash-commit-sha>
```

Squash preserves the net code changes, not intermediate commit ancestry. The generated list preserves original full SHA references and messages (escaped for safe rendering); GitHub PRs preserve review context. Neither guarantees permanent availability of the original Git objects. If full intermediate snapshots and original authorship must be retained independently, arrange protected archival refs before deleting working branches.

## Promotion to main

Open a PR directly from the repository's long-lived development branch to main. Use **Create a merge commit**, never squash or rebase. This preserves the original feature squash commits, their messages, SHA identities and shared ancestry. Do not delete the development branch after promotion.

```bash
git fetch origin --prune
gh pr create --head development --base main --title "chore: promote development"
# After required checks and reviews:
gh pr merge --merge
```

Substitute develop or dev where appropriate. Promotion PRs are exempt from the working-branch naming regex and automatic title/history generation. Complete the PR description manually, summarizing the promoted changes and referencing relevant PRs. If conflicts exist, resolve them in reviewed working PRs to development before promotion; do not directly push to protected branches.

Main history contains both promotion merge commits and the original feature squash commits. Use git log --first-parent origin/main for promotion history and git log --graph --oneline origin/main for full history.

## Tag-based releases

A Git tag names a specific commit. A GitHub Release is a published record associated with a tag, optionally containing artifacts and release notes. The tag is the version identity, not a branch name or raw SHA.

Use the version format vMAJOR.MINOR.PATCH:

| Tag | Meaning |
| --- | --- |
| v1.0.0 | Stable release |
| v2.0.0 | Major: incompatible changes |
| v1.1.0 | Minor: backward-compatible functionality |
| v1.1.1 | Patch: backward-compatible bug fixes |
| v2.0.0-alpha.1 | Early prerelease |
| v2.0.0-beta.1 | Beta prerelease |
| v2.0.0-rc.1 | Release candidate |

The implemented tag pattern accepts these forms but not build metadata (+...). It is a restricted SemVer-style format, not a complete SemVer parser.

Only an authorized release identity creates version tags. Tags may point to current or earlier first-parent commits of protected main, never to a commit that exists only on a development or feature side of a merge. Prefer annotated tags (with a message and tagger metadata); the validator also supports lightweight tags.

Example for an authorized publisher:

```bash
git fetch origin --prune --tags
git switch main
git pull --ff-only origin main
git tag -a v1.2.0 origin/main -m "Release v1.2.0"
git push origin refs/tags/v1.2.0
```

The release pipeline should trigger on a version tag push or explicit dispatch with an existing version tag. It must:

1. Validate the existing tag using the shared release validator.
2. Resolve the tagged commit and prove it is on the first-parent history of main.
3. Build and test using the returned immutable commit SHA.
4. Produce artifacts and release notes from the tagged version.
5. Publish against the existing validated tag; mark prereleases accordingly.

Illustrative publishing commands, only after successful validation and checks:

```bash
gh release create v1.2.0 --verify-tag --generate-notes
gh release create v2.0.0-rc.1 --verify-tag --generate-notes --prerelease
```

Do not use these commands to bypass the controlled release pipeline. Never move or delete published version tags. A failed build can be retried for the same unchanged tag; a code fix requires a new commit on main and a new version tag. Select a new version according to the compatibility impact.

## Hotfixes and rollbacks

Prefer a fix/ branch from development, squash its PR into development, then promote development to main using a regular merge commit. If unrelated development changes cannot ship, coordinate a dedicated production hotfix with maintainers: branch from main, use a regular merge commit PR into main (never squash), and reconcile the fix into development through a reviewed working PR. This is an exception to the usual promotion source, not a bypass of protection.

To reverse an individual feature squash commit, create a revert/ branch from development:

```bash
git fetch origin --prune
git switch -c revert/stock-reservation origin/development
git revert <squash-commit-sha>
git push -u origin revert/stock-reservation
gh pr create --base development --title "revert: stock reservation"
```

Squash the revert PR into development, then promote it using a merge commit. Reverting an entire promotion merge requires explicit mainline selection (git revert -m 1) and maintainer review, since reverting a merge affects subsequent integration. Review migration safety and compatibility before reverting. Publish a new tag for a released correction; preserve prior tags and releases.

## Protected branches and tags

The target organization policy is:

| Rule | main | development / develop / dev |
| --- | --- | --- |
| Direct push | Denied | Denied |
| Force push | Denied | Denied |
| Deletion | Denied | Denied |
| Pull request | Required | Required |
| Squash merge | Forbidden | Required |
| Merge commit | Required | Forbidden |
| Rebase merge | Forbidden | Forbidden |
| Linear history | Disabled | Required |
| Required CI and PR validation | Required | Required |
| Resolve review conversations | Required | Required |
| Approvals | Repository/team policy | Repository/team policy |
| Routine administrator bypass | None | None |

Protect version tags matching v*: restrict creation to trusted publishers, prohibit updates/deletion, and avoid routine bypasses. Use separate protection rules where needed to prevent the creation identity from bypassing tag immutability. GitHub Actions validation alone does not prevent a privileged user from manually publishing a release; administrators must also configure tag and publishing permissions.

## Troubleshooting

| Problem | Resolution |
| --- | --- |
| Invalid branch name | Rename or recreate the working branch using the naming convention; update the PR as necessary. |
| PR title differs from expectation | Check the branch name and rerun the metadata workflow. |
| Missing required section | Add real content to the named heading; use None only if appropriate. |
| Invalid history markers | Restore exactly one start/end pair in the correct order. |
| PR changed concurrently | Wait for edits to settle and rerun metadata synchronization. |
| More than 250 commits | Split the PR into smaller coherent changes. |
| Required checks fail | Fix the issue, push to the working branch and rerun checks; never bypass protection. |
| Release tag missing or invalid | Ask the authorized publisher to create a compliant tag from main. |
| Tag not on main first-parent history | Do not move the tag; promote the intended code and arrange a new valid tag with the release maintainer. |
| Release workflow did not start | Verify caller installation, trigger, Actions policy and publishing identity; GITHUB_TOKEN pushes normally do not trigger another workflow. |
| Repeated promotion conflicts | Ask maintainers to review the branch topology; never reset protected branches. |

## Administration and automation

Maintainers: see [CONTRIBUTING.md](CONTRIBUTING.md) for deployment details. Shared components:

- [PR template](PULL_REQUEST_TEMPLATE.md)
- [PR metadata workflow](.github/workflows/reusable-pr-history.yml)
- [Release tag validation](.github/workflows/reusable-release-validation.yml)

Repository settings must enable squash and merge commits, disable rebase, and use PR title and body for squash commits. Branch-specific rulesets must restrict development/develop/dev to squash and main to merge commits. Protect long-lived branches from deletion; only delete eligible working branches after merge. Install pinned reusable workflow callers, maintain existing CI checks, and configure organization/repository rulesets where supported. Verify a separate read-only PR-head status check before making metadata enforcement required. The privileged metadata workflow must never check out or execute untrusted PR code.

The release validator requires release_tag and outputs commit_sha. A repository-specific release caller must supply the tag, use the validated SHA for builds, and publish only after successful tests. Tag creation, publishing credentials and tag protection require separate administrator configuration.

This handbook does not replace repository-specific build, test, deployment or security instructions. Follow the stricter applicable requirement; resolve conflicts with the repository maintainer.
