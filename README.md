<!-- markdownlint-disable first-line-heading -->

English | [日本語](README.ja.md)

# Common Renovate configuration for aglabo/atsushifx

## About

A shared Renovate preset with the settings we want to enable across the whole GitHub organization.

## Usage

```json
{
  "extends": [
    "github>aglabo/renovate-config"
  ]
}
```

When you specify `github>aglabo/renovate-config`, the settings in `default.json5` are applied through `default.json`.

Pinning the preset to a tag (such as `github>aglabo/renovate-config#v0.1.0`) is not supported.
Even if you specify a tag, `default.json5` is read from the main branch.

## Files

| File            | Role                                                               |
| --------------- | ------------------------------------------------------------------ |
| `default.json`  | Entry point of the shared preset. Extends `default.json5`          |
| `default.json5` | Main settings. Edit this file to change the configuration          |
| `renovate.json` | Configuration of this repository itself. Extends the shared preset |

Run `pnpm run renovate:validate` to validate the three files above.

## Configuration

### extends

- Enables [config:recommended](https://docs.renovatebot.com/presets-config/#configrecommended)
- Adds the `renovate` label to all PRs with `:label(renovate)`

### enabledManagers

- Updates `github-actions` and `npm`

### schedule

- Timezone: Asia/Tokyo
- PRs are created every Monday from 1am to 3am
- PRs are automerged every Monday from 3am to 6am
- Lock files are refreshed (`lockFileMaintenance`) every Monday before 3am
- PR creation is limited to 5 per hour and 10 open at the same time
- Existing PRs are rebased and updated even outside the schedule

### packageRules

- Adds an `update: <type>` label for major, minor, patch, and pin updates
- Major updates are not automerged. They wait 7 days after release.
  The PR is created once you approve it on the Dependency Dashboard
- Automerge is enabled for minor, patch, and pin updates
- Patch updates wait 3 days after release, and minor updates wait 5 days
- GitHub Actions digest pinning (pinning to a commit SHA) depends on the path of the file that uses the action
  - Composite actions (`action.yml` / `action.yaml` in any directory) and `.github/actions/**`: pinned
  - `.github/workflows/**`: not pinned
- Actions pinned to a SHA in composite actions get a full version tag comment (`# v1.2.3`)

### security

- Dependabot handles vulnerability alerts and security updates
- Renovate vulnerability alerts (`vulnerabilityAlerts`, `osvVulnerabilityAlerts`) are disabled
- Repositories using this preset must enable Dependabot alerts and Dependabot security updates

### other

- Enables the Dependency Dashboard
- Rebases PRs that fall behind the base branch (`rebaseWhen: behind-base-branch`)
- Creates rollback PRs when a version has to be reverted (`rollbackPrs`)

## ChangeLog

See [ChangeLog.md](ChangeLog.md) for the change history.
If you are upgrading from v0.0.1, see [Migration in the release note](release-note.md#migration).

## License

[MIT License](LICENSE)
