# Ansible Configuration Management

Agentless configuration management and provisioning over SSH. Playbooks are declarative, idempotent, and version-controlled.

## Project Layout

```
ansible/
├── ansible.cfg
├── inventory/
│   ├── production/
│   │   ├── hosts.yml
│   │   └── group_vars/
│   │       ├── all.yml
│   │       └── web.yml
│   └── staging/
├── playbooks/
│   ├── site.yml
│   └── deploy.yml
├── roles/
│   └── webserver/
│       ├── tasks/main.yml
│       ├── handlers/main.yml
│       ├── templates/nginx.conf.j2
│       ├── defaults/main.yml
│       └── files/
└── requirements.yml        # Galaxy roles/collections
```

## ansible.cfg

```ini
[defaults]
inventory = inventory/production/hosts.yml
roles_path = roles
host_key_checking = True
retry_files_enabled = False
forks = 20
stdout_callback = yaml

[ssh_connection]
pipelining = True
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
```

## Inventory (YAML)

```yaml
# inventory/production/hosts.yml
all:
  children:
    web:
      hosts:
        web1.example.com:
        web2.example.com:
      vars:
        nginx_port: 443
    db:
      hosts:
        db1.example.com:
```

## Playbook

```yaml
# playbooks/site.yml
- name: Configure web servers
  hosts: web
  become: true
  vars:
    app_version: "1.2.3"
  roles:
    - common
    - webserver
  pre_tasks:
    - name: Update apt cache
      ansible.builtin.apt:
        update_cache: true
        cache_valid_time: 3600
```

## Role Tasks (idempotent, with handler notify)

```yaml
# roles/webserver/tasks/main.yml
- name: Install nginx
  ansible.builtin.apt:
    name: nginx
    state: present

- name: Deploy nginx config
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    group: root
    mode: "0644"
    validate: nginx -t -c %s
  notify: Reload nginx

- name: Ensure nginx is running and enabled
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

```yaml
# roles/webserver/handlers/main.yml
- name: Reload nginx
  ansible.builtin.service:
    name: nginx
    state: reloaded
```

## Secrets with Ansible Vault

```bash
ansible-vault create  group_vars/all/vault.yml      # create encrypted file
ansible-vault edit    group_vars/all/vault.yml
ansible-playbook site.yml --ask-vault-pass          # or --vault-password-file
```

Reference encrypted vars normally; reveal only at runtime:

```yaml
db_password: "{{ vault_db_password }}"   # vault_db_password lives in vault.yml
```

## Common Commands

```bash
ansible-galaxy install -r requirements.yml          # pull roles/collections
ansible-inventory -i inventory/production --graph    # visualize inventory
ansible-playbook playbooks/site.yml --check --diff   # dry run, show changes
ansible-playbook playbooks/site.yml --limit web1     # target one host
ansible-playbook playbooks/site.yml --tags deploy    # run tagged tasks only
ansible all -m ping                                  # connectivity check
ansible-lint playbooks/                              # lint in CI
```

## Best Practices

- Write idempotent tasks — use modules, not `command`/`shell`, unless unavoidable (then guard with `creates`/`changed_when`).
- Always FQCN module names (`ansible.builtin.apt`) for clarity and collection safety.
- Validate config files (`validate:`) before reloading services.
- Keep secrets in Ansible Vault or an external store — never plaintext in group_vars.
- Run `--check --diff` in CI and `ansible-lint` as a gate before applying.
- Pin role/collection versions in `requirements.yml`.
- Use `serial:` for rolling, zero-downtime deploys across a fleet.
