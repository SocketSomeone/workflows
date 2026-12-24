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

## Releasing a change

Repositories use the `v1` tag, so a change on `master` reaches them only after the tag is moved:

```sh
git tag -f v1 && git push -f origin v1
```
