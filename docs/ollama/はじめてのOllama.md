# はじめてのOllama

ローカルLLM実行ツール[Ollama](https://docs.ollama.com/)を使います。

## 手順

https://docs.ollama.com/quickstart

- Ollamaをインストールします:

```shell
curl -fsSL https://ollama.com/install.sh | sh
```

- Ollamaを開始します:

```shell
# 外部からのアクセスを許可する際はOLLAMA_HOSTなどの環境変数を設定してください。
ollama serve > ollama.log 2>&1 &
```

- モデルをpullします:

```shell
ollama pull llama3
```

- 対話モードを開始します:

```shell
ollama run llama3
```

## Clineを使う

VSCodeで[Cline](https://github.com/cline/cline)を使った際のメモです。

### モデルについて

- [qwen3:8b](https://ollama.com/library/qwen3:8b): 速くはありませんが、ワークスペースの探索やファイルの編集などを安定して行なってくれます。
- [qwen2.5-coder:7b](https://ollama.com/library/qwen2.5-coder:7b): レスポンスは早めですがコマンド実行やファイル編集などに弱いようで、コードの内容確認などに用途が限られそうです。

## Claude Codeを使う

cf. https://docs.ollama.com/integrations/claude-code

### モデルについて

- [qwen3.5:9b](https://ollama.com/library/qwen3.5:9b): ワークスペースの探索やコード生成の実績あり。初回以外は気になるほど遅くはありませんでした。
