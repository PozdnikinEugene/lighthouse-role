markdown
# Ansible Role: Lighthouse

Роль для установки веб-интерфейса [Lighthouse](https://github.com) для ClickHouse и настройки веб-сервера Nginx.

## Требования

- Ansible >= 2.12
- Целевой хост с поддержкой `systemd` (RHEL/CentOS, Ubuntu, Debian)
- Доступ с целевого хоста к `github.com` и репозиториям пакетов ОС

## Переменные роли

| Переменная | Значение по умолчанию | Описание |
| :--- | :--- | :--- |
| `lighthouse_vcs` | `"https://github.com"` | URL Git-репозитория Lighthouse |
| `lighthouse_version` | `"master"` | Ветка, тег или коммит для клонирования |
| `lighthouse_location_dir` | `"/var/www/lighthouse"` | Директория размещения файлов сайта |
| `lighthouse_nginx_user` | `"nginx"` | Пользователь Nginx (`www-data` для Debian/Ubuntu) |
| `lighthouse_nginx_group` | `"nginx"` | Группа Nginx (`www-data` для Debian/Ubuntu) |
| `lighthouse_nginx_port` | `80` | Порт виртуального хоста Nginx |
| `lighthouse_nginx_server_name` | `"localhost"` | Значение `server_name` в конфигурации Nginx |
| `lighthouse_nginx_conf_dir` | `"/etc/nginx/conf.d"` | Директория дополнительных конфигов Nginx |

## Зависимости

Зависимости от других ролей отсутствуют.

## Пример плейбука

```yaml
---
- name: Install and configure Lighthouse
  hosts: lighthouse
  become: true
  tags:
    - lighthouse
  roles:
    - role: lighthouse
```

## Лицензия

MIT
