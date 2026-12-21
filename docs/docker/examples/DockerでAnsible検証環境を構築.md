# DockerでAnsible検証環境を構築

`ansible-playbook`コマンド実行用コンテナおよびnodeを構築します:

## 設定

- `docker-compose.yaml`

```yaml
services:
  ansible:
    image: alpine/ansible:latest
    container_name: ansible
    hostname: ansible
    command: ["sleep", "infinity"]
    volumes:
      - ./volumes/etc/ansible:/etc/ansible
      - ./volumes/playbooks:/root/playbooks
      - ./volumes/.ssh/id_ed25519:/root/.ssh/id_ed25519
  openssh-server:
    image: lscr.io/linuxserver/openssh-server:latest
    container_name: openssh-server
    hostname: openssh-server
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Tokyo
      - USER_NAME=nob
      - PUBLIC_KEY_DIR=/root/.ssh
    volumes:
      - ./volumes/.ssh/id_ed25519.pub:/root/.ssh/id_ed25519.pub
```

- `/etc/ansible/hosts`

```ini
[master]
ansible

[node]
openssh-server
```

- `/etc/ansible/ansible.cfg`

```ini
[defaults]
remote_port = 2222
remote_user = nob
interpreter_python = python3.14
```

## 動作確認手順

- あらかじめ、SSH鍵の作成および`known_hosts`への追記を済ませておきます。

- `openssh-server`に`python3`をインストールします:

```shell
apk add python3
```

- `ansible`から`openssh-server`に向けてpingを打ちます:

```shell
ansible openssh-server -m ping --private-key ~/.ssh/id_ed25519
```
