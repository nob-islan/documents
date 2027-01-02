# VSCode拡張機能開発環境サンプル

## 設定

### `devcontainer.json`

```json
{
  "name": "VSCode Extension Develop",
  "build": {
    "dockerfile": "Dockerfile"
  },
  "features": {},
  "customizations": {
    "vscode": {
      "settings": {
        "editor.formatOnSave": true,
        "editor.codeActionsOnSave": {
          "source.fixAll.eslint": "explicit"
        },
        "eslint.validate": ["typescript", "javascript"],
        "[typescript]": {
          "editor.tabSize": 2,
          "editor.defaultFormatter": "esbenp.prettier-vscode"
        },
        "[javascript]": {
          "editor.tabSize": 2,
          "editor.defaultFormatter": "esbenp.prettier-vscode"
        }
      },
      "extensions": ["esbenp.prettier-vscode", "dbaeumer.vscode-eslint"]
    }
  }
}
```

### `Dockerfile`

```Dockerfile
FROM "mcr.microsoft.com/devcontainers/typescript-node:24-bookworm"

RUN apt update && apt -y install \
    xvfb \
    libnspr4 \
    libnss3 \
    libatk1.0-0 \
    libatk-bridge2.0-0 \
    libatspi2.0-0 \
    libcups2 \
    libx11-xcb1 \
    libxkbfile1 \
    libxss1 \
    libasound2 \
    libgbm1 \
    libgtk-3-0 \
    libxshmfence1 \
    libdrm2 \
    && rm -rf /var/lib/apt/lists/*
```
