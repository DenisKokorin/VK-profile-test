# VK-profile-test

Этот проект содержит Ansible плейбук для развертывания инфраструктуры с использованием ролей для NTP (chrony), Nginx и PostgreSQL.

## Описание

Проект развертывает следующие компоненты:
- **Chrony (NTP сервер)**: Синхронизация времени
- **Nginx**: Веб-сервер
- **PostgreSQL**: База данных

## Предварительные требования

- Ansible установлен на управляющем узле
- SSH доступ к целевым серверам
- Python 3 на целевых серверах

## Установка зависимостей

1. Установите необходимые роли из Ansible Galaxy:

```bash
ansible-galaxy install -r requirements.yml -p ./roles
```

## Конфигурация

### 1. Настройка инвентаря

Отредактируйте файл `inventory/hosts.yml` и замените плейсхолдеры `<IP>` на реальные IP-адреса ваших серверов:

```yaml
all:
  children:
    ntp:
      hosts:
        ntp-server:
          ansible_host: <IP>  # Замените на IP NTP сервера

    app:
      hosts:
        app-server:
          ansible_host: <IP>  # Замените на IP сервера приложений

    db:
      hosts:
        db-server:
          ansible_host: <IP>  # Замените на IP сервера базы данных
```

### 2. Настройка SSH ключа

В файле `ansible.cfg` замените `<path_to_ssh_key>` на путь к вашему приватному SSH ключу:

```ini
private_key_file = <path_to_ssh_key>  # Например: ~/.ssh/id_rsa
```

### 3. Настройка переменных (опционально)

Переменные для каждой группы серверов находятся в `group_vars/`:
- `app.yml`: Переменные для Nginx
- `db.yml`: Переменные для PostgreSQL
- `ntp.yml`: Переменные для Chrony

Отредактируйте их по необходимости.

## Запуск проекта

1. Убедитесь, что все конфигурационные файлы настроены (инвентарь, SSH ключ).

2. Запустите плейбук:

```bash
ansible-playbook playbook.yml
```

### Запуск с тегами

Вы можете запускать отдельные роли с помощью тегов:

```bash
# Только NTP
ansible-playbook playbook.yml --tags chrony

# Только Nginx
ansible-playbook playbook.yml --tags nginx

# Только PostgreSQL
ansible-playbook playbook.yml --tags db
```

## Ссылки на репозитории с ролями

Роли используются из следующих репозиториев:

- [ansible-role-chrony](https://github.com/DenisKokorin/ansible-role-chrony)
- [ansible-role-nginx](https://github.com/DenisKokorin/ansible-role-nginx)
- [ansible-role-postgresql](https://github.com/DenisKokorin/ansible-role-postgresql)

## Структура проекта

```
.
|── .ansible-lint               # Линтер
├── ansible.cfg                 # Конфигурация Ansible
├── playbook.yml                # Основной плейбук
├── requirements.yml            # Зависимости
├── inventory/
│   └── hosts.yml               # Инвентарь серверов
├── group_vars/                 # Переменные для групп
│   ├── app.yml
│   ├── db.yml
│   └── ntp.yml
└── roles/                   
    ├── chrony/
    ├── nginx/
    └── postgresql/
```
