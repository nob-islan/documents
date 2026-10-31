# Claude Code環境サンプル

[Claude Code](https://code.claude.com/docs/en/devcontainer)を開発コンテナにインストールするサンプルです:

```json
{
  "name": "Claude Code",
  "image": "mcr.microsoft.com/devcontainers/base:ubuntu",
  "features": {
    "ghcr.io/anthropics/devcontainer-features/claude-code:1.0": {},
    "ghcr.io/devcontainers/features/node:2": {}
  },
  "customizations": {
    "vscode": {
      "extensions": ["anthropic.claude-code"]
    }
  }
}
```
