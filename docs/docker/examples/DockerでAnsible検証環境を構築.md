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
interpreter_python = python3.14
```
