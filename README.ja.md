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

### schedule

- Timezone: Asia/Tokyo
- 毎週月曜日の 1時から 3時までに PR が作成される
- 毎週月曜日の 3時から 6時までに PR がマージされる
- PR の作成数は 1 時間に 5 件、同時に開くのは 10 件までに制限する
- 既存の PR の rebase や更新は、スケジュール外でも行う

### packageRules

- major, minor, patch, pin に応じてラベルを付与する
- minor, patch, pin の場合は automerge を有効化する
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
