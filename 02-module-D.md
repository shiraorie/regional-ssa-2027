# Модуль Д — DevOps

5 часов, 30 баллов.

## План решения

1. SRV1 и SRV2, Cloud-Init
2. GitFlic
3. Ansible
4. Playbooks
5. Apache, PHP и MariaDB
6. Docker Compose
7. Обратный прокси Nginx
8. Веб-аутентификация
9. Бережливое производство

Решения добавляются после практической проверки.

## Задание 2. GitFlic Self-Hosted 4.12.0 на PUB

Выполняется до завершения задания 15.6 модуля Б (резервное копирование GitFlic). 

**Статус:** архив с addons.iso скопирован, база PostgreSQL и расширения созданы. Установка и запуск приложения ещё не подтверждены.

### 2.1. Подготовка дистрибутива

На PUB от root:

```bash
clear
mkdir -p /mnt/addons
mount -o ro /dev/sr0 /mnt/addons
cp /mnt/addons/gitflic-server_onpremise_4.12.0.zip /root/
umount /mnt/addons
ls -lh /root/gitflic-server_onpremise_4.12.0.zip
unzip -l /root/gitflic-server_onpremise_4.12.0.zip
```

Устройство /dev/sr0 сверить с фактическим расположением addons.iso. Подтверждён архив версии 4.12.0 (753 МБ), содержащий gitflic.jar, application.properties и docs.zip. 

### 2.2. Внешняя PostgreSQL на COD-SRV

| Параметр | Значение |
|---|---|
| Сервер | cod-srv.cod.ssa.prof |
| База | gitflic |
| Пользователь | gitflic_user |
| Password | `Passw0rdGitFlic` |

Пароль выше — указанное оператором значение для учебного стенда; не использовать в рабочих системах и не публиковать реальные производственные секреты.

На COD-SRV используется уже установленная PostgreSQL 18. Не переинициализировать её и не менять существующие базы.

```bash
clear
runuser -u postgres -- psql
```

```sql
CREATE ROLE gitflic_user WITH LOGIN;
\password gitflic_user
```

Ввести указанный учебный пароль два раза.

![Создание роли GitFlic](images/module-D/02/cod-srv-gitflic-postgresql-role.png)

```sql
CREATE DATABASE gitflic OWNER gitflic_user;
\c gitflic
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION IF NOT EXISTS pg_trgm;
\dx
\q
```

![База GitFlic и расширения](images/module-D/02/cod-srv-gitflic-postgresql-create.png)

Подтверждены создание роли, базы и расширений pgcrypto (1.4) и pg_trgm (1.6). Настройка доступа PUB к PostgreSQL, установка GitFlic и HTTPS — следующие шаги.
