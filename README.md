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

New repos get their labels from the default list in the organization settings, under Repository > General.
GitHub has no API for that list, so update it by hand when `labels.json` changes.

Label names have no emojis. The color says what the label asks for:

| Color | Meaning | Labels |
|---|---|---|
| Blue `0969DA` | Product change | `feature` |
| Light blue `BFD4F2` | Upkeep | `housekeeping`, `dependencies` |
| Red `B60205` | Broken or unsafe | `bug`, `security` |
| Yellow `FBCA04` | The reviewer acts next | `waiting for QA` |
| Orange `D93F0B` | The author acts next | `waiting for rework` |
| Green `0E8A16` | Approved | `+1`, `Nearly +1`, `self approved` |
| Purple `8250DF` | Deployed to staging | `staging` |
| Gray `8C959F` | Not ready | `WIP`, `on hold` |

A label that only one repo needs takes the color of its group.

The `pr-labels.yml` workflow does two things:

- It sets `feature` or `bug` from the `feat:` or `fix:` prefix in the PR title. It skips PRs from bots.
- It removes `waiting for QA` when a PR is approved or merged.
  On merge it also removes `waiting for rework`, `WIP` and `on hold`. The approval labels and `staging` stay.

Add this file to a repo as `.github/workflows/pr-labels.yml`.
It uses `pull_request_target`, because `pull_request` does not run on a PR with merge conflicts.
That is safe here, because the workflow never checks out code from the PR:

```yaml
name: PR labels

on:
  pull_request_target:
    types: [opened, edited, closed]
  pull_request_review:
    types: [submitted]

permissions:
  pull-requests: write

jobs:
  labels:
    uses: mate-studio-dev/.github/.github/workflows/pr-labels.yml@main
```
