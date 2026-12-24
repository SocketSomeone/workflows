# workflows

Reusable GitHub Actions workflows shared by the `SocketSomeone` and `necordjs` repositories.

## Issue triage

Adds `needs triage` to new issues and reacts to the `in progress`, `needs repro` and `wontfix` labels.

```yaml
name: Issue Triage
on:
  issues:
    types: [labeled, opened, reopened]

permissions:
  issues: write

jobs:
  triage:
    uses: SocketSomeone/workflows/.github/workflows/issue-triage.yml@v1
```

The repository needs the labels `needs triage`, `in progress`, `needs repro` and `wontfix`.

## PR triage

Labels pull requests using the repository's `.github/labeler.yml` and checks that the title follows Conventional Commits. Pull requests from forks are not labelled, because GitHub gives them a read-only token.

```yaml
name: PR Triage
on:
  pull_request:
    types: [opened, edited, reopened, synchronize]

permissions:
  contents: read
  pull-requests: write

jobs:
  triage:
    uses: SocketSomeone/workflows/.github/workflows/pr-triage.yml@v1
```

## Security scans

Runs CodeQL, Dependency Review, TruffleHog and Trivy. The third-party scanners are pinned to a commit, and Dependabot updates them here.

```yaml
name: Security Scans
on:
  push:
    branches: [master]
  pull_request:
    branches: [master]
  schedule:
    - cron: '39 15 * * 3'

permissions:
  actions: read
  contents: read
  packages: read
  pull-requests: write
  security-events: write

jobs:
  security:
    uses: SocketSomeone/workflows/.github/workflows/security.yml@v1
```

Set `codeql-languages` to a JSON array to change the scanned languages. The default is `'["actions", "javascript-typescript"]'`.

When Dependabot updates TruffleHog, change its `version` input to the same version.

## Dependabot auto-merge

Approves Dependabot PRs and merges patch and minor updates. Add it as a job to the CI workflow, after the build:

```yaml
jobs:
  build:
    # ...

  dependabot-auto-merge:
    needs: build
    permissions:
      contents: write
      pull-requests: write
    uses: SocketSomeone/workflows/.github/workflows/dependabot-auto-merge.yml@v1
```

Set `merge-major: true` to merge major updates too. The repository must allow auto-merge and let GitHub Actions approve pull requests.

## Releasing a change

Repositories use the `v1` tag, so a change on `master` reaches them only after the tag is moved:

```sh
git tag -f v1 && git push -f origin v1
```
