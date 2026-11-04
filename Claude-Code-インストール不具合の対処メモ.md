## 症状

- `claude` 実行時に `zsh: permission denied: claude`
- `npm install -g` 時に `ENOTEMPTY: directory not empty, rename ...`

## 原因

nodenv 配下（`~/.nodenv/versions/23.11.1/`）の `@anthropic-ai/claude-code` インストールが中途半端に壊れていた。古いディレクトリが残ったまま npm がリネームできずに失敗し、その壊れた状態が `permission denied` も引き起こしていた。

## やったこと

### 1. 壊れた残骸を削除（sudo 不要）

```bash
rm -rf ~/.nodenv/versions/23.11.1/lib/node_modules/@anthropic-ai/claude-code
rm -rf ~/.nodenv/versions/23.11.1/lib/node_modules/@anthropic-ai/.claude-code-*
npm cache clean --force
```

### 2. 入れ直し（npm 版 or ネイティブ版）

```bash
# 今後のアップデートでも毎回許可されるように設定してから入れ直す
npm config set allow-scripts=@anthropic-ai/claude-code --location=user

# npm 版
npm install -g @anthropic-ai/claude-code && nodenv rehash

# または ネイティブ版（おすすめ）
curl -fsSL https://claude.ai/install.sh | bash
```

### 3. 確認

ターミナルを開き直してから:

```bash
which claude
claude doctor
```

## 覚えておくと良いこと

- npm 権限エラーは **sudo で回避せず所有権を直す**（`sudo chown -R $(whoami) ~/.npm`）。
- nodenv 経由の global インストールは **Node バージョンに紐づく**ので、バージョンを切り替えると `claude` が消えて再発する。恒久的に避けたいならネイティブインストーラー版が安定。
- npm でグローバル更新したら **`nodenv rehash`** を忘れない。
- 将来また `which claude` が古い nodenv の shim を指すようなら、npm 版とネイティブ版のどちらか片方に統一する。