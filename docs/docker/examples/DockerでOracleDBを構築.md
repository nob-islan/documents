# DockerでOracleDBを構築

cf. https://hub.docker.com/r/gvenzl/oracle-free

公式ではありませんが信頼性の高いOracleデータベースのイメージです。

```yaml
services:
  db:
    container_name: oracle
    image: gvenzl/oracle-free:latest
    ports:
      - 1521:1521
    environment:
      - ORACLE_PASSWORD=password
    volumes:
      - ./volumes/oradata:/opt/oracle/oradata
```

また、`Ctrl + L`での画面クリアなどのショートカットを使いたい場合は`rlwrap`のインストールが必要です:

```Dockerfile
FROM gvenzl/oracle-free:latest

USER root

RUN microdnf install -y oracle-epel-release-el8 \
    && microdnf install -y rlwrap \
    && microdnf clean all

USER oracle

RUN echo "alias sqlplus='rlwrap sqlplus'" >> ~/.bashrc
```
