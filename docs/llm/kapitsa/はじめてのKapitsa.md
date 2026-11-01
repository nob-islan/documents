# はじめてのKapitsa

Apple Siliconに特化したLocal LLM [Kapitsa](https://github.com/nace-ai/kapitsa)の構築手順です。

## 構築

- `kapitsa`をインストールします:

```shell
curl -fsSL https://raw.githubusercontent.com/nace-ai/kapitsa/main/install.sh | bash
```

- モデルをインストールします:

```shell
kapitsa pull 9b
```

## 起動

```shell
kapitsa serve --model 9b --host 0.0.0.0 --api-key local-secret
```

## 使用例

### Ollama

- 下記で各種設定を入れます:
  - API Provider: OpenAI Compatible
  - Base URL: http://{kapitsaサーバのIP}:8000/v1
  - OpenAI Compatible API Key: local-setcet
  - Model ID: qwen3.5-9b（出てこない場合は手動で9bと入力）

### Claude Code

- 環境変数をセットします:

```shell
export ANTHROPIC_BASE_URL=http://{kapitsaサーバのIP}:8000
export ANTHROPIC_API_KEY=local-secret
```

- Claude Codeを起動します:

```shell
claude --model 9b
```
