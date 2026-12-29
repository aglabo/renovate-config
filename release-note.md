---
title: "renovate-config v0.1.0 Release Note"
description: "Release Note: v0.1.0"
version: "0.1.0"
date: "2026-12-30"
previous: "v0.0.1"
summary:
  - Add default.json as the entry point of the shared preset
  - Move vulnerability handling to Dependabot
  - Switch GitHub Actions digest pinning by file path
breaking: true
---

<!-- textlint-disable
  ja-technical-writing/sentence-length,
  ja-technical-writing/max-comma,
  -->

## renovate-config v0.1.0 - 2026-12-30

v0.1.0 changes the files and the update rules of this shared Renovate preset.
If you use this preset, you need to update your repository. See [Migration](#migration).

## Highlights

### Security updates

Dependabot now does security updates. Renovate vulnerability alerts are off.
If you do not turn on Dependabot, you will not get security update PRs.

### SHA pinning for GitHub Actions

The file that uses an action now decides if the action is pinned to a SHA.

| File that uses the action                                             | v0.0.1                     | v0.1.0     |
| --------------------------------------------------------------------- | -------------------------- | ---------- |
| Composite action (`action.yml` / `action.yaml`, `.github/actions/**`) | Pinned, except `actions/*` | All pinned |
| Workflow (`.github/workflows/**`)                                     | Pinned, except `actions/*` | Not pinned |

In composite actions, a pinned SHA has a full version tag comment, such as `# v1.2.3`.

### Preset files

We added `default.json` as the entry point.
We renamed the main settings file from `renovate.json5` to `default.json5`.

## Migration

Do these steps in each repository that uses this preset.

1. Turn on Dependabot alerts and Dependabot security updates.
2. To keep pinning workflow actions to a SHA, add this rule to your repository settings.
   Do not use a top-level `pinDigests: true`. The rule in the preset overrides it.

   ```json
   {
     "extends": ["github>aglabo/renovate-config"],
     "packageRules": [
       {
         "matchManagers": ["github-actions"],
         "matchFileNames": [".github/workflows/**"],
         "pinDigests": true
       }
     ]
   }
   ```

   SHAs that are already pinned do not change back to tags by themselves.

3. If your `extends` names `renovate.json5`, change it to `github>aglabo/renovate-config`.

If you already use `github>aglabo/renovate-config`, you do not need to change `extends`.

## Known Limitations

You cannot pin this preset to a tag, such as `#v0.1.0`.
Even with a tag, Renovate reads the main settings from the main branch.
