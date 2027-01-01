# DockerでBeszelを構築

サーバリソース監視ツール[Beszel](https://www.beszel.dev/)を構築します。

## 手順

cf. https://www.beszel.dev/guide/getting-started

- `beszel`のコンテナを構築します:

```yaml
services:
  beszel:
    image: henrygd/beszel:latest
    container_name: beszel
    restart: unless-stopped
    environment:
      APP_URL: http://localhost:8090
    ports:
      - 8090:8090
    volumes:
      - ./volumes/beszel_data:/beszel_data
      - ./volumes/beszel_socket:/beszel_socket
```

- `beszel`コンテナ起動後、http://localhost:8090 にアクセスして「システムを追加」から`beszel-agent`のdocker composeを取得します:
  - 「ホスト / IP」は`beszel-agent`からみたホストを入力します。
