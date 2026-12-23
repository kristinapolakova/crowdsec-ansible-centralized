# CrowdSec + Ansible: централизованное принятие решений

Учебный проект по автоматизированной настройке CrowdSec в распределённом режиме: обнаружение выполняется на каждом узле, решения о блокировке принимаются централизованно на общем Local API, а исполнение происходит локальными firewall bouncer'ами.

**Статус:** начальный каркас репозитория. Роли и плейбуки будут наполняться по мере работы над дипломом.

## Стек

- Ubuntu Server 22.04/24.04 LTS
- ufw, nftables
- Ansible Core 2.16+
- CrowdSec Security Engine, LAPI, `crowdsec-firewall-bouncer-nftables`
- VirtualBox (лабораторный стенд)
- FastAPI + Vue 3 + Nginx (GUI, следующий этап)
- Prometheus + Grafana (мониторинг, следующий этап)

## Архитектура стенда

| VM | Роль | Management `192.168.56.0/24` | Service `192.168.57.0/24` |
|---|---|---|---|
| `ctl` | Ansible, Git, Vault | `.5` | — |
| `core` | CrowdSec LAPI, Profiles, GUI, мониторинг | `.10` | — |
| `web01` | Nginx, Log Processor, firewall bouncer | `.11` | `.11` |
| `ssh01` | OpenSSH, Log Processor, firewall bouncer | `.12` | `.12` |
| `atk01` | Атакующая машина для испытаний | — | `.20` |

Поток: `лог → парсер → сценарий → алерт → LAPI (профиль) → решение → bouncer → nftables DROP`.

## Структура репозитория

```text
.
├── LICENSE
├── README.md
├── ansible.cfg
├── requirements.yml
├── .gitignore
├── inventory/
│   └── hosts.yml
├── group_vars/
│   ├── all.yml
│   ├── crowdsec_lapi.yml
│   ├── crowdsec_agents.yml
│   └── vault.yml.example
├── playbooks/
│   └── site.yml
├── roles/
│   ├── common/
│   ├── ufw/
│   ├── crowdsec_lapi/
│   ├── crowdsec_agent/
│   ├── crowdsec_bouncer/
│   ├── gui/
│   └── monitoring/
└── docs/
    └── runbook.md
```

## Быстрый старт

```bash
# 1. Зависимости Ansible
ansible-galaxy collection install -r requirements.yml

# 2. Скопировать пример секретов и зашифровать
cp group_vars/vault.yml.example group_vars/vault.yml
ansible-vault encrypt group_vars/vault.yml

# 3. Проверка синтаксиса
ansible-playbook playbooks/site.yml --syntax-check

# 4. Запуск (после подготовки VM и SSH-доступа)
ansible-playbook playbooks/site.yml --ask-vault-pass
```

Перед реальным запуском заполните `inventory/hosts.yml`, `group_vars/all.yml` и секреты в `vault.yml`.

## Лицензия

Проект распространяется под **PolyForm Noncommercial License 1.0.0**. Коммерческое использование запрещено. Условия и Required Notice — в файле [LICENSE](LICENSE).
