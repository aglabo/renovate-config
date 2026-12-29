<!-- textlint-disable ja-technical-writing/ja-no-mixed-period -->
<!-- markdownlint-disable-next-line first-line-heading
[English](README.md) | 日本語

<!-- textlint-enable -->

# Common Renovate configuration for aglabo/atsushifx

## About

GitHub Organization 全体で有効化したい Renovate の設定をまとめたものです。

## Usage

```json
{
  "extends": [
    "github>aglabo/renovate-config"
  ]
}
```

`github>aglabo/renovate-config` を指定すると、`default.json` を経由して `default.json5` の設定が適用されます。

タグ固定 (`github>aglabo/renovate-config#v0.1.0` など) には対応していません。
タグを指定しても、`default.json5` は main ブランチから読み込まれます。

## Files

| ファイル        | 役割                                                   |
| --------------- | ------------------------------------------------------ |
| `default.json`  | 共有プリセットの入口。`default.json5` を参照する       |
| `default.json5` | 設定本体。設定を変更する場合は、このファイルを編集する |
| `renovate.json` | このリポジトリ自身の設定。共有プリセットを参照する     |

`pnpm run renovate:validate` で、上記の 3 ファイルを検証できます。

## Configuration

### extends

- [config:recommended](https://docs.renovatebot.com/presets-config/#configrecommended) を有効化
- `:label(renovate)` ですべての PR に `renovate` ラベルを付与

### enabledManagers

- 更新の対象は `github-actions` と `npm`

### schedule

- Timezone: Asia/Tokyo
- PR の作成は、毎週月曜日の 1時から 3時まで
- PR の automerge は、毎週月曜日の 3時から 6時まで
- lock file の更新 (`lockFileMaintenance`) は、毎週月曜日の 3時より前
- PR の作成数は 1 時間に 5 件、同時に開くのは 10 件までに制限する
- 既存の PR の rebase や更新は、スケジュール外でも行う

### packageRules

- major, minor, patch, pin に応じて `update: <type>` ラベルを付与する
- major は automerge しない。リリース後 7日の経過を確認し、Dependency Dashboard で承認すると PR を作成する
- minor, patch, pin は automerge を有効化する
- patch はリリース後 3日、minor はリリース後 5日の経過を確認する
- GitHub Actions の digest pinning (コミット SHA での固定) は、参照元のファイルパスで切り替える
  - composite action (任意のディレクトリの `action.yml` / `action.yaml`) と `.github/actions/**`: 固定する
  - `.github/workflows/**`: 固定しない
- composite action で SHA 固定した action は、コメントをフルバージョンタグ (`# v1.2.3`) にそろえる

### security

- 脆弱性アラートとセキュリティ更新は、Dependabot 側で対応する
- Renovate の脆弱性アラート (`vulnerabilityAlerts`, `osvVulnerabilityAlerts`) は無効化している
- この設定を利用するリポジトリは、Dependabot alerts と Dependabot security updates を有効にする

### other

- dependencyDashboard の有効化
- base ブランチより遅れた PR は rebase する (`rebaseWhen: behind-base-branch`)
- バージョンを戻す必要がある場合は、rollback PR を作成する (`rollbackPrs`)

## ChangeLog

変更履歴は [ChangeLog.md](ChangeLog.md) を参照してください。
v0.0.1 から移行する場合は、[リリースノートの Migration](release-note.md#migration) を参照してください。

## License

[MIT License](LICENSE)
