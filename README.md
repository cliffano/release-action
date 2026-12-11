<!-- BEGIN:AVATAR -->
![Avatar](avatar.jpg)
<!-- END:AVATAR -->

<!-- BEGIN:BADGES -->
[![Build Status](https://github.com/cliffano/release-action/workflows/CI/badge.svg)](https://github.com/cliffano/release-action/actions?query=workflow%3ACI)
[![Security Status](https://snyk.io/test/github/cliffano/release-action/badge.svg)](https://snyk.io/test/github/cliffano/release-action)
<!-- END:BADGES -->

Release GitHub Action
---------------------

GitHub Action for creating a repository release using [RTK](https://github.com/cliffano/rtk).

Usage
-----

### Push release to the current branch

Cut off a minor release and push it to the branch the workflow runs on:

```yaml
on: [workflow_dispatch]

jobs:
  release:
    runs-on: ubuntu-24.04
    steps:
      - uses: cliffano/release-action@main
        with:
          release_type: 'minor'
          github_token: ${{ secrets.RELEASE_GITHUB_TOKEN }}
```

The action checks out the current branch, runs `rtk release`, and pushes the release commits and tag back to the current branch. RTK sets the release version on the resources configured in `.rtk.json` and commits it, tags that commit, then sets the next pre-release version and commits it.

The release_type value can be one of `major`, `minor`, or `patch`. The github_token must be allowed to push to the current branch. If the branch is protected by a ruleset or branch protection rule that requires pull requests, the push is rejected; use a release branch and a pull request instead.

When running tests, set push_changes to `false` so the action does not push commits or tags to the remote repository.

### Push release to a release branch

Cut off a minor release on a new branch, and push it to that branch instead of the current branch:

```yaml
on: [workflow_dispatch]

jobs:
  release:
    runs-on: ubuntu-24.04
    steps:
      - uses: cliffano/release-action@main
        with:
          release_type: 'minor'
          github_token: ${{ secrets.RELEASE_GITHUB_TOKEN }}
          release_branch: 'release/${{ github.run_id }}'
```

When release_branch is set, the action creates that branch from the current branch before cutting off the release, and pushes the release commits and tag to it instead of the current branch. The current branch is left unchanged.

Use a branch name that is unique for each release, such as one containing `github.run_id`. If a branch with the same name already exists on the remote repository with different commits, the push is rejected.

The release tag is pushed together with the release branch, so anything triggered by new tags (for example a publish workflow, or a registry that watches tags) runs before the release branch is merged.

### Create pull request from a release branch

Cut off a minor release on a new branch, and create a pull request from that branch into the current branch:

```yaml
on: [workflow_dispatch]

jobs:
  release:
    runs-on: ubuntu-24.04
    steps:
      - uses: cliffano/release-action@main
        with:
          release_type: 'minor'
          github_token: ${{ secrets.RELEASE_GITHUB_TOKEN }}
          release_branch: 'release/${{ github.run_id }}'
          create_pull_request: 'true'
```

When create_pull_request is `true`, the action creates a pull request from release_branch into the current branch, titled with the release tag (e.g. `Release v1.2.0`). This requires release_branch to be set and push_changes to be `true`, otherwise the action fails before making any change.

Use a token other than the default `GITHUB_TOKEN`, otherwise the pull request does not trigger CI workflows and required status checks never report. Merge the pull request with a merge commit, not squash or rebase, so the release tag stays on a commit in the current branch's history.

More examples are in [`examples/`](examples/).

Configuration
-------------

### Input Parameters

| Name | Type | Required | Default | Example |
|------|------|----------|---------|---------|
| `release_type` | string | No | `minor` | `major` |
| `github_token` | string | Yes | | `${{ secrets.RELEASE_GITHUB_TOKEN }}` |
| `git_user_name` | string | No | `pakkunbot` | `releasebot` |
| `git_user_email` | string | No | `pakkunbot@users.noreply.github.com` | `releasebot@users.noreply.github.com` |
| `push_changes` | string | No | `true` | `false` |
| `release_branch` | string | No | `''` (release on the current branch) | `release/${{ github.run_id }}` |
| `create_pull_request` | string | No | `false` | `true` |

## Colophon

<!-- BEGIN:DEVELOPERS_GUIDE -->
[Developer's Guide](https://cliffano.github.io/developers-guide-github-action.html)
<!-- END:DEVELOPERS_GUIDE -->

<!-- BEGIN:BUILD_REPORTS -->
Build reports:

* [Lint report](https://cliffano.github.io/release-action/lint/yamllint.txt)
* [Test report](https://cliffano.github.io/release-action/test/act.txt)
* [API documentation](https://cliffano.github.io/release-action/doc/action-docs/index.html)

<!-- END:BUILD_REPORTS -->
