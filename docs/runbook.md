# Runbook (черновик)

## Подготовка

1. Создать пять Ubuntu-VM в VirtualBox: `ctl`, `core`, `web01`, `ssh01`, `atk01`.
2. Настроить host-only сети:
   - management — `192.168.56.0/24`;
   - service/attack — `192.168.57.0/24`.
3. Настроить SSH-ключи для пользователя `ansible`.
4. Проверить доступность узлов:

```bash
ansible all -m ping
```

## Секреты

```bash
cp group_vars/vault.yml.example group_vars/vault.yml
ansible-vault encrypt group_vars/vault.yml
```

Замените заглушки в `vault.yml` реальными значениями:

- `vault_lapi_registration_token` — токен авторегистрации агентов (не короче 32 символов);
- `vault_bouncer_api_key` — ключ bouncer'а из `cscli bouncers add`;
- `vault_gui_admin_password_hash` — Argon2id-хэш пароля администратора GUI.

## Проверка и запуск

```bash
ansible-playbook playbooks/site.yml --syntax-check
ansible-playbook playbooks/site.yml --ask-vault-pass --check --diff
ansible-playbook playbooks/site.yml --ask-vault-pass
```

## Проверка после развёртывания

```bash
ansible-playbook playbooks/verify.yml --ask-vault-pass
```
