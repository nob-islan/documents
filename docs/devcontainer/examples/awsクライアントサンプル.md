# awsクライアントサンプル

`aws`コマンドを叩ける環境のサンプルです:

```json
{
  "name": "aws client",
  "image": "mcr.microsoft.com/devcontainers/base:ubuntu",
  "features": {
    "ghcr.io/devcontainers/features/aws-cli:1": {}
  },
  "customizations": {
    "vscode": {
      "settings": {
        "editor.formatOnSave": true
      },
      "extensions": ["amazonwebservices.aws-toolkit-vscode"]
    }
  }
}
```
