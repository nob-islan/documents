# はじめてのplaybook

cf.

- https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html
- https://docs.ansible.com/projects/ansible/latest/collections/index.html

## 例

```yaml
---
- name: Setup nginx
  hosts: node
  remote_user: root
  tasks:
    - name: Install curl
      ansible.builtin.apt:
        name: curl
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
    - name: Start nginx
      ansible.builtin.command: service nginx start
```

```shell
ansible-playbook -i /etc/ansible/hosts --private-key ~/.ssh/id_ed25519 ~/playbooks/playbook.yaml
```
