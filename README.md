# ga-create-cronjob

A GitHub Actions workflow that schedules a one-time release by dynamically generating and committing a cron-triggered workflow.

## How it works

```
You (manual trigger)
  └─▶ GA #1: schedule-release.yml
        ├─ converts release date/time → cron expression
        ├─ generates scheduled-release.yml (GA #2) with inputs baked in
        └─ commits & pushes GA #2 to the repo

At scheduled time
  └─▶ GA #2: scheduled-release.yml (auto-generated)
        ├─ triggers evcloud-infrastructure release workflow (with version)
        ├─ triggers evcloud2 release workflow (with version)
        └─ deletes itself from the repo
```

## Usage

Go to **Actions → Schedule Release → Run workflow** and fill in the 3 inputs:

| Input | Description | Example |
|---|---|---|
| `evcloud-infrastructure release` | Version/tag to release | `v1.2.3` |
| `evcloud2 release` | Version/tag to release | `v4.5.6` |
| `Release date/time in UTC` | When to run (`YYYY-MM-DD HH:MM`) | `2024-12-25 14:30` |

GA #1 will commit a `scheduled-release.yml` workflow into `.github/workflows/`. At the scheduled UTC time, GA #2 fires, triggers both release workflows, and removes itself.

## Prerequisites

### Repository secret

Add a secret named `RELEASE_TOKEN` in **Settings → Secrets and variables → Actions**:

| Secret | Value |
|---|---|
| `RELEASE_TOKEN` | A GitHub PAT with the `workflow` scope |

The PAT must have access to both `evcloud-infrastructure` and `evcloud2` repositories.

### Release workflow contract

GA #2 calls `workflow_dispatch` on both target repos, expecting:

- **Workflow file:** `release.yml` (at `.github/workflows/release.yml`)
- **Input parameter:** `version` (string)

If your release workflows use a different filename or input name, update the generated workflow in `schedule-release.yml` accordingly.

## Repository permissions

GA #1 requires **Contents: write** to commit the generated workflow. This is set via `permissions: contents: write` in `schedule-release.yml` — no extra repository setting needed beyond the default `GITHUB_TOKEN` permissions.
