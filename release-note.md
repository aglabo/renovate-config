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

v0.1.0 changes the structure and the update policy of the shared Renovate preset.
You need to take action in repositories that use this preset. See [Migration](#migration).

## Highlights

### Preset structure

We added `default.json` as the entry point, and renamed the main settings file from `renovate.json5` to `default.json5`.

### Security updates

Renovate vulnerability alerts are now disabled. Dependabot handles security updates.

### GitHub Actions digest pinning

The preset now decides whether to pin an action based on the path of the file that uses it.

- Actions used in composite actions are pinned to a SHA.
- Actions used in workflows are not pinned.

## Migration

Do the following in each repository that uses this preset.

1. Enable Dependabot alerts and Dependabot security updates.
2. If you want to keep pinning workflow actions to a SHA, add the package rule below to your repository settings.
   A top-level `pinDigests: true` does not work, because the package rule in the preset overrides it.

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

   SHAs that are already pinned do not go back to tags automatically.

You do not need to change `extends`. Keep using `github>aglabo/renovate-config`.

## Known Limitations

Pinning the preset to a tag (`#v0.1.0`) is not supported.
Even if you specify a tag, the main settings are read from the main branch.
