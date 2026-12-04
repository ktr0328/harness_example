# DevVM ドメインハーネスのサンプル

チーム共通のルールとして [RULES.md](RULES.md) を、複数リポジトリにまたがる変更の確認用に [domain-change-review](skills/domain-change-review/SKILL.md) を用意しています。

GitHubで内容を確認したコミットの完全なIDを控え、ホストに `work.json` を作ります。`commit` はそのIDに置き換えてください。

```json
{
  "codexSkill": true,
  "domainHarnesses": [
    {
      "repository": "https://github.com/ktr0328/harness_example.git",
      "commit": "0123456789012345678901234567890123456789",
      "providers": ["codex"],
      "skills": ["domain-change-review"]
    }
  ]
}
```

新規ドメインなら `devvm up work --config work.json`、既存のドメインなら `devvm edit work --config work.json` で設定します。続けてホストで同期します。

```sh
devvm harness work sync
```

同期後はAI CLIで新しいセッションを開きます。Claude Codeを使う場合は `claudeSkill` を有効にし、`providers` に `claude` を指定します。この公開リポジトリはHTTPSで取得できます。

[Apache-2.0](LICENSE)
