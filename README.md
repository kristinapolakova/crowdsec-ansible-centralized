# CrowdSec + Ansible: централизованное принятие решений

Минимальный каркас Ansible-проекта для автоматизированной настройки CrowdSec в распределённом режиме: обнаружение на узлах, централизованные решения на LAPI, локальное исполнение через firewall bouncer.

**Статус:** базовый каркас. Следующие роли и файлы добавляются только после согласования.

## Стек

- Ubuntu Server 22.04/24.04 LTS
- ufw, nftables
- Ansible Core 2.16+
- CrowdSec Security Engine, LAPI, `crowdsec-firewall-bouncer-nftables`
- VirtualBox
- GUI и мониторинг — на следующих этапах

## Что есть сейчас

```text
.
├── LICENSE
├── README.md
├── .gitignore
├── ansible.cfg
├── requirements.yml
├── inventory/
│   └── hosts.yml
├── group_vars/
│   └── all.yml
├── playbooks/
│   └── site.yml
└── roles/
    ├── common/tasks/main.yml
    └── ufw/tasks/main.yml
```

- `common` — базовые пакеты и обновление apt.
- `ufw` — политика deny incoming, разрешение SSH из management-сети.
- `playbooks/site.yml` — запускает только эти две базовые роли.

## Запуск

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook playbooks/site.yml --syntax-check
ansible-playbook playbooks/site.yml
```

## Лицензия

PolyForm Noncommercial License 1.0.0. Коммерческое использование запрещено. Условия — в файле [LICENSE](LICENSE).
