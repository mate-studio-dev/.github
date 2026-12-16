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

Label names have no emojis. The color says what the label asks for:

| Color | Meaning | Labels |
|---|---|---|
| Blue `0969DA` | Product change | `feature`, `tracking` |
| Light blue `BFD4F2` | Upkeep | `documentation`, `housekeeping`, `DX`, `claude agent ops`, `dependencies`, `github_actions` |
| Red `B60205` | Broken or unsafe | `bug`, `security` |
| Yellow `FBCA04` | The reviewer acts next | `waiting for QA` |
| Orange `D93F0B` | The author acts next | `waiting for rework`, `awaiting for author to respond` |
| Green `0E8A16` | Approved | `+1`, `Nearly +1` |
| Light green `C2E0C6` | Merged without a second person | `self approved` |
| Purple `8250DF` | Deployed to staging | `staging` |
| Gray `8C959F` | Not ready | `WIP`, `on hold` |

A label that only one repo needs takes the color of its group.

The `pr-labels.yml` workflow does two things:

- It sets `feature` or `bug` from the `feat:` or `fix:` prefix in the PR title. It skips PRs from bots.
- It removes `waiting for QA` when a PR is approved or merged.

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
