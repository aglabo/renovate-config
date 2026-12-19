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

## Configuration

### extends

- [config:recommended](https://docs.renovatebot.com/presets-config/#configrecommended) のみ有効化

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
- GitHub Actions は、`actions/` 配下ではないものは、SHA256 のハッシュ値を指定する

### security

- 脆弱性アラートとセキュリティ更新は、Dependabot 側で対応する
- Renovate の脆弱性アラート (`vulnerabilityAlerts`, `osvVulnerabilityAlerts`) は無効化している
- この設定を利用するリポジトリは、Dependabot alerts と Dependabot security updates を有効にする

### other

- dependencyDashboard の有効化
