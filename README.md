# Mate - .github

Preset files for new project, especially the `.github` folder.

## Includes

### Renovate Config

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>mate-studio-dev/.github"]
}
```

### PR labels

`labels.json` is the label set for all active repos.
Create or update the labels in a repo with `bin/sync-labels <repo>`.
The script never deletes a label.

The `pr-labels.yml` workflow does two things:

- It sets `feature` or `bug 🐛` from the `feat:` or `fix:` prefix in the PR title. It skips PRs from bots.
- It removes `waiting for QA ⌛` when a PR is approved or merged.

Add this file to a repo as `.github/workflows/pr-labels.yml`:

```yaml
name: PR labels

on:
  pull_request:
    types: [opened, edited, closed]
  pull_request_review:
    types: [submitted]

permissions:
  pull-requests: write

jobs:
  labels:
    uses: mate-studio-dev/.github/.github/workflows/pr-labels.yml@main
```
