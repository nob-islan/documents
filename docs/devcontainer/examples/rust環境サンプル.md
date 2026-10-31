# Rust環境サンプル

Rustでの開発環境のサンプルです:

```json
{
  "name": "Rust",
  "image": "mcr.microsoft.com/devcontainers/rust:2-1",
  "features": {
    // "ghcr.io/devcontainers/features/docker-in-docker:4": {
    //   "moby": false
    // }
  },
  "customizations": {
    "vscode": {
      "settings": {
        "editor.formatOnSave": true,
        "editor.inlayHints.enabled": "off"
      },
      "extensions": [
        "rust-lang.rust-analyzer",
        "vadimcn.vscode-lldb",
        "tamasfe.even-better-toml"
      ]
    }
  }
}
```
